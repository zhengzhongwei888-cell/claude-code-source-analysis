# Persistence, Background Tasks, Teams, Worktree Isolation -- Production Deep Dive

> Source files:
> - `Task.ts`, `tasks/`, `utils/task/`
> - `tasks/LocalShellTask/`, `tasks/LocalAgentTask/`
> - `utils/teammateMailbox.ts`, `tools/SendMessageTool/`
> - `tools/SendMessageTool/SendMessageTool.ts`, `coordinator/`
> - `tasks/InProcessTeammateTask/`, `utils/swarm/`
> - `utils/worktree.ts`, `tools/EnterWorktreeTool/`

---

## Task System -- File-Persisted Task Graph

### Two parallel task systems

Claude Code runs two distinct task systems simultaneously:

**System 1: TodoWrite/TaskCreate (agent planning tasks)**
```typescript
// AppState.todos — in-memory task list
// Managed via TodoWriteTool / TaskCreateTool
// Purpose: agent tracks its own work steps
```

**System 2: Task framework (runtime execution tasks)**
```typescript
interface Task {
  name: string
  type: string   // 'shell' | 'agent' | 'in_process_teammate' | 'remote_agent'
  kill(taskId, setAppState): Promise<void>
}

type TaskStateBase = {
  id: string
  status: 'running' | 'completed' | 'failed' | 'stopped'
  startTime: number
  description?: string
}
```

System 1 is the agent's internal planning surface — what work needs to be done. System 2 is the runtime execution layer — what is currently running. They are related but independent: a planning task in `AppState.todos` is not the same entity as a runtime `Task` in `AppState.tasks`.

### Dependency graph (TaskCreate/TaskUpdate)

```typescript
// TaskCreate supports blockedBy relationships
TaskCreate({ subject: "Run tests", blockedBy: ["task-1", "task-2"] })

// State transitions:
// pending -> in_progress -> completed
//         -> deleted
```

---

## Background Tasks -- Non-Blocking Execution

### LocalShellTask

```typescript
// LocalShellTask.tsx (simplified)
export function createLocalShellTask(command, description, agentId) {
  const taskId = generateTaskId()
  const outputPath = getTaskOutputPath(taskId)
  // Output written to disk: ~/.claude/tasks/{taskId}/output

  const proc = spawn(command, {
    stdout: createWriteStream(outputPath),
    stderr: createWriteStream(outputPath),
  })

  // Stall Watchdog — detect interactive prompts
  startStallWatchdog(taskId, description, ...)
  // If 45s with no output + last line matches prompt pattern → send notification

  proc.on('exit', (code) => {
    enqueuePendingNotification(
      `<task_notification>
        <task_id>${taskId}</task_id>
        <status>${code === 0 ? 'completed' : 'failed'}</status>
        <output_file>${outputPath}</output_file>
      </task_notification>`
    )
  })

  return taskId
}
```

Writing output to disk rather than holding it in memory allows background tasks to run indefinitely without consuming the main process's memory. The `output_file` path in the notification tells the main agent where to read results — it can use `FileReadTool` to retrieve them at any time.

### Stall Watchdog

```typescript
// LocalShellTask.tsx:32
const PROMPT_PATTERNS = [
  /\(y\/n\)/i,
  /\[y\/n\]/i,
  /\(yes\/no\)/i,
  /\b(?:Do you|Would you|Shall I)\b.*\? *$/i,
  /Press (any key|Enter)/i,
  /Continue\?/i,
]

function startStallWatchdog(taskId, description) {
  const timer = setInterval(() => {
    // Check if output file stopped growing (45s threshold)
    // If stalled + last line matches prompt pattern → send notification
    if (stalled && looksLikePrompt(tail)) {
      enqueuePendingNotification(`command appears to be waiting for interactive input`)
    }
  }, 5_000)
}
```

The watchdog runs on a 5-second poll interval and checks two conditions: the output file has not grown in 45 seconds (stalled), and the last line of output matches a known interactive-prompt pattern. Both conditions must be true before a notification fires — this avoids false positives from programs that legitimately pause between output bursts.

---

## Agent Teams -- Filesystem Mailbox Protocol

### Mailbox structure

```typescript
// Mailbox path: ~/.claude/teams/{team}/inboxes/{agent}.json
// Note: stored as JSON array, not JSONL

export type TeammateMessage = {
  from: string
  text: string
  timestamp: string
  read: boolean
  color?: string    // sender color for UI differentiation
  summary?: string  // 5-10 word preview
}

// Write to mailbox (with file lock to prevent concurrent write conflicts)
export async function writeToMailbox(to, message, teamName) {
  const inboxPath = getInboxPath(to, teamName)

  // File lock: prevents race conditions between multiple Claude processes
  await lockfile.lock(inboxPath, {
    retries: { retries: 10, minTimeout: 5, maxTimeout: 100 }
  })
  try {
    const existing = await readMessages(inboxPath)
    existing.push({ from: getAgentName(), text: message, ... })
    await writeFile(inboxPath, JSON.stringify(existing))
  } finally {
    await lockfile.unlock(inboxPath)
  }
}
```

The filesystem mailbox design means multiple Claude processes — which may be separate OS processes — can communicate without a shared in-memory bus. The file lock with retry logic handles the race condition where two agents attempt to append to the same inbox simultaneously.

### SendMessageTool delivery targets

```typescript
// Delivery targets:
// - Named teammate: "worker-1"
// - Broadcast to all: "*"
// - Main session: "lead"

// Delivery methods:
// 1. Write to mailbox file (filesystem — for cross-process agents)
// 2. Inject into InProcessTeammate's pendingUserMessages (memory — for in-process agents)
// 3. Send to remote peer via ReplBridge (network — for remote agents)
```

---

## Team Protocols -- Structured Communication

### StructuredMessage schema

```typescript
// SendMessageTool.ts:46
const StructuredMessage = z.discriminatedUnion('type', [
  // Shutdown protocol
  z.object({
    type: z.literal('shutdown_request'),
    reason: z.string().optional(),
  }),
  z.object({
    type: z.literal('shutdown_response'),
    request_id: z.string(),
    approve: semanticBoolean(),  // accepts: "yes"/"true"/true
    reason: z.string().optional(),
  }),
  // Plan approval protocol
  z.object({
    type: z.literal('plan_approval_response'),
    request_id: z.string(),
    approve: semanticBoolean(),
    feedback: z.string().optional(),
  }),
])
```

`semanticBoolean()` is a custom Zod type that accepts multiple representations of true/false — string `"yes"`, string `"true"`, and boolean `true` all parse as truthy. This accommodates the reality that LLMs may produce slightly varied representations.

### Shutdown protocol flow

```
Lead                          Teammate
 |-- SendMessage({               |
 |     type: "shutdown_request", |
 |     reason: "task done"       |
 |   }) -----------------------> |
 |                               | (teammate decides whether to accept;
 |                               |  can reject if currently mid-operation)
 |<-- SendMessage({              |
 |      type: "shutdown_response"|
 |      approve: true            |
 |    }) ------------------------|
 |                               | (exits after current tool call completes)
```

### Plan approval protocol (plan mode)

```
Teammate (plan mode)          Lead
 |-- SendMessage({               |
 |     type: "plan_approval_req" |
 |     plan: "1. Do X\n2. Do Y" |
 |   }) -----------------------> |
 |                               | (lead reviews plan)
 |<-- SendMessage({              |
 |      type: "plan_approval_res"|
 |      approve: true            |
 |      feedback: "..."          |
 |    }) ------------------------|
 | (teammate begins executing)   |
```

Plan approval prevents teammates running in plan mode from taking action until the lead (or the user, via the lead) has reviewed and approved the proposed approach. This is a safety mechanism for high-stakes or irreversible operations.

---

## Autonomous Agents -- Self-Organizing Teams

### InProcessTeammateTask

```typescript
// In-process teammate — isolated via AsyncLocalStorage (no new OS process needed)
export const InProcessTeammateTask: Task = {
  name: 'InProcessTeammateTask',
  type: 'in_process_teammate',
  async kill(taskId, setAppState) {
    killInProcessTeammate(taskId, setAppState)
  }
}

type InProcessTeammateTaskState = TaskStateBase & {
  status: 'running' | 'idle' | 'completed' | 'failed' | 'stopped'
  pendingUserMessages: string[]  // queued inbound messages
  messages: Message[]            // conversation history (for UI display)
  shutdownRequested: boolean
}
```

`AsyncLocalStorage` provides context isolation between concurrent in-process agents without spawning separate OS processes. Each teammate's state is stored in `AppState.tasks` keyed by `taskId`, so the UI can display any teammate's current messages and status.

### Message injection mechanism

```typescript
// InProcessTeammateTask.tsx:68
export function injectUserMessageToTeammate(taskId, message, setAppState) {
  updateTaskState<InProcessTeammateTaskState>(taskId, setAppState, task => {
    if (isTerminalTaskStatus(task.status)) return task  // ignore if already done

    return {
      ...task,
      pendingUserMessages: [...task.pendingUserMessages, message],
      messages: appendCappedMessage(task.messages, createUserMessage(message))
    }
  })
}
```

Messages are added to two places: `pendingUserMessages` (the queue the teammate's loop polls) and `messages` (the display history shown in the UI). The cap on `messages` prevents the display history from growing without bound.

### Autonomous task claiming (utils/swarm/)

```typescript
// Teammate autonomous claiming behavior:
// 1. Teammate is provisioned with TaskList + TaskGet + TaskUpdate tools
// 2. When idle, proactively calls TaskList to find pending tasks
// 3. Calls TaskUpdate(status: "in_progress") to claim a task atomically
// 4. Executes the task
// 5. Calls TaskUpdate(status: "completed")
// 6. Returns to step 2
```

The claim operation (step 3) uses an optimistic write — the first teammate to call `TaskUpdate` with `in_progress` wins. This is not a distributed lock, so in theory two teammates could claim the same task under high concurrency. The swarm utilities handle de-duplication.

---

## Worktree Isolation -- Filesystem Isolation

### worktree.ts

```typescript
export async function createAgentWorktree(slug: string) {
  // 1. Security validation (prevent path traversal)
  validateWorktreeSlug(slug)
  // - Max 64 characters
  // - Each path segment: [a-zA-Z0-9._-] only
  // - Forbids "." and ".." segments

  // 2. Create git worktree on a new branch
  const worktreePath = join(getCwd(), '.claude', 'worktrees', slug)
  const branchName = `claude-worktree-${slug}`
  await execFileNoThrow('git', ['worktree', 'add', worktreePath, '-b', branchName])

  // 3. Copy .claude/settings.json (inherit parent configuration)
  await copyFile(
    join(getCwd(), '.claude', 'settings.json'),
    join(worktreePath, '.claude', 'settings.json')
  )

  return { path: worktreePath, branch: branchName }
}

// Auto-cleanup: delete worktree and branch if no changes were made
export async function removeAgentWorktree(path, branch) {
  const hasChanges = await hasWorktreeChanges(path, branch)
  if (!hasChanges) {
    await execFileNoThrow('git', ['worktree', 'remove', '--force', path])
    await execFileNoThrow('git', ['branch', '-d', branch])
  }
}
```

`validateWorktreeSlug` is a critical security boundary: without it, a malicious or buggy `slug` value like `../../.ssh` could cause the worktree to be created outside the project directory. The allowlist approach (only `[a-zA-Z0-9._-]`) is stricter than a denylist and prevents any path traversal.

### AgentTool worktree integration

```typescript
if (input.isolation === 'worktree') {
  const slug = input.name ?? generateSlug()
  const { path, branch } = await createAgentWorktree(slug)

  yield* runWithCwdOverride(path, () =>
    runAgent({ ...params, cwd: path })
  )

  const { hasChanges } = await removeAgentWorktree(path, branch)
  if (hasChanges) {
    return { path, branch, message: "Worktree has changes, kept for review" }
  }
}
```

---

## The Persistence & Teams Layer

```
Task System      → agent tracks goals across conversation turns (persistence)
Background Tasks → agent issues long-running commands without blocking (concurrency)
Agent Teams      → agent delegates to specialized teammates (horizontal scaling)
Team Protocols   → teammates coordinate with standardized message types (coordination)
Autonomous Teams → teammates self-assign from a shared task queue (decentralization)
Worktree         → each teammate operates in an isolated filesystem context (safety)
```

**Capability evolution**:
```
Single agent, single conversation
  ↓ Persistent goals (task system)
  ↓ Concurrent execution (background tasks)
  ↓ Multiple agents (team system)
  ↓ Coordination protocol (structured messages)
  ↓ Self-organizing (autonomous claiming)
  ↓ Isolated execution (worktree)
Result: Autonomous multi-agent team processing complex parallel tasks
```

Each layer adds a capability without modifying the core loop or the layers below it. The worktree mechanism does not need to know about the mailbox protocol; the mailbox protocol does not need to know about context compaction. Each concern is encapsulated and composable.

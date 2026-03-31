# s07-s12: Persistence, Background Tasks, Teams, Worktree Isolation -- Production Deep Dive

`s01-s06 > [ s07 > s08 > s09 > s10 > s11 > s12 ]`

> Corresponding Claude Code source:
> - s07: `Task.ts`, `tasks/`, `utils/task/`
> - s08: `tasks/LocalShellTask/`, `tasks/LocalAgentTask/`
> - s09: `utils/teammateMailbox.ts`, `tools/SendMessageTool/`
> - s10: `tools/SendMessageTool/SendMessageTool.ts`, `coordinator/`
> - s11: `tasks/InProcessTeammateTask/`, `utils/swarm/`
> - s12: `utils/worktree.ts`, `tools/EnterWorktreeTool/`

---

## s07: Task System -- File-Persisted Task Graph

**Core insight**: *"Break big goals into small tasks, order them, persist to disk"*

### Teaching version

```python
@dataclass
class Task:
    id: str
    subject: str
    status: str  # pending | in_progress | completed
    blocked_by: list[str]

class TaskManager:
    def __init__(self, path="tasks.json"):
        self.path = path
        self.tasks = self.load()

    def create(self, subject, blocked_by=None): ...
    def update(self, id, status): ...
    def list(self): ...
    # writes to tasks.json after every operation
```

### Production task architecture

Two parallel task systems:

**System 1: TodoWrite/TaskCreate (agent internal tasks)**
```typescript
// AppState.todos — in-memory task list
// Managed via TodoWriteTool / TaskCreateTool
// Purpose: agent tracks its own work steps
```

**System 2: Task framework (runtime tasks)**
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

### Dependency graph (TaskCreate/TaskUpdate)

```typescript
// Corresponds to teaching version's blocked_by field
TaskCreate({ subject: "Run tests", blockedBy: ["task-1", "task-2"] })

// State transitions:
// pending -> in_progress -> completed
//         -> deleted
```

---

## s08: Background Tasks -- Background Execution

**Core insight**: *"Run slow operations in the background; the agent keeps thinking"*

### Teaching version

```python
import threading
from queue import Queue

notification_queue = Queue()

def run_background(command, task_id):
    def worker():
        result = subprocess.run(command)
        notification_queue.put(f"Task {task_id}: {result.returncode}")

    thread = threading.Thread(target=worker, daemon=True)
    thread.start()
    return task_id
```

### Production LocalShellTask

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
  // If 45s no output + last line looks like a prompt → send notification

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

### Stall Watchdog -- production-only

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

---

## s09: Agent Teams -- Team Collaboration

**Core insight**: *"When the task is too big for one, delegate to teammates"*

### Teaching version mailbox protocol

```python
# Mailbox file: ~/.claude/teams/{team}/inboxes/{agent}.jsonl
def write_to_mailbox(to, message, team):
    path = inbox_path(to, team)
    with open(path, 'a') as f:
        f.write(json.dumps({"from": self_name, "text": message}) + '\n')
```

### Production teammateMailbox.ts

```typescript
// Mailbox path: ~/.claude/teams/{team}/inboxes/{agent}.json
// Note: production uses .json (array), teaching uses .jsonl (lines)

export type TeammateMessage = {
  from: string
  text: string
  timestamp: string
  read: boolean
  color?: string    // sender color (UI differentiation)
  summary?: string  // 5-10 word preview
}

// Write to mailbox (with file lock!)
export async function writeToMailbox(to, message, teamName) {
  const inboxPath = getInboxPath(to, teamName)

  // File lock: prevent concurrent write conflicts between multiple Claude processes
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

### SendMessageTool -- the tool for sending messages

```typescript
// Sending targets:
// - Teammate name: "worker-1"
// - Broadcast: "*"
// - Main session: "lead"

// Sending methods:
// 1. Write to mailbox file (filesystem)
// 2. Inject into InProcessTeammate's pendingUserMessages (memory)
// 3. Send to remote peer via ReplBridge (network)
```

---

## s10: Team Protocols -- Unified Communication Rules

**Core insight**: *"Teammates need shared communication rules"*

### Teaching version FSM

```python
class Message:
    type: str  # shutdown_request | shutdown_response | plan_approval_request | ...
    request_id: str
    payload: dict
```

### Production StructuredMessage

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
    approve: semanticBoolean(),  // accepts multiple boolean representations: "yes"/"true"/true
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

### Shutdown protocol flow

```
Lead                          Teammate
 |-- SendMessage({               |
 |     type: "shutdown_request", |
 |     reason: "task done"       |
 |   }) -----------------------> |
 |                               | (teammate decides whether to accept)
 |                               | (can reject: "I'm in the middle of X")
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

---

## s11: Autonomous Agents -- Self-Organizing Teams

**Core insight**: *"Teammates scan the board and claim tasks themselves"*

### Teaching version idle loop

```python
def teammate_main_loop(agent):
    while True:
        messages = read_mailbox()
        if messages:
            for msg in messages:
                handle_message(msg)
        else:
            task = claim_available_task()
            if task:
                execute_task(task)
            else:
                time.sleep(IDLE_INTERVAL)
```

### Production InProcessTeammateTask

```typescript
// In-process teammate — isolated via AsyncLocalStorage (no new process needed!)
export const InProcessTeammateTask: Task = {
  name: 'InProcessTeammateTask',
  type: 'in_process_teammate',
  async kill(taskId, setAppState) {
    killInProcessTeammate(taskId, setAppState)
  }
}

type InProcessTeammateTaskState = TaskStateBase & {
  status: 'running' | 'idle' | 'completed' | 'failed' | 'stopped'
  pendingUserMessages: string[]  // pending message queue
  messages: Message[]            // conversation history (for UI display)
  shutdownRequested: boolean
}
```

### Message injection mechanism

```typescript
// InProcessTeammateTask.tsx:68
export function injectUserMessageToTeammate(taskId, message, setAppState) {
  updateTaskState<InProcessTeammateTaskState>(taskId, setAppState, task => {
    if (isTerminalTaskStatus(task.status)) return task  // ignore if terminated

    return {
      ...task,
      pendingUserMessages: [...task.pendingUserMessages, message],
      messages: appendCappedMessage(task.messages, createUserMessage(message))
    }
  })
}
```

### Autonomous claiming -- utils/swarm/

```typescript
// Teammate autonomous claiming implementation:
// 1. Teammate has TaskList + TaskGet + TaskUpdate tools
// 2. When idle, proactively calls TaskList to check for pending tasks
// 3. Calls TaskUpdate(status: "in_progress") to claim a task
// 4. After completion, TaskUpdate(status: "completed")
// 5. Back to step 2
```

---

## s12: Worktree Isolation -- Directory Isolation

**Core insight**: *"Each works in its own directory, no interference"*

### Teaching version

```python
def create_worktree(task_id):
    branch = f"agent-{task_id}"
    path = f".claude/worktrees/{task_id}"
    subprocess.run(["git", "worktree", "add", path, "-b", branch])
    return {"path": path, "branch": branch}
```

### Production worktree.ts

```typescript
export async function createAgentWorktree(slug: string) {
  // 1. Security validation (prevent path traversal!)
  validateWorktreeSlug(slug)
  // - Max 64 characters
  // - Each segment only allows [a-zA-Z0-9._-]
  // - Forbids "." and ".." segments

  // 2. Create git worktree
  const worktreePath = join(getCwd(), '.claude', 'worktrees', slug)
  const branchName = `claude-worktree-${slug}`
  await execFileNoThrow('git', ['worktree', 'add', worktreePath, '-b', branchName])

  // 3. Copy .claude/settings.json (inherit parent settings)
  await copyFile(
    join(getCwd(), '.claude', 'settings.json'),
    join(worktreePath, '.claude', 'settings.json')
  )

  return { path: worktreePath, branch: branchName }
}

// Cleanup: auto-delete if no changes
export async function removeAgentWorktree(path, branch) {
  const hasChanges = await hasWorktreeChanges(path, branch)
  if (!hasChanges) {
    await execFileNoThrow('git', ['worktree', 'remove', '--force', path])
    await execFileNoThrow('git', ['branch', '-d', branch])
  }
}
```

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

## Phase Summary: Persistence & Teams Layer

```
s07 Task System     → agent remembers goals (cross-conversation persistence)
s08 Background      → agent can execute concurrently (non-blocking main loop)
s09 Agent Teams     → agent can delegate to teammates (horizontal scaling)
s10 Team Protocols  → teammates have standardized communication (coordination)
s11 Autonomous      → teammates self-assign tasks (decentralized)
s12 Worktree        → teammates don't interfere (isolated execution)
```

**Core evolution**:
```
s01 Single agent, single conversation
  ↓ s07 Persistent goals
  ↓ s08 Concurrent execution
  ↓ s09 Multiple agents
  ↓ s10 Coordination protocol
  ↓ s11 Self-organizing
  ↓ s12 Isolated execution
Result: Autonomous multi-agent team, parallel complex task processing
```

**Essential difference between production and teaching**:
- Teaching: Shows the **essence of the mechanism** (minimal implementation)
- Production: Adds **engineering robustness** on top (locks, validation, UI, error recovery)
- Core patterns 100% identical — this is learn-claude-code's central thesis

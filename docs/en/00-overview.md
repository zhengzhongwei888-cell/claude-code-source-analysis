# Claude Code Source Analysis -- s01-s12 Side-by-Side Reference

> Reference: [learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) s01-s12 teaching curriculum
> Source language: TypeScript (Bun runtime)

---

## Architecture Map

```
Claude Code source structure
=============================

query.ts              ← s01/s02 core: agent loop (queryLoop)
tools.ts              ← s02: tool dispatch map (assembleToolPool)
Tool.ts               ← s02: Tool interface definition
tools/
  BashTool/           ← s01/s02: bash tool
  FileReadTool/       ← s02: read_file tool
  FileWriteTool/      ← s02: write_file tool
  FileEditTool/       ← s02: edit_file tool
  GlobTool/           ← s02: file pattern search
  GrepTool/           ← s02: content search
  TodoWriteTool/      ← s03: TodoWrite tool
  AgentTool/          ← s04: subagent spawning
  SkillTool/          ← s05: on-demand skill loading
  SendMessageTool/    ← s09/s10: team messaging
  EnterWorktreeTool/  ← s12: worktree isolation
  ExitWorktreeTool/   ← s12: worktree exit
services/
  compact/            ← s06: context compaction
tasks/
  LocalShellTask/     ← s08: background tasks
  LocalAgentTask/     ← s08/s09: background agent tasks
  InProcessTeammateTask/ ← s09/s11: team members
utils/
  teammateMailbox.ts  ← s09/s10: JSONL mailbox protocol
  worktree.ts         ← s12: worktree management
coordinator/          ← s09/s10/s11: team coordination
```

---

## s01 -- Agent Loop (query.ts)

**Motto**: *"One loop & Bash is all you need"*

### Teaching version (Python)
```python
def agent_loop(messages):
    while True:
        response = client.messages.create(...)
        messages.append({"role": "assistant", "content": response.content})
        if response.stop_reason != "tool_use":
            return
        results = [execute(tool) for tool in response.content if tool.type == "tool_use"]
        messages.append({"role": "user", "content": results})
```

### Production version (query.ts)
Core function: `queryLoop()` starting at line 241

```typescript
// query.ts:241
async function* queryLoop(params, consumedCommandUuids) {
  let state: State = { messages, toolUseContext, ... }

  while (true) {  // ← identical to the teaching version
    yield { type: 'stream_request_start' }
    // ... API call (streaming) ...

    if (response.stop_reason !== 'tool_use') return terminal

    const toolResults = await runTools(toolCalls, ...)
    state = { ...state, messages: [...messages, toolResults] }
  }
}
```

**Key differences (production vs teaching)**:

| Feature | Teaching | Production |
|---------|---------|------------|
| Response | Synchronous return | `async function*` streaming generator |
| State | Simple messages list | `State` object with multiple tracking fields |
| Loop control | `stop_reason != "tool_use"` | Same + `maxTurns` + token budget |
| Error handling | None | `max_output_tokens` recovery loop |
| Context compaction | None | `autoCompact` triggered automatically |

**Key files**: `query.ts:241` (`queryLoop`), `query.ts:219` (`query` entry point)

---

## s02 -- Tool Use (tools.ts + Tool.ts)

**Motto**: *"Adding a tool means adding one handler"*

### Teaching version dispatch map
```python
TOOL_HANDLERS = {
    "bash":       lambda **kw: run_bash(kw["command"]),
    "read_file":  lambda **kw: run_read(kw["path"]),
    "write_file": lambda **kw: run_write(kw["path"], kw["content"]),
    "edit_file":  lambda **kw: run_edit(...),
}
```

### Production version Tool interface (Tool.ts)
```typescript
interface ToolDef<I, O> {
  name: string
  description(): Promise<string>
  inputSchema: ZodSchema
  checkPermissions(input): Promise<PermissionResult>
  call(input, context): Promise<ToolResult<O>>
  renderToolUseMessage(): ReactNode
}
```

### Production dispatch (tools.ts)
```typescript
export function assembleToolPool(context): Tool[] {
  return [BashTool, FileReadTool, FileWriteTool, GlobTool, GrepTool, ...]
    .filter(tool => tool.isEnabled())
}
```

**Key differences**:

| Feature | Teaching | Production |
|---------|---------|------------|
| Registration | `dict[name] = handler` | `class implements ToolDef` |
| Permissions | None | `checkPermissions()` before every call |
| Rendering | None | `renderToolUseMessage()` React component |
| Feature flags | None | `isEnabled()` + `feature()` |
| Tool count | 4 | 30+ |

**Key files**: `tools.ts`, `Tool.ts`, `tools/BashTool/BashTool.tsx`

---

## s03 -- TodoWrite (tools/TodoWriteTool/)

**Motto**: *"An agent without a plan drifts"*

### Production version (TodoWriteTool.ts)

```typescript
async call({ todos }, context) {
  const todoKey = context.agentId ?? getSessionId()
  // Isolation: each subagent has its own todo list!

  const allDone = todos.every(_ => _.status === 'completed')
  const newTodos = allDone ? [] : todos

  context.setAppState(prev => ({
    ...prev,
    todos: { ...prev.todos, [todoKey]: newTodos },
  }))
}
```

**Production-only mechanisms**:
1. **Verification nudge**: If 3+ tasks complete with no verification step, auto-prompt to spawn a verification agent
2. **agentId isolation**: Each subagent has its own todo list
3. **TodoV2**: Newer `TaskCreate/TaskUpdate` tools controlled by `isTodoV2Enabled()`

**Key files**: `tools/TodoWriteTool/TodoWriteTool.ts`

---

## s04 -- Subagents (tools/AgentTool/)

**Motto**: *"Break big tasks down; each subtask gets a clean context"*

### Production version (AgentTool.tsx + runAgent.ts)

```typescript
// runAgent.ts (simplified)
export async function* runAgent(params) {
  const messages: Message[] = []  // fresh messages[] — identical to teaching version!
  const subagentContext = createSubagentContext(params)
  yield* query({ messages, systemPrompt, toolUseContext: subagentContext })
}
```

**AgentTool input schema**:
```typescript
{
  description: string,
  prompt: string,
  subagent_type?: string,        // general-purpose, Plan, Explore...
  model?: 'sonnet'|'opus'|'haiku',
  run_in_background?: boolean,   // ← s08 background tasks
  isolation?: 'worktree',        // ← s12 worktree isolation
}
```

**Key files**: `tools/AgentTool/AgentTool.tsx`, `tools/AgentTool/runAgent.ts`

---

## s05 -- Skill Loading (tools/SkillTool/)

**Motto**: *"Load knowledge when you need it, not upfront"*

### Production version (SkillTool.ts)

Skills run as subagents in production:

```typescript
async call({ skill, args }, context) {
  const command = findCommand(skill, getAllCommands(context))
  const { content, model } = parseFrontmatter(command.content)
  // skill content → subagent system prompt
  yield* runAgent({ systemPrompt: content, messages: [userMessage(args)] })
}
```

**Skill file format**:
```markdown
---
description: One-line description
model: sonnet
allowed-tools: Bash, Read
---
# Skill content
```

**Discovery order** (highest priority first):
1. Project-level: `.claude/commands/*.md`
2. User-level: `~/.claude/commands/*.md`
3. MCP server prompts
4. Built-in skills

**Key files**: `tools/SkillTool/SkillTool.ts`, `commands.ts`

---

## s06 -- Context Compact (services/compact/)

**Motto**: *"Context will fill up; you need a way to make room"*

### Production compact architecture

```
services/compact/
├── autoCompact.ts      ← trigger logic (token threshold detection)
├── compact.ts          ← core compaction (forked agent generates summary)
├── microCompact.ts     ← micro-compact (tool output only)
├── reactiveCompact.ts  ← reactive compact (prompt_too_long triggered)
└── sessionMemoryCompact.ts
```

**Trigger mechanism**:
```typescript
// autoCompact.ts:33
export function getEffectiveContextWindowSize(model: string): number {
  const reserved = Math.min(getMaxOutputTokensForModel(model), 20_000)
  return getContextWindowForModel(model) - reserved
}
```

**Compaction flow**:
```typescript
export async function compactConversation(messages, params) {
  const analysis = analyzeContext(messages)
  // forked agent generates summary (doesn't pollute main conversation!)
  const summary = await runForkedAgent({ prompt: COMPACT_PROMPT, messages })
  const boundary = createCompactBoundaryMessage(summary)
  return buildPostCompactMessages(boundary, recentMessages)
}
```

**Key differences**:

| Feature | Teaching | Production |
|---------|---------|------------|
| Trigger | Manual | Automatic (token threshold) |
| Summary generation | Same agent | `runForkedAgent()` (isolated) |
| Boundary marker | None | `SystemCompactBoundaryMessage` |
| Compact types | 3 manual layers | autoCompact + reactiveCompact + microCompact |

**Key files**: `services/compact/autoCompact.ts`, `services/compact/compact.ts`

---

## s07 -- Task System (tasks/ + utils/task/)

**Motto**: *"Break big goals into small tasks, order them, persist to disk"*

### Production task architecture

Two parallel task systems:

**System 1: TodoWrite/TaskCreate (agent internal tasks)**
- `AppState.todos` — agent tracks its own work steps

**System 2: Task framework (runtime tasks)**
```typescript
interface Task {
  name: string
  type: string   // 'shell' | 'agent' | 'in_process_teammate' | 'remote_agent'
  kill(taskId, setAppState): Promise<void>
}
```

**Task types**:
- `LocalShellTask` — background bash commands
- `LocalAgentTask` — background agent tasks
- `InProcessTeammateTask` — in-process team members
- `RemoteAgentTask` — remotely executed agents

**Key files**: `Task.ts`, `tasks/types.ts`, `utils/task/framework.ts`

---

## s08 -- Background Tasks (tasks/LocalShellTask/)

**Motto**: *"Run slow operations in the background; the agent keeps thinking"*

### Production LocalShellTask

```typescript
export function createLocalShellTask(command, description, agentId) {
  const taskId = generateTaskId()
  const outputPath = getTaskOutputPath(taskId)
  const proc = spawn(command, { stdout: createWriteStream(outputPath) })

  // Stall Watchdog: 45s no output + last line looks like a prompt → notify
  startStallWatchdog(taskId, description, ...)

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

**Production-only mechanisms**:
1. **Stall Watchdog**: Detects if a command is waiting for interactive input
2. **Disk output**: Background command output written to `~/.claude/tasks/{taskId}/output`
3. **XML notifications**: `<task_notification>` tags injected into the main conversation

**Key files**: `tasks/LocalShellTask/LocalShellTask.tsx`, `utils/messageQueueManager.ts`

---

## s09 -- Agent Teams (utils/teammateMailbox.ts)

**Motto**: *"When the task is too big for one, delegate to teammates"*

### Production (teammateMailbox.ts)

```typescript
// Mailbox path: ~/.claude/teams/{team_name}/inboxes/{agent_name}.json
export type TeammateMessage = {
  from: string
  text: string
  timestamp: string
  read: boolean
  color?: string    // sender color (UI differentiation)
  summary?: string  // 5-10 word preview
}

// Write to mailbox (with file lock to prevent concurrent conflicts)
export async function writeToMailbox(to, message, teamName) {
  await lockfile.lock(inboxPath, { retries: { retries: 10, ... } })
  try {
    const existing = await readMessages(inboxPath)
    existing.push({ from: getAgentName(), text: message, ... })
    await writeFile(inboxPath, JSON.stringify(existing))
  } finally {
    await lockfile.unlock(inboxPath)
  }
}
```

**Key files**: `utils/teammateMailbox.ts`, `tools/SendMessageTool/SendMessageTool.ts`

---

## s10 -- Team Protocols (SendMessageTool)

**Motto**: *"Teammates need shared communication rules"*

### Production StructuredMessage

```typescript
const StructuredMessage = z.discriminatedUnion('type', [
  z.object({ type: z.literal('shutdown_request'), reason: z.string().optional() }),
  z.object({ type: z.literal('shutdown_response'), request_id: z.string(), approve: semanticBoolean() }),
  z.object({ type: z.literal('plan_approval_response'), request_id: z.string(), approve: semanticBoolean(), feedback: z.string().optional() }),
])
```

**Shutdown protocol**:
```
Lead                          Teammate
 |-- shutdown_request -------> |
 |<-- shutdown_response ------- |  {approve: true}
 |                              | (exits after current tool call completes)
```

**Plan approval protocol**:
```
Teammate (plan mode)          Lead
 |-- plan_approval_req -------> |
 |<-- plan_approval_res -------- |  {approve: true, feedback: "..."}
 | (begins executing plan)      |
```

**Key files**: `tools/SendMessageTool/SendMessageTool.ts`, `coordinator/coordinatorMode.ts`

---

## s11 -- Autonomous Agents (InProcessTeammateTask)

**Motto**: *"Teammates scan the board and claim tasks themselves"*

### Production InProcessTeammateTask

```typescript
// In-process teammate — isolated via AsyncLocalStorage, no new process needed
export const InProcessTeammateTask: Task = {
  name: 'InProcessTeammateTask',
  type: 'in_process_teammate',
  async kill(taskId, setAppState) { killInProcessTeammate(taskId, setAppState) }
}

type InProcessTeammateTaskState = TaskStateBase & {
  status: 'running' | 'idle' | 'completed' | 'failed' | 'stopped'
  pendingUserMessages: string[]
  shutdownRequested: boolean
}
```

**Autonomous claiming mechanism**:
1. Teammate has `TaskList + TaskGet + TaskUpdate` tools
2. When idle, proactively calls `TaskList` to check for pending tasks
3. Calls `TaskUpdate(status: "in_progress")` to claim a task
4. After completion, `TaskUpdate(status: "completed")`, back to step 2

**Key files**: `tasks/InProcessTeammateTask/InProcessTeammateTask.tsx`, `utils/swarm/`

---

## s12 -- Worktree Isolation (utils/worktree.ts)

**Motto**: *"Each works in its own directory, no interference"*

### Production (utils/worktree.ts)

```typescript
export async function createAgentWorktree(slug: string) {
  validateWorktreeSlug(slug)  // prevent path traversal: max 64 chars, [a-zA-Z0-9._-] only

  const worktreePath = join(getCwd(), '.claude', 'worktrees', slug)
  await execFileNoThrow('git', ['worktree', 'add', worktreePath, '-b', `claude-worktree-${slug}`])

  // Copy .claude/settings.json (inherit parent settings)
  await copyFile(settingsPath, join(worktreePath, '.claude', 'settings.json'))

  return { path: worktreePath, branch: `claude-worktree-${slug}` }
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

**Key differences**:

| Feature | Teaching | Production |
|---------|---------|------------|
| Auto cleanup | Manual | Auto-delete when no changes |
| Path safety | None | `validateWorktreeSlug()` prevents path traversal |
| Settings inheritance | None | Copies parent `.claude/settings.json` |

**Key files**: `utils/worktree.ts`, `tools/EnterWorktreeTool/`, `tools/AgentTool/AgentTool.tsx`

---

## Summary: Teaching → Production Evolution

| Dimension | Teaching | Production |
|-----------|---------|------------|
| Language | Python | TypeScript (Bun) |
| Response | Synchronous | Streaming `AsyncGenerator` |
| State | Local variables | `AppState` global reactive store |
| Tool interface | `dict[name] = fn` | `class implements ToolDef` |
| Permissions | Simple blocklist | `checkPermissions()` + rule engine |
| UI | Terminal print | React + Ink components |
| Error recovery | None | `max_output_tokens` recovery loop |
| Observability | print | Analytics events + performance tracing |

**Core insight**: The loop itself (`while true + stop_reason`) is identical in teaching and production versions.
All production complexity lives in the **harness layer** — tools, permissions, compaction, team coordination, worktree isolation.
This is exactly learn-claude-code's central thesis: **the model is the agent, the code is the harness.**

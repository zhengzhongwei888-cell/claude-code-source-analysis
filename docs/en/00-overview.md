# Claude Code Source Analysis -- Architecture Overview

> Source language: TypeScript (Bun runtime)

---

## Architecture Map

```
Claude Code source structure
=============================

query.ts              ← core agent loop (queryLoop)
tools.ts              ← tool dispatch map (assembleToolPool)
Tool.ts               ← Tool interface definition
tools/
  BashTool/           ← bash execution tool
  FileReadTool/       ← read_file tool
  FileWriteTool/      ← write_file tool
  FileEditTool/       ← edit_file tool
  GlobTool/           ← file pattern search
  GrepTool/           ← content search
  TodoWriteTool/      ← TodoWrite tool
  AgentTool/          ← subagent spawning
  SkillTool/          ← on-demand skill loading
  SendMessageTool/    ← team messaging
  EnterWorktreeTool/  ← worktree isolation
  ExitWorktreeTool/   ← worktree exit
services/
  compact/            ← context compaction
tasks/
  LocalShellTask/     ← background tasks
  LocalAgentTask/     ← background agent tasks
  InProcessTeammateTask/ ← team members
utils/
  teammateMailbox.ts  ← JSONL mailbox protocol
  worktree.ts         ← worktree management
coordinator/          ← team coordination
```

---

## Agent Loop (query.ts)

Core function: `queryLoop()` starting at line 241

```typescript
// query.ts:241
async function* queryLoop(params, consumedCommandUuids) {
  let state: State = { messages, toolUseContext, ... }

  while (true) {
    yield { type: 'stream_request_start' }
    // ... API call (streaming) ...

    if (response.stop_reason !== 'tool_use') return terminal

    const toolResults = await runTools(toolCalls, ...)
    state = { ...state, messages: [...messages, toolResults] }
  }
}
```

**Loop control mechanisms**:

| Condition | Description |
|-----------|-------------|
| `stop_reason !== 'tool_use'` | Model stops requesting tool calls — normal exit |
| `maxTurns` limit | Prevents runaway loops |
| Token budget exhaustion | Tracked via `budgetTracker` |
| `max_output_tokens` recovery | Recovery loop with bounded retry count |
| `autoCompact` | Context compaction triggered automatically when approaching window limit |

**Key files**: `query.ts:241` (`queryLoop`), `query.ts:219` (`query` entry point)

---

## Tool Dispatch (tools.ts + Tool.ts)

### Tool interface (Tool.ts)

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

### Tool pool assembly (tools.ts)

```typescript
export function assembleToolPool(context): Tool[] {
  return [BashTool, FileReadTool, FileWriteTool, GlobTool, GrepTool, ...]
    .filter(tool => tool.isEnabled())
}
```

**Tool design properties**:

| Property | Implementation |
|----------|----------------|
| Registration | Each tool implements `ToolDef` as a class |
| Permissions | `checkPermissions()` called before every invocation |
| UI rendering | `renderToolUseMessage()` returns a React component |
| Feature flags | `isEnabled()` + `feature()` at build and runtime |
| Tool count | 30+ tools in production |

**Key files**: `tools.ts`, `Tool.ts`, `tools/BashTool/BashTool.tsx`

---

## TodoWrite (tools/TodoWriteTool/)

```typescript
async call({ todos }, context) {
  const todoKey = context.agentId ?? getSessionId()
  // Isolation: each subagent maintains its own todo list

  const allDone = todos.every(_ => _.status === 'completed')
  const newTodos = allDone ? [] : todos

  context.setAppState(prev => ({
    ...prev,
    todos: { ...prev.todos, [todoKey]: newTodos },
  }))
}
```

**Design mechanisms**:
1. **Verification nudge**: If 3+ tasks complete with no verification step, auto-prompts to spawn a verification agent
2. **agentId isolation**: Each subagent has its own independent todo list keyed by `agentId`
3. **TodoV2**: Newer `TaskCreate/TaskUpdate` tools controlled by `isTodoV2Enabled()`

**Key files**: `tools/TodoWriteTool/TodoWriteTool.ts`

---

## Subagents (tools/AgentTool/)

```typescript
// runAgent.ts (simplified)
export async function* runAgent(params) {
  const messages: Message[] = []  // fresh message list — no parent history inherited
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
  run_in_background?: boolean,   // background task execution
  isolation?: 'worktree',        // worktree isolation
}
```

**Key files**: `tools/AgentTool/AgentTool.tsx`, `tools/AgentTool/runAgent.ts`

---

## Skill Loading (tools/SkillTool/)

Skills execute as subagents — the skill file's content becomes the subagent's system prompt:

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

## Context Compaction (services/compact/)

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
  // forked agent generates summary without polluting the main conversation
  const summary = await runForkedAgent({ prompt: COMPACT_PROMPT, messages })
  const boundary = createCompactBoundaryMessage(summary)
  return buildPostCompactMessages(boundary, recentMessages)
}
```

**Compaction types**:

| Type | Trigger |
|------|---------|
| `autoCompact` | Automatic token threshold detection |
| `reactiveCompact` | `prompt_too_long` API error response |
| `microCompact` | Tool output size reduction only |

**Key files**: `services/compact/autoCompact.ts`, `services/compact/compact.ts`

---

## Task System (tasks/ + utils/task/)

Two parallel task systems operate concurrently:

**System 1: TodoWrite/TaskCreate (agent planning tasks)**
- `AppState.todos` — agent tracks its own work steps in reactive state

**System 2: Task framework (runtime execution tasks)**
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

## Background Tasks (tasks/LocalShellTask/)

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

**Key mechanisms**:
1. **Stall Watchdog**: Detects if a command is waiting for interactive input
2. **Disk output**: Background command output written to `~/.claude/tasks/{taskId}/output`
3. **XML notifications**: `<task_notification>` tags injected into the main conversation

**Key files**: `tasks/LocalShellTask/LocalShellTask.tsx`, `utils/messageQueueManager.ts`

---

## Agent Teams (utils/teammateMailbox.ts)

```typescript
// Mailbox path: ~/.claude/teams/{team_name}/inboxes/{agent_name}.json
export type TeammateMessage = {
  from: string
  text: string
  timestamp: string
  read: boolean
  color?: string    // sender color for UI differentiation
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

## Team Protocols (SendMessageTool)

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

## In-Process Teammates (InProcessTeammateTask)

```typescript
// Isolated via AsyncLocalStorage — no new process required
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

**Autonomous task claiming**:
1. Teammate is provisioned with `TaskList + TaskGet + TaskUpdate` tools
2. When idle, proactively calls `TaskList` to check for pending tasks
3. Calls `TaskUpdate(status: "in_progress")` to claim a task
4. After completion, calls `TaskUpdate(status: "completed")` and returns to step 2

**Key files**: `tasks/InProcessTeammateTask/InProcessTeammateTask.tsx`, `utils/swarm/`

---

## Worktree Isolation (utils/worktree.ts)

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

**Safety and isolation properties**:

| Property | Implementation |
|----------|----------------|
| Auto cleanup | Worktree and branch deleted automatically when no changes exist |
| Path safety | `validateWorktreeSlug()` prevents directory traversal attacks |
| Settings inheritance | Parent `.claude/settings.json` is copied into the new worktree |

**Key files**: `utils/worktree.ts`, `tools/EnterWorktreeTool/`, `tools/AgentTool/AgentTool.tsx`

---

## Architectural Summary

| Dimension | Design choice |
|-----------|---------------|
| Language | TypeScript (Bun runtime) |
| Response model | Streaming `AsyncGenerator` |
| State | `AppState` global reactive store |
| Tool interface | `class implements ToolDef` |
| Permissions | `checkPermissions()` + rule engine |
| UI | React + Ink terminal components |
| Error recovery | `max_output_tokens` recovery loop |
| Observability | Analytics events + performance tracing |

**Core architectural insight**: The agent loop itself (`while(true)` + `stop_reason` check) is a thin core. All production capability lives in the surrounding harness — tools, permissions, compaction, team coordination, worktree isolation. The model reasons; the harness acts.

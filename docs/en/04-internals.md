# Claude Code Internal Mechanisms -- Deep Dive

> Topics: State management, tool hooks, query engine, UI components, command logic
> Corresponding Claude Code source (TypeScript/Bun)

---

## 1. State Management (AppState)

### Architecture overview

```
state/
├── AppStateStore.ts    ← AppState type definition + getDefaultAppState()
├── AppState.tsx        ← React Provider component
├── store.ts            ← underlying Store implementation (useSyncExternalStore)
├── selectors.ts        ← state selectors
└── onChangeAppState.ts ← state change listeners
```

### AppState type structure

AppState is Claude Code's **global single source of truth**, containing all runtime data:

```typescript
// AppStateStore.ts:89
type AppState = DeepImmutable<{
  // Base config
  settings: SettingsJson          // user settings (settings.json)
  verbose: boolean
  mainLoopModel: ModelSetting     // current model

  // UI state
  expandedView: 'none' | 'tasks' | 'teammates'
  footerSelection: FooterItem | null
  spinnerTip?: string

  // Permissions
  toolPermissionContext: ToolPermissionContext

  // Multi-agent collaboration
  agentNameRegistry: Map<string, AgentId>  // named agent registry
  foregroundedTaskId?: string              // foregrounded task ID
  viewingAgentTaskId?: string              // teammate being viewed

  // Task system
  tasks: { [taskId: string]: TaskState }

  // MCP servers
  mcp: {
    clients: MCPServerConnection[]
    tools: Tool[]
    commands: Command[]
    resources: Record<string, ServerResource[]>
  }

  // Todos (s03/s07)
  todos: { [agentId: string]: TodoList }

  // Bridge (remote connection)
  replBridgeEnabled: boolean
  replBridgeConnected: boolean

  // Speculative execution (predict next tool call)
  speculation: SpeculationState
}>
```

### Store implementation pattern

```typescript
// state/store.ts (simplified)
// Uses React's useSyncExternalStore pattern

export function createStore(initialState: AppState, onChange?) {
  let state = initialState

  return {
    getState: () => state,
    setState: (updater) => {
      const newState = typeof updater === 'function' ? updater(state) : updater
      const oldState = state
      state = newState
      onChange?.({ newState, oldState })
      // Notify all subscribers (React re-render)
      listeners.forEach(l => l())
    },
    subscribe: (listener) => {
      listeners.add(listener)
      return () => listeners.delete(listener)
    }
  }
}
```

### State update pattern

```typescript
// In tool call():
context.setAppState(prev => ({
  ...prev,
  todos: { ...prev.todos, [key]: newTodos }
}))

// In task system:
updateTaskState<LocalShellTaskState>(taskId, setAppState, task => ({
  ...task,
  status: 'completed'
}))
```

### Correspondence to teaching versions

```
Teaching TodoManager.items (memory)
  ↓ corresponds to
Production AppState.todos[agentId] (React reactive state)

Teaching TaskManager.tasks (file)
  ↓ corresponds to
Production AppState.tasks[taskId] (memory + optional persistence)
```

---

## 2. Tool Hooks (Tool Permission Hooks)

### Architecture overview

```
hooks/
├── useCanUseTool.tsx        ← core hook: decides whether to allow tool calls
├── toolPermission/
│   ├── PermissionContext.ts ← permission context creation
│   ├── handlers/
│   │   ├── interactiveHandler.ts   ← interactive mode (ask user)
│   │   ├── coordinatorHandler.ts   ← coordinator mode (team lead)
│   │   └── swarmWorkerHandler.ts   ← swarm worker mode
│   └── permissionLogging.ts ← permission decision logging
```

### useCanUseTool -- core permission hook

```typescript
// hooks/useCanUseTool.tsx:27
type CanUseToolFn = (
  tool: Tool,
  input: Input,
  toolUseContext: ToolUseContext,
  assistantMessage: AssistantMessage,
  toolUseID: string,
  forceDecision?: PermissionDecision
) => Promise<PermissionDecision>
```

**Decision flow**:

```
Tool call
  ↓
hasPermissionsToUseTool()  ← check rules (allowlist/denylist/ask)
  ↓
result.behavior === 'allow'?
  ├── yes: execute directly
  └── no:
      ├── 'ask': pause, show permission request UI, wait for user
      └── 'deny': return error tool_result
```

### Permission decision sources

```typescript
// utils/permissions/permissions.ts
// Checked in priority order:
// 1. Global bypass mode (--dangerously-skip-permissions)
// 2. Rule engine (allow/deny rules in settings.json)
// 3. Classifier (auto-mode automatic approval)
// 4. Requires user confirmation (ask)
```

### Permission modes

```typescript
type PermissionMode =
  | 'default'           // standard mode: dangerous operations require confirmation
  | 'acceptEdits'       // auto-accept file edits
  | 'bypassPermissions' // skip all permission checks
  | 'plan'              // plan mode: generate plan before executing
```

### Integration with query.ts

```typescript
// services/tools/toolOrchestration.ts (simplified):
for (const toolCall of toolCalls) {
  const decision = await canUseTool(tool, input, context, assistantMsg, toolUseID)

  if (decision.behavior === 'deny') {
    results.push(createErrorToolResult(toolUseID, "Permission denied"))
    continue
  }

  if (decision.behavior === 'ask') {
    await waitForUserApproval(decision)
  }

  const result = await tool.call(decision.updatedInput ?? input, context)
  results.push(result)
}
```

---

## 3. Query Engine

### Architecture overview

```
query.ts                  ← main query loop (production s01)
query/
├── config.ts             ← query config (QueryConfig)
├── deps.ts               ← dependency injection (QueryDeps)
├── stopHooks.ts          ← stop hook handling
├── tokenBudget.ts        ← token budget tracking
└── transitions.ts        ← loop transition types (Continue | Terminal)
services/
├── tools/
│   ├── toolOrchestration.ts     ← concurrent tool execution
│   └── StreamingToolExecutor.ts ← streaming tool execution
└── api/
    └── claude.ts                ← Anthropic API wrapper
```

### QueryConfig -- query configuration

```typescript
// query/config.ts
type QueryConfig = {
  // Snapshot once to avoid repeated reads inside the loop
  // feature() flags intentionally excluded (runtime-mutable)
  isInteractiveSession: boolean
  isNonInteractiveSession: boolean
  // ... other immutable config
}
```

### QueryDeps -- dependency injection

```typescript
// query/deps.ts
type QueryDeps = {
  uuid: () => string          // UUID generation (mockable)
}

export function productionDeps(): QueryDeps {
  return { uuid: () => randomUUID() }
}
```

### Complete query flow

```
query(params)
  └── queryLoop(params, consumedCommandUuids)
       ├── Initialize State
       ├── while(true):
       │   ├── Skill prefetch (skillPrefetch)
       │   ├── Memory prefetch (startRelevantMemoryPrefetch)
       │   ├── yield stream_request_start
       │   ├── Build API request
       │   │   ├── normalizeMessagesForAPI()
       │   │   ├── prependUserContext()
       │   │   └── appendSystemContext()
       │   ├── Call Anthropic API (streaming)
       │   ├── Process streaming response
       │   │   ├── yield each StreamEvent
       │   │   └── collect tool_use blocks
       │   ├── Check exit conditions
       │   │   ├── stop_reason != 'tool_use' → return Terminal
       │   │   ├── maxTurns reached → return Terminal
       │   │   └── token budget exhausted → return Terminal
       │   ├── Execute tools (runTools / StreamingToolExecutor)
       │   │   ├── canUseTool() permission check
       │   │   └── tool.call() concurrent execution
       │   ├── Check if compaction needed (autoCompact)
       │   └── Update state.messages
       └── return Terminal
```

---

## 4. UI Components (Ink + React)

### Tech stack

Claude Code uses **Ink** to render React components in the terminal:

```
Ink = React + terminal rendering
     (like React Native, but renders to terminal ANSI output)
```

### Component architecture

```
components/
├── permissions/
│   └── PermissionRequest.tsx  ← permission confirmation dialog
├── Spinner.tsx                ← loading animation
├── StatusBar.tsx              ← bottom status bar
└── ...

screens/
├── REPL.tsx                   ← main REPL interface
└── ...
```

### Tool UI rendering

Each tool implements `renderToolUseMessage()`:

```typescript
// tools/BashTool/UI.tsx (example)
export function renderToolUseMessage(input: BashInput) {
  return (
    <Box>
      <Text color="yellow">$ {input.command}</Text>
    </Box>
  )
}

export function renderToolResultMessage(output: string) {
  return (
    <Box borderStyle="round">
      <Text>{output.slice(0, 500)}</Text>
    </Box>
  )
}
```

### PermissionRequest -- permission request UI

```
// When a tool needs user confirmation:
//
// ┌─────────────────────────────────┐
// │ Allow bash command?             │
// │                                 │
// │ $ rm -rf ./build                │
// │                                 │
// │ [y] Yes  [n] No  [a] Always     │
// └─────────────────────────────────┘
```

---

## 5. Command Logic (commands.ts + commands/)

### Slash command system

```typescript
// commands.ts
type Command = {
  name: string           // e.g. "commit"
  description: string
  handler: (args, context) => Promise<void>
}
```

### Built-in commands (commands/ directory)

```
commands/
├── clear/          /clear   -- clear conversation history
├── compact/        /compact -- manually compact context
├── commit.ts       /commit  -- Git commit
├── config/         /config  -- configuration management
├── help/           /help    -- help
├── mcp/            /mcp     -- MCP server management
├── memory/         /memory  -- memory management
├── review.ts       /review  -- PR review
├── session/        /session -- session management
├── skills/         /skills  -- skill list
├── tasks/          /tasks   -- task list
├── vim/            /vim     -- vim mode
└── ...
```

### Command execution flow

```
User inputs "/commit"
  ↓
utils/messageQueueManager.ts: isSlashCommand()
  ↓
commands.ts: findCommand("commit")
  ↓
command.handler(args, context)
  ↓
(built-in commands execute directly; skill commands execute via SkillTool)
```

---

## 6. Feature Flag System

### `feature()` function

```typescript
// Compile-time feature flags provided by bun:bundle
// Decides at build time whether to include code (dead code elimination)

feature('PROACTIVE')           // proactive mode (heartbeat)
feature('KAIROS')              // assistant mode
feature('AGENT_TRIGGERS')      // scheduled tasks
feature('VOICE_MODE')          // voice mode
feature('VERIFICATION_AGENT')  // verification agent
feature('CONTEXT_COLLAPSE')    // context collapse
feature('REACTIVE_COMPACT')    // reactive compaction
```

### GrowthBook runtime feature flags

```typescript
// services/analytics/growthbook.ts
// Runtime A/B testing and feature flags

getFeatureValue_CACHED_MAY_BE_STALE('tengu_auto_background_agents', false)
// Note: _CACHED_MAY_BE_STALE means the value may be stale
// Don't use in scenarios requiring real-time values
```

---

## 7. Architecture Summary: Why This Design

### Unidirectional data flow

```
User input
  ↓
query.ts (agent loop)
  ↓
Tool execution → context.setAppState() updates state
  ↓
AppState changes
  ↓
React re-renders UI
```

### Separation of concerns

```
query.ts       ← agent logic (pure function, testable)
AppState       ← UI state (React-managed)
Task system    ← runtime tasks (lifecycle management)
Tools          ← capabilities (permissions + execution + rendering)
Commands       ← user interaction (/slash commands)
```

### Why async generator?

```typescript
// query.ts returns AsyncGenerator instead of Promise
// Reason: supports streaming rendering

// With Promise:
const result = await query(params)  // wait for everything before rendering
// User sees: long blank → sudden full content

// With AsyncGenerator:
for await (const event of query(params)) {
  render(event)  // render immediately on each token/tool call
}
// User sees: real-time streaming output
```

This is the core of harness engineering: **agent logic stays the same, harness determines user experience.**

# Claude Code Internal Mechanisms -- Deep Dive

> Topics: State management, tool permission hooks, query engine, UI components, command logic, feature flags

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

`AppState` is Claude Code's global single source of truth, containing all runtime data:

```typescript
// AppStateStore.ts:89
type AppState = DeepImmutable<{
  // Base configuration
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
  foregroundedTaskId?: string              // currently foregrounded task
  viewingAgentTaskId?: string              // teammate currently displayed

  // Task system
  tasks: { [taskId: string]: TaskState }

  // MCP servers
  mcp: {
    clients: MCPServerConnection[]
    tools: Tool[]
    commands: Command[]
    resources: Record<string, ServerResource[]>
  }

  // Todos
  todos: { [agentId: string]: TodoList }

  // Bridge (remote connection)
  replBridgeEnabled: boolean
  replBridgeConnected: boolean

  // Speculative execution (predict next tool call)
  speculation: SpeculationState
}>
```

`DeepImmutable<T>` wraps the entire state tree as readonly at the type level, enforcing the pattern that state is replaced rather than mutated. All updates go through `setAppState`, which calls the `setState` function that notifies React subscribers.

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
      // Notify all React subscribers — triggers re-render
      listeners.forEach(l => l())
    },
    subscribe: (listener) => {
      listeners.add(listener)
      return () => listeners.delete(listener)
    }
  }
}
```

This is a standard `useSyncExternalStore`-compatible store: it maintains a subscriber set and notifies all subscribers synchronously after every state update. React's concurrent rendering can call `getState()` at any time to check whether a re-render is needed.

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

The functional update form (`prev => ...`) is used throughout to avoid stale closure issues: the updater always receives the current state at the time of the update, not the state captured when the closure was created.

### State mapping across systems

```
TodoManager (in-memory items)
  ↓ corresponds to
AppState.todos[agentId] (React reactive state, per-agent isolation)

TaskManager (file-persisted tasks)
  ↓ corresponds to
AppState.tasks[taskId] (in-memory with optional persistence)
```

---

## 2. Tool Permission Hooks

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
Tool call arrives
  ↓
hasPermissionsToUseTool()  ← evaluate rules (allowlist/denylist/ask)
  ↓
result.behavior === 'allow'?
  ├── yes: execute immediately
  └── no:
      ├── 'ask': pause loop, render permission dialog, wait for user response
      └── 'deny': return error tool_result, loop continues with next tool
```

### Permission decision sources

```typescript
// utils/permissions/permissions.ts
// Evaluated in priority order:
// 1. Global bypass mode (--dangerously-skip-permissions)
// 2. Rule engine (allow/deny rules in settings.json)
// 3. Classifier (auto-mode automatic approval heuristics)
// 4. Requires user confirmation (ask)
```

The rule engine evaluates rules in order. If a matching allow rule is found, the tool call is permitted without prompting. If a matching deny rule is found, it is blocked. If no rule matches, the decision falls through to the classifier or the interactive confirmation prompt.

### Permission modes

```typescript
type PermissionMode =
  | 'default'           // standard mode: dangerous operations require confirmation
  | 'acceptEdits'       // auto-accept all file edit operations
  | 'bypassPermissions' // skip all permission checks
  | 'plan'              // plan mode: generate plan before executing any tools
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

`decision.updatedInput` allows the permission layer to modify the tool's input before execution. This is used in scenarios where the user approves a tool call but with adjusted parameters (e.g., approving a bash command with a modified argument).

---

## 3. Query Engine

### Architecture overview

```
query.ts                  ← main agent loop
query/
├── config.ts             ← query configuration (QueryConfig)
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
  // Snapshot once at query start to avoid repeated reads inside the loop
  // feature() flags are intentionally excluded (they are runtime-mutable)
  isInteractiveSession: boolean
  isNonInteractiveSession: boolean
  // ... other immutable configuration
}
```

Snapshotting config at the start of each query ensures consistent behavior within a single query, even if the underlying configuration changes while the loop is running.

### QueryDeps -- dependency injection

```typescript
// query/deps.ts
type QueryDeps = {
  uuid: () => string          // UUID generation (injectable for testing)
}

export function productionDeps(): QueryDeps {
  return { uuid: () => randomUUID() }
}
```

Injecting dependencies like UUID generation makes the query loop fully unit-testable: tests can inject a deterministic UUID generator to produce reproducible tool use IDs.

### Complete query execution flow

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
       │   │   ├── canUseTool() permission check per tool
       │   │   └── tool.call() with concurrent execution
       │   ├── Check if compaction needed (autoCompact)
       │   └── Update state.messages
       └── return Terminal
```

Skill and memory prefetch steps run before the API call to warm caches asynchronously. By the time the model's response arrives and a skill or memory lookup is needed, the prefetch may already be complete.

---

## 4. UI Components (Ink + React)

### Technology stack

Claude Code renders its terminal UI using **Ink**, a library that renders React component trees to terminal ANSI output:

```
Ink = React + terminal rendering
     (analogous to React Native, but targeting terminal emulators)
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

Each tool implements `renderToolUseMessage()` and `renderToolResultMessage()`:

```typescript
// tools/BashTool/UI.tsx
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

This design means each tool controls its own visual representation. The REPL does not need to know anything about a tool's input or output format — it calls the render function and lets Ink handle layout.

### PermissionRequest -- permission confirmation UI

```
// When a tool requires user confirmation:
//
// ┌─────────────────────────────────┐
// │ Allow bash command?             │
// │                                 │
// │ $ rm -rf ./build                │
// │                                 │
// │ [y] Yes  [n] No  [a] Always     │
// └─────────────────────────────────┘
```

The `[a] Always` option adds an allow rule to the session's permission context so that subsequent identical operations are permitted without further prompting.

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

### Built-in commands

```
commands/
├── clear/          /clear   -- clear conversation history
├── compact/        /compact -- manually trigger context compaction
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

Slash commands bypass the agent loop entirely — they execute synchronously against the current context rather than being interpreted by the LLM. This is why `/clear` can immediately clear the conversation: it writes directly to `AppState` via `context.setAppState`.

---

## 6. Feature Flag System

### Build-time feature flags (`feature()`)

```typescript
// Compile-time feature flags provided by bun:bundle
// Resolved at build time — unused branches are dead-code eliminated

feature('PROACTIVE')           // proactive mode (heartbeat)
feature('KAIROS')              // assistant mode
feature('AGENT_TRIGGERS')      // scheduled tasks
feature('VOICE_MODE')          // voice mode
feature('VERIFICATION_AGENT')  // verification agent
feature('CONTEXT_COLLAPSE')    // context collapse
feature('REACTIVE_COMPACT')    // reactive compaction
```

Because these are evaluated at build time by the bundler, disabled features produce no runtime overhead — the code is stripped from the bundle entirely.

### GrowthBook runtime feature flags

```typescript
// services/analytics/growthbook.ts
// Runtime A/B testing and gradual rollout

getFeatureValue_CACHED_MAY_BE_STALE('tengu_auto_background_agents', false)
// The _CACHED_MAY_BE_STALE suffix signals: this value is fetched asynchronously
// and may be stale. Do not use it where real-time accuracy is required.
```

Runtime flags are fetched from GrowthBook and cached locally. The naming convention (`_CACHED_MAY_BE_STALE`) is a deliberate signal in the codebase to remind callers that the value is not guaranteed to be current.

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

Data flows in one direction. Tools do not call into the UI; they update `AppState`. The UI observes `AppState` and re-renders. This makes the system predictable: given an `AppState` snapshot, the UI is fully determined.

### Separation of concerns

```
query.ts       ← agent logic (pure function, independently testable)
AppState       ← UI state (React-managed, reactive)
Task system    ← runtime task lifecycle management
Tools          ← capabilities (permissions + execution + rendering)
Commands       ← user interaction (/slash commands)
```

### Why async generator?

```typescript
// query.ts returns AsyncGenerator<StreamEvent> instead of Promise<Result>
// This enables streaming rendering of partial output

// With Promise:
const result = await query(params)  // block until everything completes
// User experience: blank screen, then sudden full output

// With AsyncGenerator:
for await (const event of query(params)) {
  render(event)  // render each token / tool call result as it arrives
}
// User experience: real-time streaming output
```

The choice to make `query` a streaming generator is a UI/UX decision, not an agent logic decision. The agent loop's reasoning behavior is identical either way. The generator interface allows the harness layer to stream output to the terminal incrementally without changing the loop implementation.

**Core design principle**: Agent logic stays minimal and pure. The harness — permissions, state management, UI rendering, compaction, team coordination — handles everything else. This separation is what makes Claude Code's individual components testable, replaceable, and extensible independently.

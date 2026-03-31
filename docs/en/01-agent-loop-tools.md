# Agent Loop & Tool Dispatch -- Production Deep Dive

> Source files: `query.ts`, `tools.ts`, `Tool.ts`, `tools/BashTool/`

---

## The Agent Loop (query.ts)

### Structure of queryLoop

```
query.ts
├── query()              ← public entry point, wraps queryLoop
│   └── queryLoop()      ← the actual while(true) loop
│       ├── each iteration:
│       │   ├── yield stream_request_start
│       │   ├── call API (streaming)
│       │   ├── check stop_reason
│       │   ├── execute tools (runTools)
│       │   └── update state.messages
│       └── return Terminal (termination reason)
```

**Key code locations**:

```typescript
// query.ts:219 -- public entry point
export async function* query(params: QueryParams): AsyncGenerator<...> {
  const consumedCommandUuids: string[] = []
  const terminal = yield* queryLoop(params, consumedCommandUuids)
  for (const uuid of consumedCommandUuids) {
    notifyCommandLifecycle(uuid, 'completed')
  }
  return terminal
}

// query.ts:241 -- core loop
async function* queryLoop(params, consumedCommandUuids) {
  let state: State = {
    messages: params.messages,
    toolUseContext: params.toolUseContext,
    turnCount: 1,
    // ... other tracking fields
  }

  while (true) {
    const { messages, toolUseContext, ... } = state

    // 1. Make LLM request (streaming)
    yield { type: 'stream_request_start' }

    // 2. Check stop condition
    if (response.stop_reason !== 'tool_use') {
      return { type: 'stop', reason: response.stop_reason }
    }

    // 3. Execute tools (concurrent when multiple tool calls arrive)
    const toolResults = await runTools(toolCalls, toolUseContext)

    // 4. Update messages
    state = { ...state, messages: [...messages, assistantMsg, ...toolResults] }
  }
}
```

### Loop exit conditions

The loop has multiple exit paths beyond the basic `stop_reason` check:

```typescript
// 1. Model stops calling tools
response.stop_reason !== 'tool_use'

// 2. Max turns reached
state.turnCount >= maxTurns

// 3. Token budget exhausted
budgetTracker.isExhausted()

// 4. max_output_tokens recovery exceeded
state.maxOutputTokensRecoveryCount >= MAX_OUTPUT_TOKENS_RECOVERY_LIMIT
```

### State object -- cross-iteration tracking

The loop carries a `State` object across iterations rather than relying on mutable local variables:

```typescript
// query.ts:204
type State = {
  messages: Message[]
  toolUseContext: ToolUseContext
  autoCompactTracking: AutoCompactTrackingState | undefined  // context compaction
  maxOutputTokensRecoveryCount: number                       // error recovery
  hasAttemptedReactiveCompact: boolean                       // reactive compaction
  maxOutputTokensOverride: number | undefined
  pendingToolUseSummary: Promise<...> | undefined
  stopHookActive: boolean | undefined
  turnCount: number
  transition: Continue | undefined                           // why previous iteration continued
}
```

This design makes the loop's behavior fully reconstructible from the `State` snapshot at any point — important for debugging, testing, and enabling context compaction mid-loop without losing turn tracking.

---

## Tool Dispatch (tools.ts + Tool.ts)

### The ToolDef interface

Each tool is an object implementing the `ToolDef` interface:

```typescript
// Tool.ts (core interface, simplified)
interface ToolDef<InputSchema, Output> {
  name: string                                    // tool name (dispatch key)
  description(): Promise<string>                  // description sent to LLM
  inputSchema: ZodSchema                          // input validation
  isEnabled(): boolean                            // feature flag
  checkPermissions(input): Promise<PermissionResult>  // permission check
  call(input, context): Promise<ToolResult<Output>>   // actual execution
  renderToolUseMessage(): ReactNode               // UI rendering
}
```

The `name` field acts as the dispatch key: when the LLM emits a `tool_use` block, the runtime finds the matching tool by name and calls it. This is functionally equivalent to a name-keyed handler map, but with structured per-tool permission logic, schema validation, and UI rendering attached.

### BashTool execution path

```
BashTool.call():
  1. checkPermissions() -- rule engine (allowlist/denylist/ask)
  2. Execute command (ShellCommand, streaming output support)
  3. Background execution support (run_in_background)
  4. Interactive input detection (peekForStdinData)
  5. Output truncation + formatting
  6. React UI rendering (progress bar, output preview)
```

### assembleToolPool -- runtime dispatch table

```typescript
// tools.ts (simplified)
export function assembleToolPool(context: ToolUseContext): Tool[] {
  const allTools = [
    BashTool,           // bash
    FileReadTool,       // read_file
    FileWriteTool,      // write_file
    FileEditTool,       // edit_file (exact text replacement)
    GlobTool,           // file pattern matching
    GrepTool,           // content search
    TodoWriteTool,      // task list
    AgentTool,          // subagent spawning
    SkillTool,          // skill loading
    SendMessageTool,    // team messaging
    EnterWorktreeTool,  // worktree isolation
    // ... 20+ more tools
  ]
  return allTools.filter(tool => tool.isEnabled(context))
}
```

The pool is assembled fresh for each query context. `isEnabled()` can check feature flags, permission modes, or context properties — for example, team messaging tools are only enabled when the agent is running inside a team session.

### Tool execution flow

```
Production (services/tools/toolOrchestration.ts):
  1. findToolByName(block.name, availableTools)
  2. tool.checkPermissions(block.input)
     - allow: proceed immediately
     - ask: pause loop, render permission dialog, wait for user response
     - deny: return error tool_result, loop continues
  3. tool.call(block.input, context)        ← actual execution
  4. tool.mapToolResultToToolResultBlockParam(output)  ← format result for API
```

The permission check at step 2 is what separates the production implementation from a naive handler map. Every tool invocation passes through the permission layer, enabling granular control over what the agent is allowed to do without modifying the loop itself.

---

## Core Design Points

1. **The loop is minimal by design**: The `while(true)` + `stop_reason` check is deliberately simple. All production complexity is layered into the `State` object, tool permission system, and compaction hooks — not into the loop itself.

2. **Tool interface evolution**: The `ToolDef` interface adds permissions, UI rendering, and feature flags on top of the fundamental `name -> handler` dispatch. The dispatch mechanism is unchanged; the interface around each handler is richer.

3. **Streaming generator**: `query` and `queryLoop` are `async function*` generators so the UI can render streaming output token by token instead of waiting for a complete response. This is a harness-layer rendering optimization that has no effect on agent reasoning logic.

4. **Concurrent tool execution**: When the model emits multiple `tool_use` blocks in a single response, `runTools` executes them concurrently. Tools that don't have side-effect dependencies on each other (e.g., multiple file reads) complete faster this way.

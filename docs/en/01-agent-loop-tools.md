# s01 + s02: Agent Loop & Tool Use -- Production Deep Dive

`[ s01 + s02 ]` → s03 > s04 > ... > s12

> Corresponding source: `query.ts`, `tools.ts`, `Tool.ts`, `tools/BashTool/`

---

## s01: What the Agent Loop Looks Like in Production

### Teaching version (30 lines)

```python
def agent_loop(messages):
    while True:
        response = client.messages.create(model, system, messages, tools)
        messages.append({"role": "assistant", "content": response.content})
        if response.stop_reason != "tool_use":
            return
        results = []
        for block in response.content:
            if block.type == "tool_use":
                output = TOOL_HANDLERS[block.name](**block.input)
                results.append({"type": "tool_result", "tool_use_id": block.id, "content": output})
        messages.append({"role": "user", "content": results})
```

### Production: `queryLoop` in `query.ts`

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

  while (true) {  // ← identical to teaching version
    const { messages, toolUseContext, ... } = state

    // 1. Make LLM request (streaming)
    yield { type: 'stream_request_start' }

    // 2. Check stop condition (identical to teaching version)
    if (response.stop_reason !== 'tool_use') {
      return { type: 'stop', reason: response.stop_reason }
    }

    // 3. Execute tools (identical to teaching, but concurrent)
    const toolResults = await runTools(toolCalls, toolUseContext)

    // 4. Update messages (identical to teaching version)
    state = { ...state, messages: [...messages, assistantMsg, ...toolResults] }
  }
}
```

### Production's additional loop controls

Teaching has one exit condition: `stop_reason != "tool_use"`. Production has several:

```typescript
// 1. Model stops calling tools (same as teaching)
response.stop_reason !== 'tool_use'

// 2. Max turns reached
state.turnCount >= maxTurns

// 3. Token budget exhausted
budgetTracker.isExhausted()

// 4. max_output_tokens recovery failed
state.maxOutputTokensRecoveryCount >= MAX_OUTPUT_TOKENS_RECOVERY_LIMIT
```

### State object -- cross-iteration state

Teaching uses local variables; production uses a `State` object:

```typescript
// query.ts:204
type State = {
  messages: Message[]
  toolUseContext: ToolUseContext
  autoCompactTracking: AutoCompactTrackingState | undefined  // s06
  maxOutputTokensRecoveryCount: number                       // error recovery
  hasAttemptedReactiveCompact: boolean                       // s06
  maxOutputTokensOverride: number | undefined
  pendingToolUseSummary: Promise<...> | undefined
  stopHookActive: boolean | undefined
  turnCount: number
  transition: Continue | undefined                           // why previous iteration continued
}
```

---

## s02: What Tool Dispatch Looks Like in Production

### Teaching version dispatch map

```python
TOOL_HANDLERS = {
    "bash":       lambda **kw: run_bash(kw["command"]),
    "read_file":  lambda **kw: run_read(kw["path"], kw.get("limit")),
    "write_file": lambda **kw: run_write(kw["path"], kw["content"]),
    "edit_file":  lambda **kw: run_edit(kw["path"], kw["old_text"], kw["new_text"]),
}
```

### Production: `ToolDef` interface

Each tool is an object implementing the `ToolDef` interface:

```typescript
// Tool.ts (core interface, simplified)
interface ToolDef<InputSchema, Output> {
  name: string                                    // tool name (dispatch key)
  description(): Promise<string>                  // description sent to LLM
  inputSchema: ZodSchema                          // input validation
  isEnabled(): boolean                            // feature flag
  checkPermissions(input): Promise<PermissionResult>  // permission check
  call(input, context): Promise<ToolResult<Output>>   // actual execution ← handler
  renderToolUseMessage(): ReactNode               // UI rendering
}
```

### BashTool vs teaching version run_bash

```
Teaching run_bash:
  1. Check dangerous command blocklist
  2. subprocess.run(command, timeout=120)
  3. Return stdout + stderr

Production BashTool:
  1. checkPermissions() -- rule engine (allowlist/denylist/ask)
  2. Execute command (ShellCommand, streaming output support)
  3. Background execution support (run_in_background)
  4. Interactive input detection (peekForStdinData)
  5. Output truncation + formatting
  6. React UI rendering (progress bar, output preview)
```

### assembleToolPool -- production dispatch map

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
    TodoWriteTool,      // s03: task list
    AgentTool,          // s04: subagent
    SkillTool,          // s05: skill loading
    SendMessageTool,    // s09: team messaging
    EnterWorktreeTool,  // s12: worktree
    // ... 20+ more tools
  ]
  return allTools.filter(tool => tool.isEnabled(context))
}
```

### Tool execution flow comparison

```
Teaching:
  handler = TOOL_HANDLERS[block.name]
  output = handler(**block.input)

Production (services/tools/toolOrchestration.ts):
  1. findToolByName(block.name, availableTools)
  2. tool.checkPermissions(block.input)     ← not in teaching version
     - allow: proceed
     - ask: pause, wait for user approval
     - deny: return error
  3. tool.call(block.input, context)        ← actual execution
  4. tool.mapToolResultToToolResultBlockParam(output)  ← format result
```

---

## Core Insights

1. **Loop structure is identical**: The `while(true)` + `stop_reason` check is the same in both versions. All production complexity is in the **surrounding mechanisms**, not the loop itself.

2. **Tool interface evolution**: Teaching's `lambda` handler evolved into production's `ToolDef` interface, adding permissions, UI rendering, and feature flags. But the dispatch essence is unchanged: `name -> handler`.

3. **Streaming generator**: Production uses `async function*` so the UI can render streaming output in real time instead of waiting for the complete response. This is a harness-layer UI optimization that doesn't affect agent logic.

4. **Concurrent tool execution**: Production can execute tools concurrently when the model calls multiple tools at once; teaching version is serial.

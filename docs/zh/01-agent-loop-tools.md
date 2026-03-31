# s01 + s02: Agent Loop & Tool Use -- 源码深度拆解

`[ s01 + s02 ]` → s03 > s04 > ... > s12

> 对应源码: `query.ts`, `tools.ts`, `Tool.ts`, `tools/BashTool/`

---

## s01: Agent Loop 在生产代码中长什么样

### 教学版核心 (30行)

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

### 生产版: `query.ts` 中的 `queryLoop`

```
query.ts
├── query()              ← 公开入口, 包装 queryLoop
│   └── queryLoop()      ← 真正的 while(true) 循环
│       ├── 每轮迭代:
│       │   ├── yield stream_request_start
│       │   ├── 调用 API (流式)
│       │   ├── 检查 stop_reason
│       │   ├── 执行工具 (runTools)
│       │   └── 更新 state.messages
│       └── 返回 Terminal (终止原因)
```

**关键代码位置**:

```typescript
// query.ts:219 -- 公开入口
export async function* query(params: QueryParams): AsyncGenerator<...> {
  const consumedCommandUuids: string[] = []
  const terminal = yield* queryLoop(params, consumedCommandUuids)
  for (const uuid of consumedCommandUuids) {
    notifyCommandLifecycle(uuid, 'completed')
  }
  return terminal
}

// query.ts:241 -- 核心循环
async function* queryLoop(params, consumedCommandUuids) {
  let state: State = {
    messages: params.messages,
    toolUseContext: params.toolUseContext,
    turnCount: 1,
    // ... 其他追踪字段
  }

  while (true) {  // ← 与教学版完全一致
    const { messages, toolUseContext, ... } = state

    // 1. 发起 LLM 请求 (流式)
    yield { type: 'stream_request_start' }

    // 2. 检查停止条件 (与教学版一致)
    if (response.stop_reason !== 'tool_use') {
      return { type: 'stop', reason: response.stop_reason }
    }

    // 3. 执行工具 (与教学版一致, 但并发执行)
    const toolResults = await runTools(toolCalls, toolUseContext)

    // 4. 更新消息 (与教学版一致)
    state = { ...state, messages: [...messages, assistantMsg, ...toolResults] }
  }
}
```

### 生产版额外的循环控制

教学版只有一个退出条件: `stop_reason != "tool_use"`。生产版有多个:

```typescript
// query.ts 中的退出条件 (简化)
// 1. 模型停止调用工具 (与教学版一致)
response.stop_reason !== 'tool_use'

// 2. 达到最大轮次
state.turnCount >= maxTurns

// 3. token budget 耗尽
budgetTracker.isExhausted()

// 4. max_output_tokens 错误恢复失败
state.maxOutputTokensRecoveryCount >= MAX_OUTPUT_TOKENS_RECOVERY_LIMIT
```

### State 对象 -- 循环间状态

教学版用局部变量, 生产版用 `State` 对象:

```typescript
// query.ts:204
type State = {
  messages: Message[]
  toolUseContext: ToolUseContext
  autoCompactTracking: AutoCompactTrackingState | undefined  // s06
  maxOutputTokensRecoveryCount: number                       // 错误恢复
  hasAttemptedReactiveCompact: boolean                       // s06
  maxOutputTokensOverride: number | undefined
  pendingToolUseSummary: Promise<...> | undefined
  stopHookActive: boolean | undefined
  turnCount: number
  transition: Continue | undefined                           // 上一轮的继续原因
}
```

---

## s02: Tool Dispatch 在生产代码中长什么样

### 教学版 dispatch map

```python
TOOL_HANDLERS = {
    "bash":       lambda **kw: run_bash(kw["command"]),
    "read_file":  lambda **kw: run_read(kw["path"], kw.get("limit")),
    "write_file": lambda **kw: run_write(kw["path"], kw["content"]),
    "edit_file":  lambda **kw: run_edit(kw["path"], kw["old_text"], kw["new_text"]),
}
```

### 生产版: `ToolDef` 接口

每个工具是一个实现 `ToolDef` 接口的对象:

```typescript
// Tool.ts (核心接口, 简化)
interface ToolDef<InputSchema, Output> {
  name: string                                    // 工具名 (dispatch key)
  description(): Promise<string>                  // 发给 LLM 的描述
  inputSchema: ZodSchema                          // 输入验证
  isEnabled(): boolean                            // 特性开关
  checkPermissions(input): Promise<PermissionResult>  // 权限检查
  call(input, context): Promise<ToolResult<Output>>   // 实际执行 ← handler
  renderToolUseMessage(): ReactNode               // UI 渲染
}
```

### BashTool 对比教学版 run_bash

```
教学版 run_bash:
  1. 检查危险命令黑名单
  2. subprocess.run(command, timeout=120)
  3. 返回 stdout + stderr

生产版 BashTool:
  1. checkPermissions() -- 规则引擎 (allowlist/denylist/ask)
  2. 执行命令 (ShellCommand, 支持流式输出)
  3. 后台执行支持 (run_in_background)
  4. 交互式输入检测 (peekForStdinData)
  5. 输出截断 + 格式化
  6. React UI 渲染 (进度条, 输出预览)
```

### assembleToolPool -- 生产版 dispatch map

```typescript
// tools.ts (简化)
export function assembleToolPool(context: ToolUseContext): Tool[] {
  const allTools = [
    BashTool,           // bash
    FileReadTool,       // read_file
    FileWriteTool,      // write_file
    FileEditTool,       // edit_file (精确文本替换)
    GlobTool,           // 文件模式匹配
    GrepTool,           // 内容搜索
    TodoWriteTool,      // s03: 任务列表
    AgentTool,          // s04: 子 agent
    SkillTool,          // s05: skill 加载
    SendMessageTool,    // s09: 团队消息
    EnterWorktreeTool,  // s12: worktree
    // ... 20+ 更多工具
  ]
  return allTools.filter(tool => tool.isEnabled(context))
}
```

### 工具执行流程对比

```
教学版:
  handler = TOOL_HANDLERS[block.name]
  output = handler(**block.input)

生产版 (services/tools/toolOrchestration.ts):
  1. findToolByName(block.name, availableTools)
  2. tool.checkPermissions(block.input)     ← 教学版没有
     - allow: 继续
     - ask: 暂停, 等用户审批
     - deny: 返回错误
  3. tool.call(block.input, context)        ← 实际执行
  4. tool.mapToolResultToToolResultBlockParam(output)  ← 格式化
```

---

## 核心洞见

1. **循环结构完全一致**: `while(true)` + `stop_reason` 检查在教学版和生产版中完全相同。生产版的所有复杂性都在循环的**外围机制**上, 而不是循环本身。

2. **工具接口的演进**: 教学版的 `lambda` handler 演进为生产版的 `ToolDef` 接口, 增加了权限、UI 渲染、特性开关。但 dispatch 的本质不变: `name -> handler`。

3. **流式生成器**: 生产版用 `async function*` 使 UI 能实时渲染流式输出, 而不是等待完整响应。这是 harness 层的 UI 优化, 不影响 agent 逻辑。

4. **`runTools` 并发执行**: 生产版工具可以并发执行 (当模型一次调用多个工具时), 教学版是串行的。

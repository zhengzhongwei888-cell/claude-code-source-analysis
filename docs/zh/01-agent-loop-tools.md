# Agent Loop 与工具系统：源码深度拆解

> 对应源码: `query.ts`, `tools.ts`, `Tool.ts`, `tools/BashTool/`

---

## Agent Loop 的生产实现

### queryLoop 的整体结构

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

  while (true) {
    const { messages, toolUseContext, ... } = state

    // 1. 发起 LLM 请求 (流式)
    yield { type: 'stream_request_start' }

    // 2. 检查停止条件
    if (response.stop_reason !== 'tool_use') {
      return { type: 'stop', reason: response.stop_reason }
    }

    // 3. 执行工具 (并发执行)
    const toolResults = await runTools(toolCalls, toolUseContext)

    // 4. 更新消息
    state = { ...state, messages: [...messages, assistantMsg, ...toolResults] }
  }
}
```

### 循环退出条件

生产版有多个退出条件:

```typescript
// query.ts 中的退出条件 (简化)
// 1. 模型停止调用工具
response.stop_reason !== 'tool_use'

// 2. 达到最大轮次
state.turnCount >= maxTurns

// 3. token budget 耗尽
budgetTracker.isExhausted()

// 4. max_output_tokens 错误恢复失败
state.maxOutputTokensRecoveryCount >= MAX_OUTPUT_TOKENS_RECOVERY_LIMIT
```

### State 对象 -- 循环间状态

`State` 对象贯穿整个循环，承载了所有跨轮次的状态:

```typescript
// query.ts:204
type State = {
  messages: Message[]
  toolUseContext: ToolUseContext
  autoCompactTracking: AutoCompactTrackingState | undefined  // 上下文压缩追踪
  maxOutputTokensRecoveryCount: number                       // 错误恢复计数
  hasAttemptedReactiveCompact: boolean                       // 是否已尝试响应式压缩
  maxOutputTokensOverride: number | undefined
  pendingToolUseSummary: Promise<...> | undefined
  stopHookActive: boolean | undefined
  turnCount: number
  transition: Continue | undefined                           // 上一轮的继续原因
}
```

---

## 工具 dispatch 的生产实现

### ToolDef 接口

每个工具是一个实现 `ToolDef` 接口的对象:

```typescript
// Tool.ts (核心接口, 简化)
interface ToolDef<InputSchema, Output> {
  name: string                                    // 工具名 (dispatch key)
  description(): Promise<string>                  // 发给 LLM 的描述
  inputSchema: ZodSchema                          // 输入验证
  isEnabled(): boolean                            // 特性开关
  checkPermissions(input): Promise<PermissionResult>  // 权限检查
  call(input, context): Promise<ToolResult<Output>>   // 实际执行
  renderToolUseMessage(): ReactNode               // UI 渲染
}
```

### BashTool 的执行流程

BashTool 是最核心的工具，其执行流程说明了 ToolDef 接口的各个环节如何协同工作:

```
BashTool 执行流程:
  1. checkPermissions() -- 规则引擎 (allowlist/denylist/ask)
  2. 执行命令 (ShellCommand, 支持流式输出)
  3. 后台执行支持 (run_in_background)
  4. 交互式输入检测 (peekForStdinData)
  5. 输出截断 + 格式化
  6. React UI 渲染 (进度条, 输出预览)
```

### assembleToolPool -- 工具池组装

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
    TodoWriteTool,      // 任务列表
    AgentTool,          // 子 agent
    SkillTool,          // skill 加载
    SendMessageTool,    // 团队消息
    EnterWorktreeTool,  // worktree
    // ... 20+ 更多工具
  ]
  return allTools.filter(tool => tool.isEnabled(context))
}
```

### 工具执行流程

```
生产版 (services/tools/toolOrchestration.ts):
  1. findToolByName(block.name, availableTools)
  2. tool.checkPermissions(block.input)
     - allow: 继续
     - ask: 暂停, 等用户审批
     - deny: 返回错误
  3. tool.call(block.input, context)         ← 实际执行
  4. tool.mapToolResultToToolResultBlockParam(output)  ← 格式化
```

---

## 关键设计决策

### 流式生成器的必要性

`query.ts` 使用 `async function*` 而非普通异步函数:

```typescript
// 如果用 Promise:
const result = await query(params)  // 等待全部完成才渲染
// 用户体验: 长时间空白 → 突然出现全部内容

// 用 AsyncGenerator:
for await (const event of query(params)) {
  render(event)  // 每个 token/工具调用都立即渲染
}
// 用户体验: 实时流式输出
```

### runTools 并发执行

当模型在单轮响应中调用多个工具时，`runTools` 会并发执行它们（而非串行），显著缩短多工具任务的完成时间。

### 权限检查与 agent 循环的解耦

`checkPermissions()` 是工具接口的一部分，而不是 `queryLoop` 的一部分。这意味着:
- `queryLoop` 本身无需关心权限逻辑
- 每个工具可以定义自己的权限规则
- 权限模式（ask/allow/deny）对 agent 循环透明

**核心文件**: `query.ts`, `tools.ts`, `Tool.ts`, `tools/BashTool/BashTool.tsx`, `services/tools/toolOrchestration.ts`

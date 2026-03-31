# Claude Code 内部机制深度拆解

> 专题: 状态管理、工具钩子、查询引擎、UI 组件、命令逻辑
> 对应 Claude Code 源码 (TypeScript/Bun)

---

## 1. 状态管理 (AppState)

### 架构概览

```
state/
├── AppStateStore.ts    ← AppState 类型定义 + getDefaultAppState()
├── AppState.tsx        ← React Provider 组件
├── store.ts            ← 底层 Store 实现 (useSyncExternalStore)
├── selectors.ts        ← 状态选择器
└── onChangeAppState.ts ← 状态变更监听
```

### AppState 类型结构

AppState 是 Claude Code 的**全局单一状态**，包含所有运行时数据:

```typescript
// AppStateStore.ts:89
type AppState = DeepImmutable<{
  // 基础配置
  settings: SettingsJson          // 用户设置 (settings.json)
  verbose: boolean
  mainLoopModel: ModelSetting     // 当前使用的模型

  // UI 状态
  expandedView: 'none' | 'tasks' | 'teammates'
  footerSelection: FooterItem | null
  spinnerTip?: string

  // 权限
  toolPermissionContext: ToolPermissionContext

  // 多 agent 协作
  agentNameRegistry: Map<string, AgentId>  // 命名 agent 注册表
  foregroundedTaskId?: string              // 前台任务 ID
  viewingAgentTaskId?: string              // 正在查看的 teammate

  // 任务系统
  tasks: { [taskId: string]: TaskState }

  // MCP 服务器
  mcp: {
    clients: MCPServerConnection[]
    tools: Tool[]
    commands: Command[]
    resources: Record<string, ServerResource[]>
  }

  // Todos
  todos: { [agentId: string]: TodoList }

  // Bridge (远程连接)
  replBridgeEnabled: boolean
  replBridgeConnected: boolean
  // ...

  // 投机执行 (预测下一步工具调用)
  speculation: SpeculationState
}> & {
  // 排除 DeepImmutable 的字段 (包含函数类型)
  tasks: { [taskId: string]: TaskState }
}
```

### Store 实现模式

```typescript
// state/store.ts (简化)
// 使用 React 的 useSyncExternalStore 模式

export function createStore(initialState: AppState, onChange?) {
  let state = initialState

  return {
    getState: () => state,
    setState: (updater) => {
      const newState = typeof updater === 'function' ? updater(state) : updater
      const oldState = state
      state = newState
      onChange?.({ newState, oldState })
      // 通知所有订阅者 (React 重渲染)
      listeners.forEach(l => l())
    },
    subscribe: (listener) => {
      listeners.add(listener)
      return () => listeners.delete(listener)
    }
  }
}
```

### 状态更新模式

```typescript
// 在工具 call() 中更新状态:
context.setAppState(prev => ({
  ...prev,
  todos: { ...prev.todos, [key]: newTodos }
}))

// 在任务系统中更新:
updateTaskState<LocalShellTaskState>(taskId, setAppState, task => ({
  ...task,
  status: 'completed'
}))
```

### 为什么用全局单一状态

Claude Code 将 agent 逻辑（`query.ts`）和 UI 状态（`AppState`）分开管理。工具通过 `context.setAppState()` 更新状态，React 响应式地重渲染 UI，两者之间没有直接耦合。这使得 agent 逻辑可以独立测试，而 UI 始终反映最新状态。

---

## 2. 工具权限钩子 (Tool Permission Hooks)

### 架构概览

```
hooks/
├── useCanUseTool.tsx        ← 核心钩子: 决定是否允许工具调用
├── toolPermission/
│   ├── PermissionContext.ts ← 权限上下文创建
│   ├── handlers/
│   │   ├── interactiveHandler.ts   ← 交互模式 (询问用户)
│   │   ├── coordinatorHandler.ts   ← 协调器模式 (团队 lead)
│   │   └── swarmWorkerHandler.ts   ← Swarm worker 模式
│   └── permissionLogging.ts ← 权限决策日志
```

### useCanUseTool -- 核心权限钩子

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

**决策流程**:

```
工具调用
  ↓
hasPermissionsToUseTool()  ← 检查规则 (allowlist/denylist/ask)
  ↓
result.behavior === 'allow'?
  ├── yes: 直接执行
  └── no:
      ├── 'ask': 暂停, 显示权限请求 UI, 等待用户
      └── 'deny': 返回错误 tool_result
```

### 权限决策来源

```typescript
// utils/permissions/permissions.ts
// 按优先级检查:
// 1. 全局 bypass 模式 (--dangerously-skip-permissions)
// 2. 规则引擎 (settings.json 中的 allow/deny 规则)
// 3. 分类器 (auto-mode 自动审批)
// 4. 需要用户确认 (ask)
```

### 权限模式

```typescript
type PermissionMode =
  | 'default'           // 标准模式: 危险操作需要确认
  | 'acceptEdits'       // 自动接受文件编辑
  | 'bypassPermissions' // 跳过所有权限检查
  | 'plan'              // 计划模式: 先生成计划再执行
```

### 与 query.ts 的集成

```typescript
// query.ts 中的工具执行:
// canUseTool 函数在 QueryParams 中传入
// 每次工具调用前都会调用 canUseTool()

// services/tools/toolOrchestration.ts (简化):
for (const toolCall of toolCalls) {
  const decision = await canUseTool(tool, input, context, assistantMsg, toolUseID)

  if (decision.behavior === 'deny') {
    results.push(createErrorToolResult(toolUseID, "Permission denied"))
    continue
  }

  if (decision.behavior === 'ask') {
    // 暂停 agent 循环, 等待用户响应
    await waitForUserApproval(decision)
  }

  const result = await tool.call(decision.updatedInput ?? input, context)
  results.push(result)
}
```

---

## 3. 查询引擎 (Query Engine)

### 架构概览

```
query.ts                  ← 主查询循环
query/
├── config.ts             ← 查询配置 (QueryConfig)
├── deps.ts               ← 依赖注入 (QueryDeps)
├── stopHooks.ts          ← 停止钩子处理
├── tokenBudget.ts        ← Token 预算追踪
└── transitions.ts        ← 循环转换类型 (Continue | Terminal)
services/
├── tools/
│   ├── toolOrchestration.ts     ← 工具并发执行
│   └── StreamingToolExecutor.ts ← 流式工具执行
└── api/
    └── claude.ts                ← Anthropic API 封装
```

### QueryConfig -- 查询配置

```typescript
// query/config.ts
type QueryConfig = {
  // 快照一次, 避免循环内重复读取
  // feature() flags 故意排除 (运行时可变)
  isInteractiveSession: boolean
  isNonInteractiveSession: boolean
  // ... 其他不可变配置
}
```

### QueryDeps -- 依赖注入

```typescript
// query/deps.ts
type QueryDeps = {
  uuid: () => string          // UUID 生成 (可 mock)
  // ... 其他可注入依赖
}

// 生产版:
export function productionDeps(): QueryDeps {
  return { uuid: () => randomUUID() }
}
```

### Token Budget -- Token 预算追踪

```typescript
// query/tokenBudget.ts
// 当 token 使用量超过阈值 (+500k) 时, 自动继续 (不计入 maxTurns)

type BudgetTracker = {
  isExhausted(): boolean
  recordUsage(tokens: number): void
}
```

### 流式工具执行 (StreamingToolExecutor)

```typescript
// services/tools/StreamingToolExecutor.ts
// 支持工具在执行过程中流式输出进度
// 用于长时间运行的工具 (如 BashTool 执行耗时命令)

// 工具可以通过 yield 发送进度更新:
async *call(input, context) {
  yield { type: 'progress', data: 'Downloading...' }
  const result = await doWork()
  yield { type: 'result', data: result }
}
```

### 完整查询流程

```
query(params)
  └── queryLoop(params, consumedCommandUuids)
       ├── 初始化 State
       ├── while(true):
       │   ├── 技能预取 (skillPrefetch)
       │   ├── 记忆预取 (startRelevantMemoryPrefetch)
       │   ├── yield stream_request_start
       │   ├── 构建 API 请求
       │   │   ├── normalizeMessagesForAPI()
       │   │   ├── prependUserContext()
       │   │   └── appendSystemContext()
       │   ├── 调用 Anthropic API (流式)
       │   ├── 处理流式响应
       │   │   ├── yield 每个 StreamEvent
       │   │   └── 收集 tool_use blocks
       │   ├── 检查退出条件
       │   │   ├── stop_reason != 'tool_use' → return Terminal
       │   │   ├── maxTurns 达到 → return Terminal
       │   │   └── token budget 耗尽 → return Terminal
       │   ├── 执行工具 (runTools / StreamingToolExecutor)
       │   │   ├── canUseTool() 权限检查
       │   │   └── tool.call() 并发执行
       │   ├── 检查是否需要压缩 (autoCompact)
       │   └── 更新 state.messages
       └── return Terminal
```

---

## 4. UI 组件 (Ink + React)

### 技术栈

Claude Code 使用 **Ink** 在终端中渲染 React 组件:

```
Ink = React + 终端渲染
     (类似 React Native, 但渲染目标是终端 ANSI 输出)
```

### 组件架构

```
components/
├── permissions/
│   └── PermissionRequest.tsx  ← 权限确认对话框
├── Spinner.tsx                ← 加载动画
├── StatusBar.tsx              ← 底部状态栏
└── ...

screens/
├── REPL.tsx                   ← 主 REPL 界面
└── ...

ink/
└── ink.ts                     ← Ink 导出封装
```

### 工具 UI 渲染

每个工具实现 `renderToolUseMessage()` 方法，返回 React 组件:

```typescript
// tools/BashTool/UI.tsx (示例)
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

### PermissionRequest -- 权限请求 UI

```typescript
// components/permissions/PermissionRequest.tsx
// 当工具需要用户确认时显示:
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

## 5. 命令逻辑 (commands.ts + commands/)

### 斜杠命令系统

```typescript
// commands.ts
// 斜杠命令 (/commit, /review, /help...) 的注册和分发

type Command = {
  name: string           // e.g. "commit"
  description: string
  handler: (args, context) => Promise<void>
}
```

### 内置命令 (commands/ 目录)

```
commands/
├── clear/          /clear   -- 清除对话历史
├── compact/        /compact -- 手动压缩上下文
├── commit.ts       /commit  -- Git commit
├── config/         /config  -- 配置管理
├── help/           /help    -- 帮助
├── mcp/            /mcp     -- MCP 服务器管理
├── memory/         /memory  -- 记忆管理
├── review.ts       /review  -- PR review
├── session/        /session -- 会话管理
├── skills/         /skills  -- skill 列表
├── tasks/          /tasks   -- 任务列表
├── vim/            /vim     -- Vim 模式
└── ...
```

### Skill 命令 vs 内置命令

```typescript
// 两类命令都通过 commands.ts 管理:

// 1. 内置命令 (TypeScript 实现)
const clearCommand: Command = {
  name: 'clear',
  handler: async () => { /* 清除历史 */ }
}

// 2. Skill 命令 (.md 文件)
// ~/.claude/commands/my-skill.md
// 通过 SkillTool 执行

// 统一接口: findCommand(name, commands)
```

### 命令执行流程

```
用户输入 "/commit"
  ↓
utils/messageQueueManager.ts: isSlashCommand()
  ↓
commands.ts: findCommand("commit")
  ↓
command.handler(args, context)
  ↓
(内置命令直接执行, Skill 命令通过 SkillTool 执行)
```

---

## 6. 特性开关系统 (feature flags)

### `feature()` 函数

```typescript
// bun:bundle 提供的编译时特性开关
// 在构建时决定是否包含某段代码 (死代码消除)

feature('PROACTIVE')           // 主动模式 (心跳)
feature('KAIROS')              // 助手模式
feature('AGENT_TRIGGERS')      // 定时任务
feature('VOICE_MODE')          // 语音模式
feature('VERIFICATION_AGENT')  // 验证 agent
feature('CONTEXT_COLLAPSE')    // 上下文折叠
feature('REACTIVE_COMPACT')    // 响应式压缩
```

### GrowthBook 运行时特性开关

```typescript
// services/analytics/growthbook.ts
// 运行时 A/B 测试和特性开关

getFeatureValue_CACHED_MAY_BE_STALE('tengu_auto_background_agents', false)
// 注意: _CACHED_MAY_BE_STALE 表示值可能过期
// 不要在需要实时值的场景使用
```

---

## 7. 整体架构总结

### 单向数据流

```
用户输入
  ↓
query.ts (agent 循环)
  ↓
工具执行 → context.setAppState() 更新状态
  ↓
AppState 变更
  ↓
React 重渲染 UI
```

### 关注点分离

```
query.ts       ← agent 逻辑 (纯函数, 可测试)
AppState       ← UI 状态 (React 管理)
Task 系统      ← 运行时任务 (生命周期管理)
工具           ← 能力 (权限 + 执行 + 渲染)
命令           ← 用户交互 (/slash 命令)
```

### 为什么用 async generator

```typescript
// query.ts 返回 AsyncGenerator 而不是 Promise
// 目的: 支持流式渲染

// 如果用 Promise:
const result = await query(params)  // 等待全部完成才渲染
// 用户看到: 长时间空白 → 突然出现全部内容

// 用 AsyncGenerator:
for await (const event of query(params)) {
  render(event)  // 每个 token/工具调用 都立即渲染
}
// 用户看到: 实时流式输出
```

这一设计贯穿整个 Claude Code: agent 逻辑保持最简，harness 层负责用户体验——流式渲染、权限管理、状态同步、UI 更新——全部在循环之外解决，不影响 agent 本身的推理行为。

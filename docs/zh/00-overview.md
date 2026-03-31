# Claude Code 源码架构总览

> 源码语言: TypeScript (Bun 运行时)

---

## 总体架构

```
Claude Code 源码结构
=====================

query.ts              ← 核心 agent loop (queryLoop 函数)
tools.ts              ← 工具池组装 (assembleToolPool)
Tool.ts               ← Tool 接口定义
tools/
  BashTool/           ← bash 工具
  FileReadTool/       ← read_file 工具
  FileWriteTool/      ← write_file 工具
  FileEditTool/       ← edit_file 工具
  GlobTool/           ← 文件搜索工具
  GrepTool/           ← 内容搜索工具
  TodoWriteTool/      ← TodoWrite 工具
  AgentTool/          ← 子 agent 派生
  SkillTool/          ← skill 按需加载
  SendMessageTool/    ← 团队消息
  EnterWorktreeTool/  ← worktree 隔离
  ExitWorktreeTool/   ← worktree 退出
services/
  compact/            ← 上下文压缩
tasks/
  LocalShellTask/     ← 后台任务
  LocalAgentTask/     ← 后台 agent 任务
  InProcessTeammateTask/ ← 团队成员
utils/
  teammateMailbox.ts  ← JSONL 邮箱协议
  worktree.ts         ← worktree 管理
coordinator/          ← 团队协调
```

---

## Agent Loop (query.ts)

核心函数: `queryLoop()` (第 241 行起)

```typescript
// query.ts:241
async function* queryLoop(params, consumedCommandUuids) {
  let state: State = { messages, toolUseContext, ... }

  while (true) {
    // 1. 调用 LLM (流式)
    yield { type: 'stream_request_start' }

    // 2. 检查 stop_reason
    if (response.stop_reason !== 'tool_use') return terminal

    // 3. 执行工具, 收集结果
    const toolResults = await runTools(toolCalls, ...)

    // 4. 追加结果, 回到循环顶
    state = { ...state, messages: [...messages, toolResults] }
  }
}
```

**生产版循环特性**:

| 特性 | 说明 |
|------|------|
| 响应方式 | `async function*` 流式生成器，支持实时 UI 渲染 |
| 状态管理 | `State` 对象，含多个追踪字段 |
| 循环控制 | `stop_reason != "tool_use"` + `maxTurns` + token budget |
| 错误处理 | `max_output_tokens` 错误可触发恢复循环 |
| 上下文压缩 | `autoCompact` 在 token 阈值触发时自动压缩 |

**核心文件**: `query.ts:241` (`queryLoop`), `query.ts:219` (`query` 入口)

---

## 工具接口与 dispatch (tools.ts + Tool.ts)

每个工具实现 `ToolDef` 接口:

```typescript
// Tool.ts (简化)
interface ToolDef<I, O> {
  name: string
  description(): Promise<string>
  inputSchema: ZodSchema
  checkPermissions(input): Promise<PermissionResult>
  call(input, context): Promise<ToolResult<O>>
  renderToolUseMessage(): ReactNode
}
```

`assembleToolPool()` 函数负责组装工具池，相当于运行时的 dispatch map:

```typescript
// tools.ts (简化)
export function assembleToolPool(context): Tool[] {
  return [BashTool, FileReadTool, FileWriteTool, GlobTool, GrepTool, ...]
    .filter(tool => tool.isEnabled())
}
```

**工具接口关键设计**:

| 特性 | 说明 |
|------|------|
| 注册方式 | `class implements ToolDef`，而非简单函数映射 |
| 权限检查 | `checkPermissions()` 在每次工具调用前执行 |
| 渲染 | `renderToolUseMessage()` 输出 React 组件，驱动终端 UI |
| 特性开关 | `isEnabled()` + `feature()` flag 控制工具是否生效 |
| 工具数量 | 30+ 个 |

**核心文件**: `tools.ts`, `Tool.ts`, `tools/BashTool/BashTool.tsx`

---

## 任务规划 (tools/TodoWriteTool/)

```typescript
// TodoWriteTool.ts:65
async call({ todos }, context) {
  const todoKey = context.agentId ?? getSessionId()
  // agentId 隔离: 每个子 agent 有独立 todo 列表

  const allDone = todos.every(_ => _.status === 'completed')
  const newTodos = allDone ? [] : todos  // 全完成则清空

  context.setAppState(prev => ({
    ...prev,
    todos: { ...prev.todos, [todoKey]: newTodos },
  }))
}
```

**额外机制**:
1. **验证 nudge**: 完成 3+ 个任务但没有验证步骤时, 自动提醒生成 verification agent
2. **agentId 隔离**: 每个子 agent 有独立的 todo 列表
3. **TodoV2**: 更新版 `TaskCreate/TaskUpdate` 工具 (`isTodoV2Enabled()` 控制)

**核心文件**: `tools/TodoWriteTool/TodoWriteTool.ts`

---

## 子 Agent 派生 (tools/AgentTool/)

```typescript
// runAgent.ts (简化)
export async function* runAgent(params) {
  const messages: Message[] = []  // 全新 messages[]，与父级完全隔离
  const subagentContext = createSubagentContext(params)
  yield* query({ messages, systemPrompt, toolUseContext: subagentContext })
}
```

**AgentTool 输入 schema**:
```typescript
{
  description: string,
  prompt: string,
  subagent_type?: string,        // general-purpose, Plan, Explore...
  model?: 'sonnet'|'opus'|'haiku',
  run_in_background?: boolean,   // 后台任务
  isolation?: 'worktree',        // worktree 隔离
}
```

**核心文件**: `tools/AgentTool/AgentTool.tsx`, `tools/AgentTool/runAgent.ts`

---

## Skill 按需加载 (tools/SkillTool/)

Skill 以**子 agent** 方式执行，skill 文件内容作为子 agent 的 system prompt:

```typescript
// SkillTool.ts (简化)
async call({ skill, args }, context) {
  const command = findCommand(skill, getAllCommands(context))
  const { content, model } = parseFrontmatter(command.content)
  yield* runAgent({ systemPrompt: content, messages: [userMessage(args)] })
}
```

**Skill 文件格式**:
```markdown
---
description: 一句话描述
model: sonnet
allowed-tools: Bash, Read
---
# Skill 内容
```

**Skill 发现路径** (优先级高→低):
1. 项目级: `.claude/commands/*.md`
2. 用户级: `~/.claude/commands/*.md`
3. MCP 服务器提供的 prompts
4. 内置 skill

**核心文件**: `tools/SkillTool/SkillTool.ts`, `commands.ts`

---

## 上下文压缩 (services/compact/)

```
services/compact/
├── autoCompact.ts      ← 触发逻辑 (token 阈值检测)
├── compact.ts          ← 核心压缩 (forked agent 生成摘要)
├── microCompact.ts     ← 微压缩 (只压缩工具输出)
├── reactiveCompact.ts  ← 响应式压缩 (prompt_too_long 触发)
└── sessionMemoryCompact.ts ← 会话记忆压缩
```

**触发机制**:
```typescript
// autoCompact.ts:33
export function getEffectiveContextWindowSize(model: string): number {
  // 上下文窗口 - 为压缩摘要保留 20,000 token
  const reserved = Math.min(getMaxOutputTokensForModel(model), 20_000)
  return getContextWindowForModel(model) - reserved
}
```

**压缩流程**:
```typescript
// compact.ts (简化)
export async function compactConversation(messages, params) {
  const analysis = analyzeContext(messages)
  // 用 forked agent 生成摘要 (不污染主对话!)
  const summary = await runForkedAgent({ prompt: COMPACT_PROMPT, messages })
  const boundary = createCompactBoundaryMessage(summary)
  return buildPostCompactMessages(boundary, recentMessages)
}
```

**核心文件**: `services/compact/autoCompact.ts`, `services/compact/compact.ts`

---

## 任务系统 (tasks/ + utils/task/)

生产版有两套并行的任务系统:

**系统 1: TodoWrite/TaskCreate (agent 内部任务)**
- `AppState.todos` -- agent 追踪自己的工作步骤

**系统 2: Task 框架 (运行时任务)**
```typescript
interface Task {
  name: string
  type: string   // 'shell' | 'agent' | 'in_process_teammate' | 'remote_agent'
  kill(taskId, setAppState): Promise<void>
}
```

**任务类型**:
- `LocalShellTask` -- 后台 bash 命令
- `LocalAgentTask` -- 后台 agent 任务
- `InProcessTeammateTask` -- 同进程团队成员
- `RemoteAgentTask` -- 远程执行 agent

**核心文件**: `Task.ts`, `tasks/types.ts`, `utils/task/framework.ts`

---

## 后台任务 (tasks/LocalShellTask/)

```typescript
// LocalShellTask.tsx (简化)
export function createLocalShellTask(command, description, agentId) {
  const taskId = generateTaskId()
  const outputPath = getTaskOutputPath(taskId)
  const proc = spawn(command, { stdout: createWriteStream(outputPath) })

  // Stall Watchdog: 45秒无输出 + 末行像提示符 → 发送通知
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

**关键机制**:
1. **Stall Watchdog**: 检测命令是否在等待交互式输入
2. **磁盘输出**: 后台命令输出写入 `~/.claude/tasks/{taskId}/output`
3. **XML 通知**: `<task_notification>` 标签注入主对话

**核心文件**: `tasks/LocalShellTask/LocalShellTask.tsx`, `utils/messageQueueManager.ts`

---

## 团队消息协议 (utils/teammateMailbox.ts)

```typescript
// 邮箱路径: ~/.claude/teams/{team_name}/inboxes/{agent_name}.json
export type TeammateMessage = {
  from: string
  text: string
  timestamp: string
  read: boolean
  color?: string    // 发送方颜色 (UI 区分)
  summary?: string  // 5-10 词预览
}

// 写入邮箱 (带文件锁, 防并发冲突)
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

**核心文件**: `utils/teammateMailbox.ts`, `tools/SendMessageTool/SendMessageTool.ts`

---

## 结构化消息协议 (SendMessageTool)

```typescript
// SendMessageTool.ts -- 统一消息类型
const StructuredMessage = z.discriminatedUnion('type', [
  z.object({ type: z.literal('shutdown_request'), reason: z.string().optional() }),
  z.object({ type: z.literal('shutdown_response'), request_id: z.string(), approve: semanticBoolean() }),
  z.object({ type: z.literal('plan_approval_response'), request_id: z.string(), approve: semanticBoolean(), feedback: z.string().optional() }),
])
```

**关机协议**:
```
Lead                          Teammate
 |-- shutdown_request -------> |
 |<-- shutdown_response ------- |  {approve: true}
 |                              | (完成当前工具调用后退出)
```

**Plan 审批协议**:
```
Teammate (plan mode)          Lead
 |-- plan_approval_req -------> |
 |<-- plan_approval_res -------- |  {approve: true, feedback: "..."}
 | (开始执行计划)                |
```

**核心文件**: `tools/SendMessageTool/SendMessageTool.ts`, `coordinator/coordinatorMode.ts`

---

## 同进程 Agent 团队 (InProcessTeammateTask)

```typescript
// 同进程队友 -- 用 AsyncLocalStorage 隔离, 不需要新进程
export const InProcessTeammateTask: Task = {
  name: 'InProcessTeammateTask',
  type: 'in_process_teammate',
  async kill(taskId, setAppState) { killInProcessTeammate(taskId, setAppState) }
}

type InProcessTeammateTaskState = TaskStateBase & {
  status: 'running' | 'idle' | 'completed' | 'failed' | 'stopped'
  pendingUserMessages: string[]  // 待处理的消息队列
  shutdownRequested: boolean
}
```

**自治认领机制**:
1. 队友有 `TaskList + TaskGet + TaskUpdate` 工具
2. 空闲时主动调用 `TaskList` 查看 pending 任务
3. 调用 `TaskUpdate(status: "in_progress")` 认领任务
4. 执行完成后 `TaskUpdate(status: "completed")`, 回到步骤 2

**核心文件**: `tasks/InProcessTeammateTask/InProcessTeammateTask.tsx`, `utils/swarm/`

---

## Worktree 隔离 (utils/worktree.ts)

```typescript
// worktree 路径: .claude/worktrees/{slug}
export async function createAgentWorktree(slug: string) {
  validateWorktreeSlug(slug)  // 防路径穿越: 最长64字符, 只允许 [a-zA-Z0-9._-]

  const worktreePath = join(getCwd(), '.claude', 'worktrees', slug)
  await execFileNoThrow('git', ['worktree', 'add', worktreePath, '-b', `claude-worktree-${slug}`])

  // 复制 .claude/settings.json (继承父级设置)
  await copyFile(settingsPath, join(worktreePath, '.claude', 'settings.json'))

  return { path: worktreePath, branch: `claude-worktree-${slug}` }
}

// 清理: 无变更则自动删除
export async function removeAgentWorktree(path, branch) {
  const hasChanges = await hasWorktreeChanges(path, branch)
  if (!hasChanges) {
    await execFileNoThrow('git', ['worktree', 'remove', '--force', path])
    await execFileNoThrow('git', ['branch', '-d', branch])
  }
}
```

**关键设计点**:

| 特性 | 说明 |
|------|------|
| 自动清理 | 无变更时自动删除 worktree 和分支 |
| 路径安全 | `validateWorktreeSlug()` 防路径穿越攻击 |
| 设置继承 | 复制父级 `.claude/settings.json` 到新 worktree |

**核心文件**: `utils/worktree.ts`, `tools/EnterWorktreeTool/`, `tools/AgentTool/AgentTool.tsx`

---

## 架构总结

| 维度 | 设计选择 |
|------|---------|
| 语言运行时 | TypeScript (Bun) |
| 响应模式 | 流式 `AsyncGenerator` |
| 状态管理 | `AppState` 全局响应式 |
| 工具接口 | `class implements ToolDef` |
| 权限系统 | `checkPermissions()` + 规则引擎 |
| UI 渲染 | React + Ink 组件 |
| 错误恢复 | `max_output_tokens` 恢复循环 |
| 可观测性 | 分析事件 + 性能追踪 |

**核心设计原则**: agent loop 本身 (`while true + stop_reason`) 保持极简。所有复杂性都集中在 harness 层——工具、权限、压缩、团队协调、worktree 隔离。这种分层设计使 agent 逻辑与基础设施能力完全解耦。

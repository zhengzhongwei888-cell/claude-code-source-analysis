# Claude Code 源码拆解 -- 对照 s01-s12 学习笔记

> 对照项目: [learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) s01-s12 教学课程
> 源码语言: TypeScript (Bun 运行时)

---

## 总体架构

```
Claude Code 源码结构
=====================

query.ts              ← s01/s02 的核心: agent loop (queryLoop 函数)
tools.ts              ← s02: tool dispatch map (assembleToolPool)
Tool.ts               ← s02: Tool 接口定义
tools/
  BashTool/           ← s01/s02: bash 工具
  FileReadTool/       ← s02: read_file 工具
  FileWriteTool/      ← s02: write_file 工具
  FileEditTool/       ← s02: edit_file 工具
  GlobTool/           ← s02: 文件搜索工具
  GrepTool/           ← s02: 内容搜索工具
  TodoWriteTool/      ← s03: TodoWrite 工具
  AgentTool/          ← s04: 子 agent 派生
  SkillTool/          ← s05: skill 按需加载
  SendMessageTool/    ← s09/s10: 团队消息
  EnterWorktreeTool/  ← s12: worktree 隔离
  ExitWorktreeTool/   ← s12: worktree 退出
services/
  compact/            ← s06: 上下文压缩
tasks/
  LocalShellTask/     ← s08: 后台任务
  LocalAgentTask/     ← s08/s09: 后台 agent 任务
  InProcessTeammateTask/ ← s09/s11: 团队成员
utils/
  teammateMailbox.ts  ← s09/s10: JSONL 邮箱协议
  worktree.ts         ← s12: worktree 管理
coordinator/          ← s09/s10/s11: 团队协调
```

---

## s01 -- Agent Loop (query.ts)

**教学格言**: *"One loop & Bash is all you need"*

### 教学版 (Python)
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

### 生产版 (query.ts)
核心函数: `queryLoop()` (第 241 行起)

```typescript
// query.ts:241
async function* queryLoop(params, consumedCommandUuids) {
  let state: State = { messages, toolUseContext, ... }

  while (true) {  // ← 与教学版完全一致的 while(true)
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

**关键差异 (生产 vs 教学)**:

| 特性 | 教学版 | 生产版 |
|------|--------|--------|
| 响应方式 | 同步返回 | `async function*` 流式生成器 |
| 状态管理 | 简单 messages 列表 | `State` 对象含多个追踪字段 |
| 循环控制 | `stop_reason != "tool_use"` | 同 + `maxTurns` + token budget |
| 错误处理 | 无 | `max_output_tokens` 恢复循环 |
| 上下文压缩 | 无 | `autoCompact` 自动触发 |

**核心文件**: `query.ts:241` (`queryLoop`), `query.ts:219` (`query` 入口)

---

## s02 -- Tool Use (tools.ts + Tool.ts)

**教学格言**: *"加一个工具, 只加一个 handler"*

### 教学版 dispatch map
```python
TOOL_HANDLERS = {
    "bash":       lambda **kw: run_bash(kw["command"]),
    "read_file":  lambda **kw: run_read(kw["path"]),
    "write_file": lambda **kw: run_write(kw["path"], kw["content"]),
    "edit_file":  lambda **kw: run_edit(...),
}
```

### 生产版 Tool 接口 (Tool.ts)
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

### 生产版 dispatch (tools.ts)
`assembleToolPool()` 函数 = dispatch map 的生产版:

```typescript
// tools.ts (简化)
export function assembleToolPool(context): Tool[] {
  return [BashTool, FileReadTool, FileWriteTool, GlobTool, GrepTool, ...]
    .filter(tool => tool.isEnabled())
}
```

**关键差异**:

| 特性 | 教学版 | 生产版 |
|------|--------|--------|
| 注册方式 | `dict[name] = handler` | `class implements ToolDef` |
| 权限检查 | 无 | `checkPermissions()` 每次调用前执行 |
| 渲染 | 无 | `renderToolUseMessage()` React 组件 |
| 特性开关 | 无 | `isEnabled()` + `feature()` flag |
| 工具数量 | 4 个 | 30+ 个 |

**核心文件**: `tools.ts`, `Tool.ts`, `tools/BashTool/BashTool.tsx`

---

## s03 -- TodoWrite (tools/TodoWriteTool/)

**教学格言**: *"没有计划的 agent 走哪算哪"*

### 生产版 (TodoWriteTool.ts)

```typescript
// TodoWriteTool.ts:65
async call({ todos }, context) {
  const todoKey = context.agentId ?? getSessionId()
  // agentId 隔离: 每个子 agent 有独立 todo 列表!

  const allDone = todos.every(_ => _.status === 'completed')
  const newTodos = allDone ? [] : todos  // 全完成则清空

  context.setAppState(prev => ({
    ...prev,
    todos: { ...prev.todos, [todoKey]: newTodos },
  }))
}
```

**生产版额外机制**:
1. **验证 nudge**: 完成 3+ 个任务但没有验证步骤时, 自动提醒生成 verification agent
2. **agentId 隔离**: 每个子 agent 有独立的 todo 列表
3. **TodoV2**: 更新版 `TaskCreate/TaskUpdate` 工具 (`isTodoV2Enabled()` 控制)

**核心文件**: `tools/TodoWriteTool/TodoWriteTool.ts`

---

## s04 -- Subagents (tools/AgentTool/)

**教学格言**: *"大任务拆小, 每个小任务干净的上下文"*

### 生产版 (AgentTool.tsx + runAgent.ts)

```typescript
// runAgent.ts (简化)
export async function* runAgent(params) {
  const messages: Message[] = []  // 全新 messages[], 与教学版一致!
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
  run_in_background?: boolean,   // ← s08 后台任务
  isolation?: 'worktree',        // ← s12 worktree 隔离
}
```

**核心文件**: `tools/AgentTool/AgentTool.tsx`, `tools/AgentTool/runAgent.ts`

---

## s05 -- Skill Loading (tools/SkillTool/)

**教学格言**: *"用到什么知识, 临时加载什么知识"*

### 生产版 (SkillTool.ts)

Skill 在生产版中以**子 agent**方式执行:

```typescript
// SkillTool.ts (简化)
async call({ skill, args }, context) {
  const command = findCommand(skill, getAllCommands(context))
  const { content, model } = parseFrontmatter(command.content)
  // skill 内容 → 子 agent 的 system prompt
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

## s06 -- Context Compact (services/compact/)

**教学格言**: *"上下文总会满, 要有办法腾地方"*

### 生产版压缩架构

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

**关键差异**:

| 特性 | 教学版 | 生产版 |
|------|--------|--------|
| 触发 | 手动 | 自动 (token 阈值) |
| 摘要生成 | 同一个 agent | `runForkedAgent()` (隔离) |
| 边界标记 | 无 | `SystemCompactBoundaryMessage` |
| 压缩类型 | 3 层手动 | autoCompact + reactiveCompact + microCompact |

**核心文件**: `services/compact/autoCompact.ts`, `services/compact/compact.ts`

---

## s07 -- Task System (tasks/ + utils/task/)

**教学格言**: *"大目标要拆成小任务, 排好序, 记在磁盘上"*

### 生产版任务架构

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

## s08 -- Background Tasks (tasks/LocalShellTask/)

**教学格言**: *"慢操作丢后台, agent 继续想下一步"*

### 生产版 LocalShellTask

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

**生产版额外机制**:
1. **Stall Watchdog**: 检测命令是否在等待交互式输入
2. **磁盘输出**: 后台命令输出写入 `~/.claude/tasks/{taskId}/output`
3. **XML 通知**: `<task_notification>` 标签注入主对话

**核心文件**: `tasks/LocalShellTask/LocalShellTask.tsx`, `utils/messageQueueManager.ts`

---

## s09 -- Agent Teams (utils/teammateMailbox.ts)

**教学格言**: *"任务太大一个人干不完, 要能分给队友"*

### 生产版 (teammateMailbox.ts)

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

## s10 -- Team Protocols (SendMessageTool)

**教学格言**: *"队友之间要有统一的沟通规矩"*

### 生产版 StructuredMessage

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

## s11 -- Autonomous Agents (InProcessTeammateTask)

**教学格言**: *"队友自己看看板, 有活就认领"*

### 生产版 InProcessTeammateTask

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

## s12 -- Worktree Isolation (utils/worktree.ts)

**教学格言**: *"各干各的目录, 互不干扰"*

### 生产版 (utils/worktree.ts)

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

**关键差异**:

| 特性 | 教学版 | 生产版 |
|------|--------|--------|
| 自动清理 | 手动 | 无变更时自动删除 |
| 路径安全 | 无 | `validateWorktreeSlug()` 防路径穿越 |
| 设置继承 | 无 | 复制父级 `.claude/settings.json` |

**核心文件**: `utils/worktree.ts`, `tools/EnterWorktreeTool/`, `tools/AgentTool/AgentTool.tsx`

---

## 总结: 教学 → 生产的演进规律

| 维度 | 教学版 | 生产版 |
|------|--------|--------|
| 语言 | Python | TypeScript (Bun) |
| 响应模式 | 同步 | 流式 `AsyncGenerator` |
| 状态管理 | 局部变量 | `AppState` 全局响应式 |
| 工具接口 | `dict[name] = fn` | `class implements ToolDef` |
| 权限 | 简单黑名单 | `checkPermissions()` + 规则引擎 |
| UI | 终端 print | React + Ink 组件 |
| 错误恢复 | 无 | `max_output_tokens` 恢复循环 |
| 可观测性 | print | 分析事件 + 性能追踪 |

**核心洞见**: 循环本身 (`while true + stop_reason`) 在教学版和生产版完全一致。
生产版的所有复杂性都在 **harness 层** —— 工具、权限、压缩、团队协调、worktree 隔离。
这正是 learn-claude-code 的核心论点: **模型是 agent, 代码是 harness。**

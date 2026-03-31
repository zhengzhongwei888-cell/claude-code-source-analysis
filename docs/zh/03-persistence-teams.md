# 持久化、后台任务、团队协作、Worktree 隔离：源码深度拆解

> 对应 Claude Code 源码:
> - `Task.ts`, `tasks/`, `utils/task/`
> - `tasks/LocalShellTask/`, `tasks/LocalAgentTask/`
> - `utils/teammateMailbox.ts`, `tools/SendMessageTool/`
> - `tools/SendMessageTool/SendMessageTool.ts`, `coordinator/`
> - `tasks/InProcessTeammateTask/`, `utils/swarm/`
> - `utils/worktree.ts`, `tools/EnterWorktreeTool/`

---

## 任务系统 -- 两套并行框架

### 生产版任务架构

Claude Code 有两套并行的任务系统，职责不同:

**系统 1: TodoWrite/TaskCreate (agent 内部任务)**
```typescript
// AppState.todos -- 内存中的任务列表
// 通过 TodoWriteTool / TaskCreateTool 管理
// 作用: agent 追踪自己的工作步骤
```

**系统 2: Task 框架 (运行时任务)**
```typescript
// Task.ts -- 运行时任务接口
interface Task {
  name: string
  type: string   // 'shell' | 'agent' | 'in_process_teammate' | 'remote_agent'
  kill(taskId, setAppState): Promise<void>
}

// 任务状态 (AppState.tasks)
type TaskStateBase = {
  id: string
  status: 'running' | 'completed' | 'failed' | 'stopped'
  startTime: number
  description?: string
}
```

### 依赖图 (TaskCreate/TaskUpdate)

```typescript
// 创建时指定依赖:
TaskCreate({ subject: "Run tests", blockedBy: ["task-1", "task-2"] })

// 状态流转:
// pending -> in_progress -> completed
//         -> deleted
```

---

## 后台任务 (LocalShellTask)

### 进程管理与通知机制

后台任务将命令输出写入磁盘，完成后通过 XML 通知注入主对话:

```typescript
// LocalShellTask.tsx (简化)

// 1. 启动后台进程
export function createLocalShellTask(command, description, agentId) {
  const taskId = generateTaskId()
  const outputPath = getTaskOutputPath(taskId)
  // 输出写入磁盘: ~/.claude/tasks/{taskId}/output

  const proc = spawn(command, {
    stdout: createWriteStream(outputPath),
    stderr: createWriteStream(outputPath),
  })

  // 2. Stall Watchdog -- 检测交互式提示符
  startStallWatchdog(taskId, description, ...)
  // 如果 45 秒无输出 + 末行像提示符 → 发送通知

  // 3. 完成时注入通知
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

### Stall Watchdog -- 交互式输入检测

```typescript
// LocalShellTask.tsx:32
// 检测命令是否卡在等待用户输入
const PROMPT_PATTERNS = [
  /\(y\/n\)/i,           // (Y/n), (y/N)
  /\[y\/n\]/i,           // [Y/n], [y/N]
  /\(yes\/no\)/i,
  /\b(?:Do you|Would you|Shall I)\b.*\? *$/i,
  /Press (any key|Enter)/i,
  /Continue\?/i,
]

function startStallWatchdog(taskId, description) {
  const timer = setInterval(() => {
    // 检查输出文件大小是否停止增长 (45秒阈值)
    // 如果停止增长 + 末行匹配提示符模式 → 发送通知
    if (stalled && looksLikePrompt(tail)) {
      enqueuePendingNotification(`command appears to be waiting for interactive input`)
    }
  }, 5_000)
}
```

### 通知注入机制

```typescript
// utils/messageQueueManager.ts
// 通知队列: 后台任务完成后写入
// query.ts: 每轮循环开始前检查队列

// 通知格式 (XML):
<task_notification>
  <task_id>abc-123</task_id>
  <status>completed</status>
  <output_file>/path/to/output</output_file>
  <summary>Command completed successfully</summary>
</task_notification>
```

**核心文件**: `tasks/LocalShellTask/LocalShellTask.tsx`, `utils/messageQueueManager.ts`

---

## Agent 团队 -- 邮箱协议

### teammateMailbox.ts 实现

团队成员之间通过基于文件系统的邮箱通信，使用文件锁防止并发写入冲突:

```typescript
// utils/teammateMailbox.ts

// 邮箱路径: ~/.claude/teams/{team}/inboxes/{agent}.json
// 使用 .json (数组格式)

export type TeammateMessage = {
  from: string
  text: string
  timestamp: string
  read: boolean
  color?: string    // 发送方颜色 (UI 中区分不同 agent)
  summary?: string  // 5-10 词预览 (UI 中显示)
}

// 写入邮箱 (带文件锁!)
export async function writeToMailbox(to, message, teamName) {
  const inboxPath = getInboxPath(to, teamName)

  // 文件锁: 防止多个 Claude 进程并发写入冲突
  await lockfile.lock(inboxPath, {
    retries: { retries: 10, minTimeout: 5, maxTimeout: 100 }
  })
  try {
    const existing = await readMessages(inboxPath)
    existing.push({ from: getAgentName(), text: message, ... })
    await writeFile(inboxPath, JSON.stringify(existing))
  } finally {
    await lockfile.unlock(inboxPath)
  }
}
```

### SendMessageTool -- 消息发送工具

```typescript
// tools/SendMessageTool/SendMessageTool.ts

// 发送目标:
// - 队友名: "worker-1"
// - 广播: "*"
// - 主 session: "lead"

// 发送方式 (三种):
// 1. 写入邮箱文件 (文件系统)
// 2. 注入到 InProcessTeammate 的 pendingUserMessages (内存)
// 3. 通过 ReplBridge 发送给远程 peer (网络)
```

**核心文件**: `utils/teammateMailbox.ts`, `tools/SendMessageTool/SendMessageTool.ts`

---

## 团队通信协议

### StructuredMessage 类型系统

团队成员之间的消息使用 Zod discriminated union 定义，确保类型安全:

```typescript
// SendMessageTool.ts:46
const StructuredMessage = z.discriminatedUnion('type', [
  // 关机协议
  z.object({
    type: z.literal('shutdown_request'),
    reason: z.string().optional(),
  }),
  z.object({
    type: z.literal('shutdown_response'),
    request_id: z.string(),
    approve: semanticBoolean(),  // 接受布尔值的多种表示: "yes"/"true"/true
    reason: z.string().optional(),
  }),
  // Plan 审批协议
  z.object({
    type: z.literal('plan_approval_response'),
    request_id: z.string(),
    approve: semanticBoolean(),
    feedback: z.string().optional(),
  }),
])
```

### 关机协议流程

```
Lead                          Teammate
 |                               |
 |-- SendMessage({               |
 |     type: "shutdown_request", |
 |     reason: "task done"       |
 |   }) -----------------------> |
 |                               | (teammate 决定是否接受)
 |                               | (可以拒绝: "I'm in the middle of X")
 |<-- SendMessage({              |
 |      type: "shutdown_response"|
 |      approve: true            |
 |    }) ------------------------|
 |                               | (teammate 完成当前工具调用后退出)
```

### Plan 审批协议 (plan mode)

```
Teammate (plan mode)          Lead
 |                               |
 | (teammate 生成计划)            |
 |-- SendMessage({               |
 |     type: "plan_approval_req" |
 |     plan: "1. Do X\n2. Do Y" |
 |   }) -----------------------> |
 |                               | (lead 审查计划)
 |<-- SendMessage({              |
 |      type: "plan_approval_res"|
 |      approve: true            |
 |      feedback: "..."          |
 |    }) ------------------------|
 |                               |
 | (teammate 开始执行计划)        |
```

**核心文件**: `tools/SendMessageTool/SendMessageTool.ts`, `coordinator/coordinatorMode.ts`

---

## 同进程自治 Agent

### InProcessTeammateTask 实现

`InProcessTeammateTask` 使用 `AsyncLocalStorage` 实现进程内隔离，无需启动新进程:

```typescript
// InProcessTeammateTask.tsx
export const InProcessTeammateTask: Task = {
  name: 'InProcessTeammateTask',
  type: 'in_process_teammate',
  async kill(taskId, setAppState) {
    killInProcessTeammate(taskId, setAppState)
  }
}

// 队友状态:
type InProcessTeammateTaskState = TaskStateBase & {
  status: 'running' | 'idle' | 'completed' | 'failed' | 'stopped'
  pendingUserMessages: string[]  // 待处理的消息队列
  messages: Message[]            // 对话历史 (用于 UI 展示)
  shutdownRequested: boolean     // 是否收到关机请求
}
```

### 消息注入机制

```typescript
// InProcessTeammateTask.tsx:68
// 向队友注入消息 (无论空闲还是运行中)
export function injectUserMessageToTeammate(taskId, message, setAppState) {
  updateTaskState<InProcessTeammateTaskState>(taskId, setAppState, task => {
    if (isTerminalTaskStatus(task.status)) return task  // 已终止则忽略

    return {
      ...task,
      pendingUserMessages: [...task.pendingUserMessages, message],
      messages: appendCappedMessage(task.messages, createUserMessage(message))
    }
  })
}
```

### 自治任务认领 (utils/swarm/)

```typescript
// utils/swarm/ 目录包含:
// - spawnInProcess.ts: 在同进程启动队友
// - backends/: 不同执行后端 (本地/iTerm2/远程)
// - constants.ts: TEAM_LEAD_NAME 等常量

// 队友自治认领的实现:
// 1. 队友 agent 有 TaskList + TaskGet + TaskUpdate 工具
// 2. 空闲时主动调用 TaskList 查看 pending 任务
// 3. 调用 TaskUpdate(status: "in_progress") 认领任务
// 4. 执行任务, 完成后 TaskUpdate(status: "completed")
// 5. 回到步骤 2
```

**核心文件**: `tasks/InProcessTeammateTask/InProcessTeammateTask.tsx`, `utils/swarm/`

---

## Worktree 隔离

### 创建与清理

```typescript
// utils/worktree.ts

// 路径: .claude/worktrees/{slug}
// 分支: claude-worktree-{slug}

export async function createAgentWorktree(slug: string) {
  // 1. 安全验证 (防路径穿越!)
  validateWorktreeSlug(slug)
  // - 最长 64 字符
  // - 每段只允许 [a-zA-Z0-9._-]
  // - 禁止 "." 和 ".." 段

  // 2. 创建 git worktree
  const worktreePath = join(getCwd(), '.claude', 'worktrees', slug)
  const branchName = `claude-worktree-${slug}`
  await execFileNoThrow('git', ['worktree', 'add', worktreePath, '-b', branchName])

  // 3. 复制 .claude/settings.json (继承父级设置)
  await copyFile(
    join(getCwd(), '.claude', 'settings.json'),
    join(worktreePath, '.claude', 'settings.json')
  )

  return { path: worktreePath, branch: branchName }
}

// 清理: 无变更则自动删除
export async function removeAgentWorktree(path, branch) {
  const hasChanges = await hasWorktreeChanges(path, branch)
  if (!hasChanges) {
    await execFileNoThrow('git', ['worktree', 'remove', '--force', path])
    await execFileNoThrow('git', ['branch', '-d', branch])
  }
  // 有变更则保留 (返回 path 和 branch 给用户)
}
```

### AgentTool 中的 worktree 集成

```typescript
// AgentTool.tsx (简化)
if (input.isolation === 'worktree') {
  const slug = input.name ?? generateSlug()

  // 1. 创建 worktree
  const { path, branch } = await createAgentWorktree(slug)

  // 2. 在 worktree 中运行子 agent
  yield* runWithCwdOverride(path, () =>
    runAgent({
      ...params,
      cwd: path,  // 子 agent 的工作目录 = worktree 路径
    })
  )

  // 3. 完成后清理
  const { hasChanges } = await removeAgentWorktree(path, branch)

  // 4. 如果有变更, 在 tool_result 中报告
  if (hasChanges) {
    return { path, branch, message: "Worktree has changes, kept for review" }
  }
}
```

### EnterWorktreeTool -- 交互式 worktree

```typescript
// tools/EnterWorktreeTool/ -- 用户手动进入 worktree
// tools/ExitWorktreeTool/  -- 用户手动退出 worktree

// 与 AgentTool isolation 的区别:
// - AgentTool isolation: 子 agent 自动创建/销毁
// - EnterWorktreeTool: 用户手动控制, 会话级别的隔离
```

**核心文件**: `utils/worktree.ts`, `tools/EnterWorktreeTool/`, `tools/AgentTool/AgentTool.tsx`

---

## 这一层的整体设计逻辑

```
Task System     → 记住目标，追踪执行状态
Background      → 不阻塞主循环，并发执行耗时操作
Agent Teams     → 水平扩展，委托给多个并行 agent
Team Protocols  → 规范 agent 间协调行为
Autonomous      → 去中心化自主认领，无需手动分配任务
Worktree        → 隔离执行，避免多 agent 文件冲突
```

**架构演进路径**:
```
单个 agent, 单个对话
  ↓ 持久化目标
  ↓ 并发执行
  ↓ 多个 agent
  ↓ 协调协议
  ↓ 自治组织
  ↓ 隔离执行
最终: 自治的多 agent 团队, 并行处理复杂任务
```

生产版相对于最小实现的核心额外工程: 文件锁（防并发冲突）、路径验证（防安全漏洞）、Stall Watchdog（防交互式阻塞）、Verification Nudge（防遗漏验证）。这些都是 harness 健壮性的体现，不改变 agent 循环本身的逻辑。

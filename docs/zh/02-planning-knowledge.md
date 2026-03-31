# 规划、子 Agent、Skill、上下文压缩：源码深度拆解

> 对应 Claude Code 源码:
> - `tools/TodoWriteTool/`
> - `tools/AgentTool/`, `tools/AgentTool/runAgent.ts`
> - `tools/SkillTool/`, `commands.ts`
> - `services/compact/`

---

## TodoWrite -- 任务规划机制

### TodoWriteTool.ts 核心实现

`TodoWriteTool` 将任务列表写入全局 `AppState`，并通过 `agentId` 实现多 agent 隔离:

```typescript
// TodoWriteTool.ts:65
async call({ todos }, context) {
  const todoKey = context.agentId ?? getSessionId()
  // agentId 隔离: 每个子 agent 有独立 todo 列表

  const oldTodos = appState.todos[todoKey] ?? []
  const allDone = todos.every(_ => _.status === 'completed')
  const newTodos = allDone ? [] : todos  // 全完成则清空列表

  // 写入全局 AppState (React 响应式, UI 实时更新)
  context.setAppState(prev => ({
    ...prev,
    todos: { ...prev.todos, [todoKey]: newTodos },
  }))

  return { data: { oldTodos, newTodos, verificationNudgeNeeded } }
}
```

### Verification Nudge 机制

当 agent 完成了足够多的任务但未设置验证步骤时，系统自动在 `tool_result` 中追加提醒:

```typescript
// TodoWriteTool.ts:76
// 触发条件:
// 1. VERIFICATION_AGENT feature flag 开启
// 2. 是主 agent (非子 agent)
// 3. 完成了 3+ 个任务
// 4. 没有包含 "verif" 的任务 (没有验证步骤)
if (feature('VERIFICATION_AGENT') && !context.agentId && allDone && todos.length >= 3
    && !todos.some(t => /verif/i.test(t.content))) {
  verificationNudgeNeeded = true
  // 在 tool_result 中追加提醒:
  // "spawn the verification agent (subagent_type="verification")
  //  You cannot self-assign PARTIAL by listing caveats"
}
```

### TodoV2: TaskCreate/TaskUpdate

生产版还有更新的任务系统 (`isTodoV2Enabled()` 控制):

```
TodoWrite (v1)      TaskCreate/TaskUpdate (v2)
===============     ==========================
单工具写入列表      独立的 Create/Update/Get/List
无依赖关系          blockedBy/blocks 依赖图
无持久化            (内存状态)
```

**核心文件**: `tools/TodoWriteTool/TodoWriteTool.ts`

---

## 子 Agent 派生

### runAgent 的执行链

子 agent 使用全新的空 messages 列表，与父 agent 的对话历史完全隔离:

```
AgentTool.call()
  └── runAgent()          ← tools/AgentTool/runAgent.ts
       ├── createSubagentContext()   ← 创建隔离上下文
       ├── messages = []             ← 全新消息列表
       └── query(params)             ← 调用相同的主循环
```

### createSubagentContext -- 隔离的关键

```typescript
// utils/forkedAgent.ts (简化)
export function createSubagentContext(params): ToolUseContext {
  return {
    agentId: createAgentId(),          // 唯一 ID
    cwd: params.cwd ?? getCwd(),       // 工作目录 (可覆盖)
    tools: assembleToolPool(params),   // 重新组装工具集
    fileStateCache: cloneFileStateCache(parent.fileStateCache),  // 独立文件缓存
    // ... 其他隔离字段
  }
}
```

### AgentTool 完整输入 schema

```typescript
// AgentTool.tsx:82
{
  description: string,          // 3-5 词描述 (显示在 UI)
  prompt: string,               // 给子 agent 的任务
  subagent_type?: string,       // 专用 agent 类型
  model?: 'sonnet'|'opus'|'haiku',  // 模型覆盖
  run_in_background?: boolean,  // 后台执行
  isolation?: 'worktree',       // worktree 隔离
  name?: string,                // 命名 agent (可 SendMessage)
  team_name?: string,           // 团队名
  mode?: PermissionMode,        // 权限模式
  cwd?: string,                 // 工作目录覆盖
}
```

### 内置专用 Agent 类型

```typescript
// 部分内置 agent 类型:
'general-purpose'  // 通用 agent
'Plan'             // 规划 agent (EnterPlanMode)
'Explore'          // 探索 agent (只读工具)
'verification'     // 验证 agent (Verification Nudge 触发)
```

**核心文件**: `tools/AgentTool/AgentTool.tsx`, `tools/AgentTool/runAgent.ts`

---

## Skill Loading -- 按需知识加载

### SkillTool 的执行方式

Skill 在 Claude Code 中以**子 agent** 方式执行，skill 文件内容直接成为子 agent 的 system prompt。这与"通过 tool_result 注入内容"有本质区别：skill 获得了完全隔离的上下文。

```typescript
// SkillTool.ts (简化)
async call({ skill, args }, context) {
  // 1. 找到 skill 文件 (本地 + MCP + 内置)
  const command = findCommand(skill, getAllCommands(context))

  // 2. 解析 frontmatter
  const { content, model, description } = parseFrontmatter(command.content)

  // 3. 以子 agent 运行 skill
  // skill 内容 → 子 agent 的 system prompt
  yield* runAgent({
    systemPrompt: content,
    messages: [createUserMessage(args)],
    model: resolveSkillModelOverride(model),
    ...
  })
}
```

### Skill 文件格式

```markdown
---
description: 一句话描述 (用于 tool search / 触发判断)
model: sonnet       (可选, 覆盖默认模型)
allowed-tools: Bash, Read  (可选, 限制工具集)
---

# Skill 标题

具体的指令、工作流、领域知识...

用 $ARGUMENTS 引用调用时传入的参数。
```

### Skill 发现路径

```
优先级 (高 → 低):
1. 项目级: .claude/commands/*.md
2. 用户级: ~/.claude/commands/*.md
3. MCP 服务器提供的 prompts
4. 内置 skill (打包在 Claude Code 中)
```

### Skill 与直接注入的区别

| 特性 | 直接注入 tool_result | Skill (子 agent) |
|------|---------------------|-----------------|
| 注入方式 | 内容插入当前对话 | 子 agent system prompt |
| 执行 | 同一 agent 继续 | 独立子 agent |
| 上下文 | 共享 | 隔离 (干净 messages[]) |
| 发现 | 手动路径 | 多路径自动发现 |

**核心文件**: `tools/SkillTool/SkillTool.ts`, `commands.ts`

---

## 上下文压缩 (Context Compact)

### 压缩架构

```
services/compact/
├── autoCompact.ts      ← 触发逻辑 (token 阈值检测)
├── compact.ts          ← 核心压缩 (forked agent 生成摘要)
├── microCompact.ts     ← 微压缩 (只压缩工具输出)
├── reactiveCompact.ts  ← 响应式压缩 (prompt_too_long 触发)
└── sessionMemoryCompact.ts ← 会话记忆压缩
```

### 触发机制 (autoCompact.ts)

```typescript
// autoCompact.ts:33
export function getEffectiveContextWindowSize(model: string): number {
  // 上下文窗口 - 为压缩摘要保留的 token
  // p99.99 的压缩摘要是 17,387 token, 保留 20,000
  const reserved = Math.min(getMaxOutputTokensForModel(model), 20_000)
  return getContextWindowForModel(model) - reserved
}

// 可通过环境变量覆盖窗口大小:
// CLAUDE_CODE_AUTO_COMPACT_WINDOW=100000
```

### 压缩流程 (compact.ts)

```typescript
// compact.ts (简化)
export async function compactConversation(messages, params) {
  // 1. 分析上下文结构
  const analysis = analyzeContext(messages)
  // analysis 包含: 消息数量, token 分布, 工具调用模式

  // 2. 用 forked agent 生成摘要 (关键: 不污染主对话!)
  const summary = await runForkedAgent({
    prompt: buildCompactPrompt(analysis),
    messages: messagesToSummarize,
    // forked agent 有独立的 messages[], 摘要结果不会出现在主对话
  })

  // 3. 创建压缩边界标记 (SystemCompactBoundaryMessage)
  const boundary = createCompactBoundaryMessage(summary)

  // 4. 新的消息列表: [boundary, ...recentMessages]
  // boundary 包含完整的历史摘要
  // recentMessages 保留最近几轮 (保持连贯性)
  return buildPostCompactMessages(boundary, recentMessages)
}
```

### 压缩边界标记

```typescript
// types/message.ts
type SystemCompactBoundaryMessage = {
  type: 'system_compact_boundary'
  summary: string          // LLM 生成的历史摘要
  originalMessageCount: number
  compactedAt: number      // 时间戳
}
```

压缩前后的消息结构对比:
```
压缩前: [msg1, msg2, ..., msg100, msg101, msg102]
压缩后: [boundary(摘要), msg98, msg99, msg100, msg101, msg102]
                ↑ 包含 msg1-msg97 的摘要
```

### query.ts 中的触发点

```typescript
// query.ts (简化)
// 每轮循环结束后检查是否需要压缩:
const warningState = calculateTokenWarningState(messages, model)
if (warningState === 'compact_needed' && isAutoCompactEnabled()) {
  const compacted = await compactConversation(messages, params)
  state = { ...state, messages: compacted }
}
```

### 压缩策略对比

| 特性 | autoCompact | reactiveCompact | microCompact |
|------|-------------|-----------------|-------------|
| 触发时机 | token 阈值 | prompt_too_long 错误 | 工具输出过大 |
| 压缩范围 | 整个对话历史 | 整个对话历史 | 仅工具输出 |
| 使用 forked agent | 是 | 是 | 否 |

**核心文件**: `services/compact/autoCompact.ts`, `services/compact/compact.ts`

---

## 这一层的整体设计逻辑

这四个机制共同构成了 harness 的**认知层**:

```
TodoWrite    → agent 能追踪自己的工作状态 (计划)
Subagents   → agent 能将子任务委托给独立执行单元 (委托)
Skills      → agent 能按需加载专业指令和领域知识 (知识)
Compact     → agent 能在长任务中维持有效上下文 (记忆)
```

每个机制的共同模式: 在**不修改核心 agent loop** 的前提下，通过工具和 harness 扩展 agent 的能力边界。

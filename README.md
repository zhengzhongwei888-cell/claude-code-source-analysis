[中文](./README.md) | [English](./README-en.md)

# Claude Code 源码拆解

> **将 Claude Code 生产源码与 [learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) 教学课程一一对照，逐层拆解每个 harness 机制的真实实现。**

---

## 这是什么

[learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) 用 Python 从零实现了 Claude Code 的 12 个核心 harness 机制（s01-s12），是学习 agent harness 工程的最佳教材。

本项目做的事情是：**找到这 12 个机制在 Claude Code 真实 TypeScript 源码中的对应实现**，对比教学版和生产版的异同，帮你建立从"原理"到"工程"的完整认知。

```
learn-claude-code (教学)          本项目 (生产对照)
========================          ===================
s01: 30 行 Python agent loop  →   query.ts:241 queryLoop()
s02: dict dispatch map        →   tools.ts assembleToolPool()
s03: TodoManager class        →   tools/TodoWriteTool/TodoWriteTool.ts
s04: 新 messages[] 子 agent   →   tools/AgentTool/runAgent.ts
s05: tool_result 注入 skill   →   tools/SkillTool/SkillTool.ts
s06: 三层压缩策略              →   services/compact/
s07: tasks.json 持久化        →   Task.ts + AppState.tasks
s08: daemon thread + queue    →   tasks/LocalShellTask/
s09: JSONL 邮箱文件           →   utils/teammateMailbox.ts
s10: request-response FSM     →   tools/SendMessageTool/
s11: idle cycle + auto-claim  →   tasks/InProcessTeammateTask/
s12: git worktree 隔离        →   utils/worktree.ts
```

---

## 核心洞见

```
教学版 agent_loop() (30 行 Python)
  ≡
生产版 queryLoop() (TypeScript, 带流式/压缩/权限/UI)

核心模式完全相同:
  while(true) { 调用LLM → 执行工具 → 追加结果 → 检查stop_reason }

生产版的所有复杂性都在 harness 层，不在循环本身。
```

**这正是 learn-claude-code 的核心论点：模型是 agent，代码是 harness。**

---

## 文档目录

| 文件 | 内容 | 对应课程 |
|------|------|---------|
| [00-overview.md](./docs/zh/00-overview.md) | 12 课程全览对照表 | s01-s12 |
| [01-agent-loop-tools.md](./docs/zh/01-agent-loop-tools.md) | Agent Loop + Tool Dispatch 深度拆解 | s01, s02 |
| [02-planning-knowledge.md](./docs/zh/02-planning-knowledge.md) | TodoWrite + 子 Agent + Skill + 上下文压缩 | s03-s06 |
| [03-persistence-teams.md](./docs/zh/03-persistence-teams.md) | 任务系统 + 后台任务 + 团队协作 + Worktree | s07-s12 |
| [04-internals.md](./docs/zh/04-internals.md) | 状态管理、工具钩子、查询引擎、UI 组件 | 深度进阶 |

英文版: [docs/en/](./docs/en/)

---

## 阅读建议

**推荐顺序**:

1. 先跑 [learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) 的 Python 示例，理解每个课程的核心机制
2. 再读本项目对应文档，找到生产版实现，理解工程化扩展
3. 对比差异表，理解"为什么生产版要这样做"

**关键文件速查**:

```
query.ts                      ← s01/s02: agent 主循环 (queryLoop)
tools.ts                      ← s02: tool dispatch (assembleToolPool)
Tool.ts                       ← s02: Tool 接口定义
tools/TodoWriteTool/          ← s03: 计划机制
tools/AgentTool/runAgent.ts   ← s04: 子 agent 派生
tools/SkillTool/              ← s05: skill 按需加载
services/compact/             ← s06: 上下文压缩
Task.ts + tasks/              ← s07/s08: 任务系统
tasks/LocalShellTask/         ← s08: 后台 bash 任务
utils/teammateMailbox.ts      ← s09: 邮箱协议
tools/SendMessageTool/        ← s09/s10: 团队消息
tasks/InProcessTeammateTask/  ← s11: 同进程队友
utils/worktree.ts             ← s12: worktree 隔离
state/AppStateStore.ts        ← 全局状态定义
hooks/useCanUseTool.tsx       ← 权限钩子
```

---

## 教学 → 生产的演进规律

| 维度 | 教学版 | 生产版 |
|------|--------|--------|
| 语言 | Python | TypeScript (Bun) |
| 响应模式 | 同步 | 流式 `AsyncGenerator` |
| 状态管理 | 局部变量 | `AppState` 全局响应式 |
| 工具接口 | `dict[name] = fn` | `class implements ToolDef` |
| 权限 | 简单黑名单 | `checkPermissions()` + 规则引擎 |
| UI | 终端 print | React + Ink 组件 |
| 错误恢复 | 无 | `max_output_tokens` 恢复循环 |

---

## 相关项目

- **[learn-claude-code](https://github.com/shareAI-lab/learn-claude-code)** — 本项目的教学基础，12 个递进式 Python 实现
- **[Kode-cli](https://github.com/shareAI-lab/Kode-cli)** — 基于相同原理的开源 Coding Agent CLI

---

## License

MIT
# claude-code-source-analysis

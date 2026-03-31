[中文](./README.md) | [English](./README-en.md)

# Claude Code 源码拆解

> **逐层拆解 Claude Code 生产源码中每个 harness 机制的真实实现。**

---

## 这是什么

本项目对 Claude Code 的 TypeScript 源码进行系统性拆解，将 12 个核心 harness 机制（Agent Loop、Tool Dispatch、TodoWrite、Subagents、Skills、Context Compact、Task System、Background Tasks、Agent Teams、Team Protocols、Autonomous Agents、Worktree Isolation）一一找到对应的生产实现，分析其设计原理与工程细节。

```
机制                              Claude Code 生产实现
================================  ===========================
s01: Agent Loop                →  query.ts:241 queryLoop()
s02: Tool Dispatch             →  tools.ts assembleToolPool()
s03: TodoWrite                 →  tools/TodoWriteTool/TodoWriteTool.ts
s04: Subagents                 →  tools/AgentTool/runAgent.ts
s05: Skill Loading             →  tools/SkillTool/SkillTool.ts
s06: Context Compact           →  services/compact/
s07: Task System               →  Task.ts + AppState.tasks
s08: Background Tasks          →  tasks/LocalShellTask/
s09: Agent Teams               →  utils/teammateMailbox.ts
s10: Team Protocols            →  tools/SendMessageTool/
s11: Autonomous Agents         →  tasks/InProcessTeammateTask/
s12: Worktree Isolation        →  utils/worktree.ts
```

---

## 核心洞见

```
agent_loop() 核心模式 (30 行伪代码)
  ≡
生产版 queryLoop() (TypeScript, 带流式/压缩/权限/UI)

核心模式完全相同:
  while(true) { 调用LLM → 执行工具 → 追加结果 → 检查stop_reason }

生产版的所有复杂性都在 harness 层，不在循环本身。
```

**模型是 agent，代码是 harness。**

---

## 文档目录

| 文件 | 内容 | 对应机制 |
|------|------|---------|
| [00-overview.md](./docs/zh/00-overview.md) | 12 个机制全览对照表 | s01-s12 |
| [01-agent-loop-tools.md](./docs/zh/01-agent-loop-tools.md) | Agent Loop + Tool Dispatch 深度拆解 | s01, s02 |
| [02-planning-knowledge.md](./docs/zh/02-planning-knowledge.md) | TodoWrite + 子 Agent + Skill + 上下文压缩 | s03-s06 |
| [03-persistence-teams.md](./docs/zh/03-persistence-teams.md) | 任务系统 + 后台任务 + 团队协作 + Worktree | s07-s12 |
| [04-internals.md](./docs/zh/04-internals.md) | 状态管理、工具钩子、查询引擎、UI 组件 | 深度进阶 |

英文版: [docs/en/](./docs/en/)

---

## 关键文件速查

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

| 维度 | 最小实现 | 生产版 |
|------|--------|--------|
| 语言 | Python | TypeScript (Bun) |
| 响应模式 | 同步 | 流式 `AsyncGenerator` |
| 状态管理 | 局部变量 | `AppState` 全局响应式 |
| 工具接口 | `dict[name] = fn` | `class implements ToolDef` |
| 权限 | 简单黑名单 | `checkPermissions()` + 规则引擎 |
| UI | 终端 print | React + Ink 组件 |
| 错误恢复 | 无 | `max_output_tokens` 恢复循环 |

---

## License

MIT

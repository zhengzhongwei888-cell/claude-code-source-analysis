[中文](./README.md) | [English](./README-en.md)

# Claude Code Source Analysis

> **A systematic deep-dive into Claude Code's production TypeScript source, mapping each harness mechanism to its real implementation.**

---

## What This Is

This project dissects Claude Code's TypeScript source code, locating the production implementation of 12 core harness mechanisms — Agent Loop, Tool Dispatch, TodoWrite, Subagents, Skills, Context Compact, Task System, Background Tasks, Agent Teams, Team Protocols, Autonomous Agents, and Worktree Isolation — and analyzing the design principles and engineering details behind each.

```
Mechanism                         Claude Code production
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

## The Core Insight

```
Minimal agent_loop() pattern (30 lines of pseudocode)
  ≡
Production queryLoop() (TypeScript, with streaming/compaction/permissions/UI)

The core pattern is identical:
  while(true) { call LLM → execute tools → append results → check stop_reason }

All production complexity lives in the harness layer, not in the loop itself.
```

**The model is the agent. The code is the harness.**

---

## Documentation

| File | Content | Mechanisms |
|------|---------|-----------|
| [00-overview.md](./docs/en/00-overview.md) | Full s01-s12 side-by-side comparison | s01-s12 |
| [01-agent-loop-tools.md](./docs/en/01-agent-loop-tools.md) | Agent Loop + Tool Dispatch deep dive | s01, s02 |
| [02-planning-knowledge.md](./docs/en/02-planning-knowledge.md) | TodoWrite + Subagents + Skills + Context Compact | s03-s06 |
| [03-persistence-teams.md](./docs/en/03-persistence-teams.md) | Task System + Background Tasks + Teams + Worktree | s07-s12 |
| [04-internals.md](./docs/en/04-internals.md) | State management, tool hooks, query engine, UI | Advanced |

Chinese version: [docs/zh/](./docs/zh/)

---

## Key File Reference

```
query.ts                      ← s01/s02: main agent loop (queryLoop)
tools.ts                      ← s02: tool dispatch (assembleToolPool)
Tool.ts                       ← s02: Tool interface definition
tools/TodoWriteTool/          ← s03: planning mechanism
tools/AgentTool/runAgent.ts   ← s04: subagent spawning
tools/SkillTool/              ← s05: on-demand skill loading
services/compact/             ← s06: context compaction
Task.ts + tasks/              ← s07/s08: task system
tasks/LocalShellTask/         ← s08: background bash tasks
utils/teammateMailbox.ts      ← s09: mailbox protocol
tools/SendMessageTool/        ← s09/s10: team messaging
tasks/InProcessTeammateTask/  ← s11: in-process teammate
utils/worktree.ts             ← s12: worktree isolation
state/AppStateStore.ts        ← global state definition
hooks/useCanUseTool.tsx       ← permission hook
```

---

## Minimal → Production Evolution

| Dimension | Minimal | Production |
|-----------|---------|------------|
| Language | Python | TypeScript (Bun) |
| Response | Synchronous | Streaming `AsyncGenerator` |
| State | Local variables | `AppState` global reactive store |
| Tool interface | `dict[name] = fn` | `class implements ToolDef` |
| Permissions | Simple blocklist | `checkPermissions()` + rule engine |
| UI | Terminal print | React + Ink components |
| Error recovery | None | `max_output_tokens` recovery loop |

---

## License

MIT

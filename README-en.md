[中文](./README.md) | [English](./README-en.md)

# Claude Code Source Analysis

> **A line-by-line mapping of Claude Code's production TypeScript source to the [learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) teaching curriculum (s01-s12).**

---

## What This Is

[learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) implements Claude Code's 12 core harness mechanisms in Python from scratch (s01-s12) — the best way to understand agent harness engineering.

This project does one thing: **finds where each of those 12 mechanisms lives in Claude Code's real TypeScript source**, and compares the teaching version to the production version side by side.

```
learn-claude-code (teaching)          This project (production)
============================          =========================
s01: 30-line Python agent loop   →   query.ts:241 queryLoop()
s02: dict dispatch map           →   tools.ts assembleToolPool()
s03: TodoManager class           →   tools/TodoWriteTool/TodoWriteTool.ts
s04: fresh messages[] subagent   →   tools/AgentTool/runAgent.ts
s05: tool_result skill injection →   tools/SkillTool/SkillTool.ts
s06: 3-layer compact strategy    →   services/compact/
s07: tasks.json persistence      →   Task.ts + AppState.tasks
s08: daemon thread + queue       →   tasks/LocalShellTask/
s09: JSONL mailbox files         →   utils/teammateMailbox.ts
s10: request-response FSM        →   tools/SendMessageTool/
s11: idle cycle + auto-claim     →   tasks/InProcessTeammateTask/
s12: git worktree isolation      →   utils/worktree.ts
```

---

## The Core Insight

```
Teaching version agent_loop() (30 lines of Python)
  ≡
Production version queryLoop() (TypeScript, with streaming/compaction/permissions/UI)

The core pattern is identical:
  while(true) { call LLM → execute tools → append results → check stop_reason }

All production complexity lives in the harness layer, not in the loop itself.
```

**This is exactly learn-claude-code's central thesis: the model is the agent, the code is the harness.**

---

## Documentation

| File | Content | Sessions |
|------|---------|---------|
| [00-overview.md](./docs/en/00-overview.md) | Full s01-s12 side-by-side comparison | s01-s12 |
| [01-agent-loop-tools.md](./docs/en/01-agent-loop-tools.md) | Agent Loop + Tool Dispatch deep dive | s01, s02 |
| [02-planning-knowledge.md](./docs/en/02-planning-knowledge.md) | TodoWrite + Subagents + Skills + Context Compact | s03-s06 |
| [03-persistence-teams.md](./docs/en/03-persistence-teams.md) | Task System + Background Tasks + Teams + Worktree | s07-s12 |
| [04-internals.md](./docs/en/04-internals.md) | State management, tool hooks, query engine, UI | Advanced |

Chinese version: [docs/zh/](./docs/zh/)

---

## How to Read

**Recommended order**:

1. Run the Python examples in [learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) to understand each session's core mechanism
2. Read the corresponding doc here to find the production implementation and understand how it's engineered
3. Study the diff tables to understand *why* production is built this way

**Key file reference**:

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

## Teaching → Production Evolution

| Dimension | Teaching | Production |
|-----------|---------|------------|
| Language | Python | TypeScript (Bun) |
| Response | Synchronous | Streaming `AsyncGenerator` |
| State | Local variables | `AppState` global reactive store |
| Tool interface | `dict[name] = fn` | `class implements ToolDef` |
| Permissions | Simple blocklist | `checkPermissions()` + rule engine |
| UI | Terminal print | React + Ink components |
| Error recovery | None | `max_output_tokens` recovery loop |

---

## Related Projects

- **[learn-claude-code](https://github.com/shareAI-lab/learn-claude-code)** — The teaching foundation this project is based on
- **[Kode-cli](https://github.com/shareAI-lab/Kode-cli)** — Open-source Coding Agent CLI built on the same principles

---

## License

MIT

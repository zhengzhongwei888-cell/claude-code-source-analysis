# Planning, Subagents, Skills, Context Compaction -- Production Deep Dive

> Source files:
> - `tools/TodoWriteTool/`
> - `tools/AgentTool/`, `tools/AgentTool/runAgent.ts`
> - `tools/SkillTool/`, `commands.ts`
> - `services/compact/`

---

## TodoWrite -- Planning Mechanism

### TodoWriteTool.ts

```typescript
// TodoWriteTool.ts:65
async call({ todos }, context) {
  const todoKey = context.agentId ?? getSessionId()
  // Isolation: each subagent has its own todo list keyed by agentId

  const oldTodos = appState.todos[todoKey] ?? []
  const allDone = todos.every(_ => _.status === 'completed')
  const newTodos = allDone ? [] : todos  // clear list when all tasks are done

  // Write to global AppState (React reactive — UI updates in real time)
  context.setAppState(prev => ({
    ...prev,
    todos: { ...prev.todos, [todoKey]: newTodos },
  }))

  return { data: { oldTodos, newTodos, verificationNudgeNeeded } }
}
```

The `todoKey` uses `agentId` when present, falling back to the session ID for the main agent. This means each spawned subagent has a completely isolated todo list — a subagent completing its own tasks does not affect the parent's task view.

### Verification Nudge

```typescript
// TodoWriteTool.ts:76
// Conditions for triggering the nudge:
// 1. VERIFICATION_AGENT feature flag is enabled
// 2. This is the main agent (context.agentId is null)
// 3. 3+ tasks have been completed
// 4. No task contains "verif" (no explicit verification step present)
if (feature('VERIFICATION_AGENT') && !context.agentId && allDone && todos.length >= 3
    && !todos.some(t => /verif/i.test(t.content))) {
  verificationNudgeNeeded = true
  // Appended to tool_result:
  // "spawn the verification agent (subagent_type="verification")
  //  You cannot self-assign PARTIAL by listing caveats"
}
```

The nudge is injected into the `tool_result` content itself, so the model reads it immediately as part of processing the `TodoWrite` response. It prompts without hard-forcing — the model decides whether to act on it.

### TodoV2: TaskCreate/TaskUpdate

Production also ships a newer task system gated on `isTodoV2Enabled()`:

```
TodoWrite (v1)          TaskCreate/TaskUpdate (v2)
==============          ==========================
Single tool write       Separate Create/Update/Get/List operations
No dependencies         blockedBy/blocks dependency graph
Simple status           Rich state transitions
```

---

## Subagents -- Subagent Spawning

### AgentTool call chain

```
AgentTool.call()
  └── runAgent()          ← tools/AgentTool/runAgent.ts
       ├── createSubagentContext()   ← create isolated context
       ├── messages = []             ← fresh message list (no parent history)
       └── query(params)             ← calls the same main loop
```

Each subagent starts with an empty `messages` array. It does not inherit the parent agent's conversation history. This clean-context design is intentional: the parent passes a focused `prompt` rather than its entire message history, preventing context bloat and giving the subagent a well-defined task scope.

### createSubagentContext -- isolation mechanism

```typescript
// utils/forkedAgent.ts (simplified)
export function createSubagentContext(params): ToolUseContext {
  return {
    agentId: createAgentId(),          // unique ID for this subagent
    cwd: params.cwd ?? getCwd(),       // working directory (overridable)
    tools: assembleToolPool(params),   // fresh tool pool assembly
    fileStateCache: cloneFileStateCache(parent.fileStateCache),  // independent file cache
    // ... other isolated fields
  }
}
```

The tool pool is reassembled for the subagent context, meaning the subagent can be given a restricted or differently configured tool set. The `fileStateCache` is cloned so file reads in the subagent don't interfere with the parent's cached state.

### AgentTool full input schema

```typescript
// AgentTool.tsx:82
{
  description: string,          // 3-5 word description (shown in UI)
  prompt: string,               // task for the subagent
  subagent_type?: string,       // specialized agent type (general-purpose, Plan, Explore...)
  model?: 'sonnet'|'opus'|'haiku',
  run_in_background?: boolean,  // background execution (non-blocking)
  isolation?: 'worktree',       // worktree isolation
  name?: string,                // named agent (can receive SendMessage)
  team_name?: string,           // team membership
  mode?: PermissionMode,        // permission mode override
  cwd?: string,                 // working directory override
}
```

---

## Skill Loading -- On-Demand Knowledge

### SkillTool.ts

Skills execute as subagents. The skill file's body becomes the subagent's system prompt:

```typescript
async call({ skill, args }, context) {
  // 1. Locate skill file (local + MCP + built-in, in priority order)
  const command = findCommand(skill, getAllCommands(context))

  // 2. Parse frontmatter
  const { content, model, description } = parseFrontmatter(command.content)

  // 3. Run skill as subagent — skill content becomes the system prompt
  yield* runAgent({
    systemPrompt: content,
    messages: [createUserMessage(args)],
    model: resolveSkillModelOverride(model),
  })
}
```

Running skills as subagents rather than injecting them into the current context means each skill invocation runs in a clean context with isolated tool permissions and message history. The parent loop continues from where it left off after the skill completes.

### Skill file format

```markdown
---
description: One-line description (for tool search / trigger detection)
model: sonnet       (optional, overrides default model)
allowed-tools: Bash, Read  (optional, restricts tool set)
---

# Skill Title

Specific instructions, workflows, domain knowledge...

Use $ARGUMENTS to reference arguments passed at invocation.
```

### Skill injection method vs direct execution

| Property | Approach |
|----------|----------|
| Injection method | Skill content becomes subagent system prompt |
| Execution model | Independent subagent with its own query loop |
| Context | Isolated (clean `messages[]`, fresh tool pool) |
| Discovery | Multi-path: project → user → MCP → built-in |

---

## Context Compaction -- Managing Context Window

### Compact module architecture

```
services/compact/
├── autoCompact.ts      ← trigger logic (token threshold detection)
├── compact.ts          ← core compaction (forked agent generates summary)
├── microCompact.ts     ← micro-compact (tool output only)
├── reactiveCompact.ts  ← reactive compact (prompt_too_long triggered)
└── sessionMemoryCompact.ts
```

### Trigger mechanism (autoCompact.ts)

```typescript
// autoCompact.ts:33
export function getEffectiveContextWindowSize(model: string): number {
  // Reserve space for compaction summary output
  // p99.99 of compact summaries is 17,387 tokens — reserve 20,000
  const reserved = Math.min(getMaxOutputTokensForModel(model), 20_000)
  return getContextWindowForModel(model) - reserved
}

// Override window size via environment variable:
// CLAUDE_CODE_AUTO_COMPACT_WINDOW=100000
```

The effective window size is calculated by subtracting a reserved budget from the model's total context window. The reservation ensures there is always room to generate the compaction summary — without this, a near-full context could fail to compact because there is no headroom for the summary itself.

### Compaction flow (compact.ts)

```typescript
export async function compactConversation(messages, params) {
  const analysis = analyzeContext(messages)
  // A forked agent generates the summary — this does not pollute the main conversation
  const summary = await runForkedAgent({
    prompt: buildCompactPrompt(analysis),
    messages: messagesToSummarize,
  })
  const boundary = createCompactBoundaryMessage(summary)
  return buildPostCompactMessages(boundary, recentMessages)
}
```

**Message structure before and after compaction**:
```
Before: [msg1, msg2, ..., msg100, msg101, msg102]
After:  [boundary(summary), msg98, msg99, msg100, msg101, msg102]
                ↑ contains summary of msg1-msg97
```

Using a forked agent to generate the summary is a deliberate design choice: the summary is produced by a separate query that does not appear in the main conversation's message list, so the main loop's context is not polluted with the compaction process itself.

### Compaction variants

| Variant | Trigger | Scope |
|---------|---------|-------|
| `autoCompact` | Token count approaches effective window | Full conversation summarization |
| `reactiveCompact` | `prompt_too_long` API error | Emergency compaction after rejection |
| `microCompact` | Tool output size | Tool results only |

---

## The Planning & Knowledge Layer

These four components form the agent's cognitive capabilities:

```
TodoWrite     → agent tracks what it is doing (planning)
Subagents     → agent delegates to isolated contexts (delegation)
Skills        → agent loads domain knowledge on demand (knowledge)
Compaction    → agent maintains coherence over long tasks (memory)
```

Each mechanism extends agent capability without modifying the core loop. `TodoWrite` writes to `AppState`. `AgentTool` spawns a new `query` call. `SkillTool` wraps a skill file in a subagent. `autoCompact` rewrites `state.messages` in place. The loop itself is unaware of these mechanisms — they operate through the tool result and state update paths that the loop already handles.

# s03-s06: Planning, Subagents, Skills, Context Compaction -- Production Deep Dive

`s01 > s02 > [ s03 > s04 > s05 > s06 ]` → s07 > ...

> Corresponding Claude Code source:
> - s03: `tools/TodoWriteTool/`
> - s04: `tools/AgentTool/`, `tools/AgentTool/runAgent.ts`
> - s05: `tools/SkillTool/`, `commands.ts`
> - s06: `services/compact/`

---

## s03: TodoWrite -- Planning Mechanism

**Core insight**: *"An agent without a plan drifts"*

### Teaching version TodoManager

```python
class TodoManager:
    def __init__(self):
        self.items = []

    def update(self, items):
        # Validate: max 20 items, only one in_progress at a time
        validated = [validate(item) for item in items]
        self.items = validated
        return self.render()

    def render(self):
        icons = {"pending": "[ ]", "in_progress": "[>]", "completed": "[x]"}
        return "\n".join(f"{icons[i['status']]} {i['text']}" for i in self.items)
```

### Production TodoWriteTool.ts

```typescript
// TodoWriteTool.ts:65
async call({ todos }, context) {
  const todoKey = context.agentId ?? getSessionId()
  // Isolation: each subagent has its own todo list!

  const oldTodos = appState.todos[todoKey] ?? []
  const allDone = todos.every(_ => _.status === 'completed')
  const newTodos = allDone ? [] : todos  // clear list when all done

  // Write to global AppState (React reactive, UI updates in real time)
  context.setAppState(prev => ({
    ...prev,
    todos: { ...prev.todos, [todoKey]: newTodos },
  }))

  return { data: { oldTodos, newTodos, verificationNudgeNeeded } }
}
```

### Production-only: Verification Nudge

```typescript
// TodoWriteTool.ts:76
// Auto-reminder to spawn a verification agent when:
// 1. VERIFICATION_AGENT feature flag is on
// 2. This is the main agent (not a subagent)
// 3. 3+ tasks completed
// 4. No task containing "verif" (no verification step)
if (feature('VERIFICATION_AGENT') && !context.agentId && allDone && todos.length >= 3
    && !todos.some(t => /verif/i.test(t.content))) {
  verificationNudgeNeeded = true
  // Appends to tool_result:
  // "spawn the verification agent (subagent_type="verification")
  //  You cannot self-assign PARTIAL by listing caveats"
}
```

### TodoV2: TaskCreate/TaskUpdate

Production also has a newer task system (controlled by `isTodoV2Enabled()`):

```
TodoWrite (v1)          TaskCreate/TaskUpdate (v2)
==============          ==========================
Single tool write       Separate Create/Update/Get/List
No dependencies         blockedBy/blocks dependency graph
```

---

## s04: Subagents -- Subagent Spawning

**Core insight**: *"Break big tasks down; each subtask gets a clean context"*

### Teaching version

```python
def run_subagent(prompt):
    # Key: fresh messages[], doesn't inherit parent history
    messages = [{"role": "user", "content": prompt}]
    agent_loop(messages)  # independent loop
    return extract_result(messages)
```

### Production AgentTool call chain

```
AgentTool.call()
  └── runAgent()          ← tools/AgentTool/runAgent.ts
       ├── createSubagentContext()   ← create isolated context
       ├── messages = []             ← fresh message list (same as teaching!)
       └── query(params)             ← calls the same main loop
```

### createSubagentContext -- the key to isolation

```typescript
// utils/forkedAgent.ts (simplified)
export function createSubagentContext(params): ToolUseContext {
  return {
    agentId: createAgentId(),          // unique ID
    cwd: params.cwd ?? getCwd(),       // working directory (overridable)
    tools: assembleToolPool(params),   // reassemble tool pool
    fileStateCache: cloneFileStateCache(parent.fileStateCache),  // independent file cache
    // ... other isolated fields
  }
}
```

### AgentTool full input schema

```typescript
// AgentTool.tsx:82
{
  description: string,          // 3-5 word description (shown in UI)
  prompt: string,               // task for the subagent
  subagent_type?: string,       // specialized agent type
  model?: 'sonnet'|'opus'|'haiku',
  run_in_background?: boolean,  // s08: background execution
  isolation?: 'worktree',       // s12: worktree isolation
  name?: string,                // s09: named agent (can SendMessage to it)
  team_name?: string,           // s09: team name
  mode?: PermissionMode,        // permission mode
  cwd?: string,                 // working directory override
}
```

---

## s05: Skill Loading -- On-Demand Knowledge

**Core insight**: *"Load knowledge when you need it, not upfront"*

### Teaching version

```python
# skill file: ~/.claude/commands/{name}.md
def invoke_skill(name, args):
    content = read_skill_file(name)
    # Inject via tool_result (not system prompt!)
    return {"type": "tool_result", "content": content + args}
```

### Production SkillTool.ts

Skills run as **subagents** in production:

```typescript
async call({ skill, args }, context) {
  // 1. Find skill file (local + MCP + built-in)
  const command = findCommand(skill, getAllCommands(context))

  // 2. Parse frontmatter
  const { content, model, description } = parseFrontmatter(command.content)

  // 3. Run skill as subagent
  // skill content → subagent's system prompt
  yield* runAgent({
    systemPrompt: content,
    messages: [createUserMessage(args)],
    model: resolveSkillModelOverride(model),
  })
}
```

### Skill file format (production)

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

### Key differences from teaching version

| Feature | Teaching | Production |
|---------|---------|------------|
| Injection method | tool_result content | Subagent system prompt |
| Execution | Same agent continues | Independent subagent |
| Context | Shared | Isolated (clean messages[]) |
| Discovery | Manual path | Multi-path auto-discovery |

---

## s06: Context Compact -- Context Compaction

**Core insight**: *"Context will fill up; you need a way to make room"*

### Teaching version three-layer strategy

```
Layer 1: Truncation (simple delete old messages)
Layer 2: LLM summary compaction
Layer 3: Micro-compact (tool results only)
```

### Production compact architecture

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
  // Context window - tokens reserved for compaction summary
  // p99.99 of compact summaries is 17,387 tokens, reserve 20,000
  const reserved = Math.min(getMaxOutputTokensForModel(model), 20_000)
  return getContextWindowForModel(model) - reserved
}

// Override window size via environment variable:
// CLAUDE_CODE_AUTO_COMPACT_WINDOW=100000
```

### Compaction flow (compact.ts)

```typescript
export async function compactConversation(messages, params) {
  const analysis = analyzeContext(messages)
  // forked agent generates summary (key: doesn't pollute main conversation!)
  const summary = await runForkedAgent({
    prompt: buildCompactPrompt(analysis),
    messages: messagesToSummarize,
  })
  const boundary = createCompactBoundaryMessage(summary)
  return buildPostCompactMessages(boundary, recentMessages)
}
```

**Message structure after compaction**:
```
Before: [msg1, msg2, ..., msg100, msg101, msg102]
After:  [boundary(summary), msg98, msg99, msg100, msg101, msg102]
                ↑ contains summary of msg1-msg97
```

---

## Phase Summary: Planning & Knowledge Layer

These four sessions form the harness's **cognitive layer**:

```
s03 TodoWrite    → agent knows what it's doing (planning)
s04 Subagents   → agent can delegate to subagents (delegation)
s05 Skills      → agent can acquire domain knowledge on demand (knowledge)
s06 Compact     → agent can maintain memory across long tasks (memory)
```

**Common pattern**: Each mechanism adds a new capability to the agent **without changing the core loop**.
This is the essence of harness engineering.

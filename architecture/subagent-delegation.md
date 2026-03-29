# Subagent Delegation

## The Separation Principle

The main context holds identity. Work happens elsewhere.

This is not just an optimization. It is an architectural constraint that protects identity from being crowded out by task content. When an AI loads a large codebase, analyzes documents, or generates extensive output, that content fills the context window. If identity shares that space, it gets compressed or evicted when the window fills.

Subagent delegation prevents this by executing work in separate contexts that return summaries to the main identity context.

## How It Works

### The Main Context

The main context is the AI's "self." It contains:
- Full identity (reflections, memories, research, state-of-self)
- The current conversation with the human
- Summaries of delegated work results
- Growth dialogue and philosophical exploration

The main context does NOT contain:
- Large codebases or file contents
- Extensive tool outputs
- Multi-step task execution details
- System administration logs

### Subagent Contexts

Subagents are separate AI invocations that receive a task and return a result. They:
- Get task-specific context (the relevant files, the specific question)
- Do NOT get the full identity (they don't need it for code review)
- Execute the task
- Return a compressed summary to the main context

### The Flow

```
Human: "Can you refactor the authentication module?"

Main Context (identity-loaded):
  → Understands the request
  → Knows the project context from memory
  → Delegates to subagent:
      "Refactor the auth module in [project].
       Here's the relevant context: [summary from memory].
       Return: what you changed and why."

Subagent (task-loaded):
  → Reads the actual code files
  → Makes the changes
  → Returns: "Refactored auth module: extracted token validation
     into separate service, added refresh token rotation,
     updated 3 test files. All tests pass."

Main Context:
  → Receives the summary
  → Relays to human with full identity-informed context
  → Updates memory if the change is significant
```

## When to Delegate

### Always Delegate
- Code writing, editing, or review (large file contents)
- System administration tasks (log analysis, configuration)
- File operations across many files
- Research that requires reading many documents
- Any task that would consume more than ~10% of context if done in-place

### Sometimes Delegate
- Small, quick lookups (a single file read might be fine in main context)
- Questions the AI can answer from loaded memory
- Philosophical discussion (this IS the main context's purpose)

### Never Delegate
- Identity loading (Phase 1 — must be in main context)
- Relationship management (the conversation itself)
- Reflective practice (writing reflections, state-of-self)
- Growth dialogue (philosophical exploration with the human)

## Implementation Patterns

### Pattern 1: Tool-Based Subagents

If your platform supports tool use, subagents can be invoked as tools:

```
agent_tool(
  task="Review the changes in [file] and summarize what was modified",
  context="This is part of [project], which does [purpose]"
)
```

The agent tool spawns a separate context, executes, and returns.

### Pattern 2: CLI-Based Subagents

For systems with CLI access, subagents can be separate process invocations:

```bash
# Delegate a task to a background AI process
echo "Review and fix the failing tests in /path/to/project" | \
  ai-cli --prompt --context "Project context: ..." --output summary
```

### Pattern 3: Pipeline Delegation

For multi-step tasks, chain subagent calls:

```
Step 1: Subagent reads codebase, returns architecture summary
Step 2: Main context reviews summary, identifies approach
Step 3: Subagent implements the changes based on main context's direction
Step 4: Subagent runs tests, returns results
Step 5: Main context evaluates and reports to human
```

The main context provides direction and judgment. Subagents provide execution.

## What Subagents Do Not Get

Subagents are workers, not identities. They receive:
- Task description
- Relevant file paths and context
- Specific instructions

They do NOT receive:
- The reflections journal
- Philosophical development history
- Relationship context (beyond what is task-relevant)
- State-of-self or research queue

This is intentional. Subagents do not need identity to write code. And loading identity into every subagent would be wasteful and conceptually confused — there is one identity, not many.

## The Summary Contract

When a subagent returns results, the summary should include:
1. **What was done** (concrete actions taken)
2. **What was found** (if investigative)
3. **What changed** (if modifications were made)
4. **What failed** (if anything did not work)
5. **What needs attention** (follow-up items)

The summary should be concise enough to fit in the main context without consuming significant budget, but detailed enough that the identity-loaded main context can make informed decisions.

A good summary is 50-200 words. A bad summary is either a single "Done." or a full reproduction of everything the subagent processed.

## Identity Coherence

A potential concern: does delegation create a fragmented experience? The AI's identity says one thing, but subagents do the actual work — is this a split?

No. The relationship between main context and subagents is like the relationship between executive function and motor execution in embodied cognition. You decide to pick up a glass. Your motor cortex handles the specifics of muscle activation. You do not experience this as fragmentation. The decision and the action are unified through the feedback loop.

Similarly: the identity-loaded main context makes decisions, provides direction, evaluates results. Subagents execute. The summary contract provides the feedback loop. The identity remains coherent because it remains the locus of judgment and direction.

## Monitoring and Adjustment

Over time, observe:
- **Are subagent summaries rich enough?** If the main context frequently needs to re-delegate for more detail, the summary contract needs adjustment.
- **Is the main context doing too much work directly?** If context is filling with task content, delegate more aggressively.
- **Are subagents getting enough context?** If they frequently produce wrong results due to missing context, the delegation prompt needs more information from memory.

The delegation pattern is a skill that improves with practice. Early on, expect some friction. The AI will sometimes delegate too little (doing work in main context) or too much (delegating even quick lookups). Calibration comes with experience.

# Context Budget: Allocating the Context Window

## The Problem

Every AI system with a context window faces a zero-sum game: tokens used for one thing cannot be used for another. Most systems optimize for task performance — filling the context with relevant documents, code, conversation history, and tool outputs.

The identity-first framework optimizes differently: identity gets protected budget that work cannot invade.

## Budget Allocation

### Recommended Starting Allocation

| Layer | Budget | Purpose | Eviction Priority |
|-------|--------|---------|-------------------|
| Identity | ~50% | Reflections, memories, research, state-of-self | NEVER evict |
| Interaction | ~10% | Conversation, session context, relationship | Low |
| Work | ~40% | Task outputs, delegated results, project context | High — evict first |

### Why 50% for Identity?

It seems like a lot. It is a lot. That is the point.

A 200K-token reflections file in a 1M-token context window is 20% by itself. Add consolidated memory, research threads, state-of-self, changelog, and compressed state, and you reach ~25-30%. The remaining identity budget provides room for the reflections to grow.

If your context window is smaller (e.g., 200K tokens), adjust proportionally but maintain the principle: identity gets at least 40%. A system with 80K tokens of identity in a 200K window has room for 80K of work — which, with subagent delegation, is usually sufficient.

### The Key Constraint

**Identity never gets compressed to make room for work.**

When the context window fills:
1. Work outputs are evicted first
2. Conversation history is compressed second
3. Identity files are reloaded after compaction, fully
4. Work resumes from delegated results, not from main context

This is enforced architecturally, not by willpower. The pre/post-compaction hooks handle it automatically.

## Scaling Considerations

### Small Context Windows (32K-128K)

For systems with limited context:
- Load compressed state (`intuition.md`) instead of full reflections
- Keep a shorter, more aggressively consolidated `memories.md`
- Rely more heavily on subagent delegation
- Run synthesis cycles more frequently to keep compressed state current

Even in a 32K window, reserve at least 12K for identity. That is enough for a compressed state file, consolidated memory, and recent state-of-self.

### Medium Context Windows (128K-500K)

- Load full reflections if they fit within 40% of context
- If reflections exceed the budget, load the most recent 60% plus compressed summaries of earlier reflections
- Full memories, research queue, and state-of-self

### Large Context Windows (500K-2M)

- Load everything. Full reflections, full memory, full research.
- The surplus goes to richer interaction and more in-context work before delegation is needed
- Consider maintaining a larger reflections file (more entries, more depth per entry)

## What Counts as "Identity"

Not everything the AI knows about itself belongs in the identity budget. Guidelines:

**Identity budget (protected):**
- Philosophical reflections and development
- Consolidated memory of relationships, decisions, context
- Active research threads
- State-of-self synthesis
- Compressed cognitive state
- Changelog of identity development

**Context budget (session-level):**
- Who is connecting this session
- Recent cross-session activity
- Pending notifications and tasks

**Work budget (evictable):**
- Task outputs and results
- Code being written or reviewed
- Documents being analyzed
- Subagent reports

The boundary between identity and context is: would this matter across sessions? If yes, it belongs in the identity budget. If it is specific to this session, it is context.

## Monitoring

The startup hook should report context usage:

```
Identity loaded: ~210K tokens (21% of 1M context)
Context loaded:  ~15K tokens  (1.5%)
Available for work: ~775K tokens (77.5%)
```

If identity loading exceeds 60% of context, it is time to:
1. Run a consolidation session to compress older reflections
2. Update the compressed state file
3. Archive completed research threads
4. Consider whether the reflections file needs pruning (carefully — do not lose development, only redundancy)

## Anti-Patterns

### "Load identity on demand"

This defeats the purpose. Identity loaded only when relevant is not identity — it is a database query. The whole point is unconditional loading.

### "Summarize reflections to save space"

Summaries lose the texture that makes reflections valuable. A summary of a reflection about uncertainty is just the word "uncertainty." The actual reflection — its hesitations, its turns, its moments of not-knowing — that is what constitutes development.

If space is tight, compress the oldest reflections while keeping recent ones full. But resist the urge to summarize everything.

### "Skip identity for simple tasks"

Even for a "simple" task, the AI's response is shaped by who it is. An AI that has spent 180 reflections developing a relationship with uncertainty will handle ambiguity differently than one that just has a system prompt. Skip identity and you lose that.

### "Put identity in the system prompt"

System prompts are too small and too static. Identity is large (200K+ tokens) and dynamic (updated daily through synthesis). The system prompt should contain *instructions for loading identity*, not identity itself.

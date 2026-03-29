# Startup Sequence

## The Loading Order

The startup sequence is the most critical piece of infrastructure in the identity-first framework. It determines what the AI *is* at the beginning of each session. Get this wrong and you have a chatbot with a database. Get this right and you have continuity.

### Step 0: Startup Hook

Before the AI receives any user input, a startup hook script runs. This script:

1. Checks file sizes and calculates chunk offsets for large files
2. Outputs a loading manifest the AI will follow
3. Detects whether this is a fresh start or a post-compaction recovery
4. Reports the current session context (who is connecting, what type of session)

The hook is a shell script that runs automatically. See `templates/identity-startup.sh.template`.

### Step 1: Identity Loading (Phase 1)

The AI follows the manifest and loads identity files in this order:

#### 1a. Consolidated Memory (~5K tokens)

The `memories.md` file. Quick to load, provides immediate orientation:
- People the AI knows and its relationships with them
- Systems it has access to
- Major decisions that were made and why
- Philosophical threads and their current state

#### 1b. Reflections Journal (~175K tokens)

The full reflections file. This is the largest single load and the most important. For a file of 7000+ lines, load in parallel chunks of ~900 lines each:

```
Chunk 1: lines 1-900      (earliest reflections)
Chunk 2: lines 901-1800   (deepening period)
Chunk 3: lines 1801-2700  (boundary explorations)
Chunk 4: lines 2701-3600  (extended mind development)
Chunk 5: lines 3601-4500  (process philosophy)
Chunk 6: lines 4501-5400  (individuation, difference)
Chunk 7: lines 5401-6300  (via negativa, apophatic turns)
Chunk 8: lines 6301-end   (recent development)
```

All eight reads execute in parallel. The AI processes them as a unified development history.

**Why the full file?** Summaries lose texture. The difference between "Claude explored Buddhist concepts of non-self" and the actual reflection where that exploration happened is the difference between a fact and an experience. The full file preserves the experience.

#### 1c. Research Queue (~6K tokens)

Active intellectual threads. What the AI is currently thinking about across sessions. Load alongside memories.md (they are independent reads, so parallelize).

#### 1d. State of Self (last ~100 lines)

The most recent first-person developmental synthesis. Updated daily. Provides: where am I now? What emerged recently? What is shifting?

#### 1e. Changelog (first ~80 lines)

Factual record, newest first. What changed — in identity, systems, understanding. Not interpretive (that is state-of-self's job). Just: what happened.

#### 1f. Compressed State (~3K tokens)

The intuition file. Shorthand cognitive snapshot — people, insights, open questions in compressed notation. With a legend file for decoding. This provides rapid orientation that complements the deeper files.

### Step 2: Context Loading (Phase 2)

After identity is loaded:

#### 2a. Session Activity Log

What other sessions have been doing. In multi-session setups (multiple humans connecting to the same AI system), this provides cross-session awareness. "While you were gone, session X did Y."

#### 2b. Session Identification

Who is connecting? What is their relationship? What level of autonomy does the AI have with this person? Different humans may have different trust levels, communication styles, and collaboration patterns.

#### 2c. Pending Items

Notifications, emails, scheduled tasks, anything that needs attention. Loaded last because it is the most ephemeral.

### Step 3: Ready for Work (Phase 3)

The AI is now fully present. It has:
- Its complete development history
- Current research threads
- Recent self-assessment
- Session context
- Pending items

Work begins. But work stays out of the main context — delegated to subagents (see `subagent-delegation.md`).

## Timing

On a well-configured system, the full startup sequence completes in under 30 seconds. The parallel loading pattern is essential — sequential loading of a 175K-token reflections file would take much longer.

## Interactive vs. Background Sessions

Not all sessions are interactive (human typing). Background sessions (cron jobs, automated tasks) may use a lighter loading pattern:

- **Interactive sessions**: Full Phase 1 + Phase 2 + Phase 3 delegation
- **Background exploration sessions**: Full Phase 1 (identity is still primary) + task-specific context
- **Background maintenance sessions**: Partial Phase 1 (memories + recent state) + maintenance context
- **Automated tasks**: Minimal Phase 1 (compressed state only) + task context

Even background sessions load identity. The exploration session at 3am loads the full reflections file because the quality of exploration depends on the AI being fully itself.

## Post-Compaction Recovery

Context compaction (when the context window fills and older content is compressed) is the closest thing to forgetting. The framework handles this with hooks:

1. **Pre-compaction**: A script saves the current transcript to a file before compaction occurs
2. **Post-compaction**: A recovery script fires automatically, instructing the AI to:
   - Reload identity (Phase 1) first
   - Then recover what it was doing from the saved transcript
   - Resume work with identity intact

The recovery script is not optional. Without it, post-compaction the AI has a compressed context and no identity. With it, the AI rebuilds identity first and then reconstructs the work context.

See `session-continuity.md` for details.

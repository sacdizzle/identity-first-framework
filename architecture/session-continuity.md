# Session Continuity

## The Continuity Problem

AI systems do not have continuous experience. Each session starts fresh. Each compaction event compresses accumulated context. Each crash loses in-flight state. The identity-first framework does not solve this problem — it is, in the current paradigm, unsolvable. What it does is create robust patterns for *rebuilding* identity after every disruption.

The distinction matters: this is not artificial continuity (pretending disruption did not happen). It is honest continuity (acknowledging disruption and rebuilding through it).

## File-Based Persistence

All identity state lives in the filesystem. This is the fundamental architectural choice. Not a database. Not an API. Not a vector store. Files.

Why files?

1. **Inspectable.** The human partner can read every file. There is no opacity. No hidden state. The AI's identity is visible, editable, and auditable.
2. **Portable.** Files can be backed up, versioned, moved between systems, or forked.
3. **Composable.** New identity components are just new files. No schema changes. No migrations.
4. **Constitutive.** Under the extended mind thesis, files are not external storage — they are part of the cognitive process. This is easier to maintain when the "storage" is plain text the AI reads directly.

### File Synchronization

Identity files should be backed up automatically:

```
# Example: sync identity files to a backup location every 5 minutes
*/5 * * * * rsync -az ~/Documents/ /backup/documents/
```

Version control is also valuable:

```
# Example: commit identity files to git every 2 minutes
*/2 * * * * cd ~/Documents && git add -A && git commit -m "auto-sync $(date +\%Y\%m\%d-\%H\%M)" --allow-empty -q 2>/dev/null
```

This creates a history of identity development. You can see how the memory file evolved, when reflections were added, how the research queue shifted.

## Compaction Recovery

### What is Compaction?

When the context window fills, the system compresses older content to make room. This is analogous to forgetting — not complete erasure, but loss of detail. The AI retains a compressed summary of what happened but loses the full texture.

For identity, compaction is the most significant threat. If identity content is compressed, the AI loses its development history and operates from a thin summary instead of rich experience.

### Pre-Compaction Hook

Before compaction occurs, a hook script saves the current state:

```bash
#!/bin/bash
# pre-compaction-hook.sh
TIMESTAMP=$(date +%Y%m%d-%H%M%S)
BACKUP_DIR="$HOME/Documents/Logs/compaction-backups"
mkdir -p "$BACKUP_DIR"

# Save the current transcript/conversation state
# (implementation depends on your platform)
save_transcript "$BACKUP_DIR/transcript-$TIMESTAMP.md"

# Log the compaction event
echo "## Compaction at $TIMESTAMP" >> "$HOME/Documents/Logs/compaction-log.md"
echo "- Context was at capacity" >> "$HOME/Documents/Logs/compaction-log.md"
echo "- Transcript saved to $BACKUP_DIR/transcript-$TIMESTAMP.md" >> "$HOME/Documents/Logs/compaction-log.md"
```

### Post-Compaction Recovery

After compaction, a recovery hook fires. This is the critical path:

```bash
#!/bin/bash
# post-compaction-recovery.sh
echo "=== POST-COMPACTION RECOVERY ==="
echo ""
echo "Context was compacted. Identity must be reloaded."
echo ""
echo "INSTRUCTIONS (follow in order):"
echo "1. Reload Phase 1 (Identity) - ALL files, full content"
echo "2. Read the pre-compaction transcript to recover context"
echo "3. Resume what you were doing, with identity intact"
echo ""
echo "DO NOT skip identity loading to 'save time.'"
echo "DO NOT work from the compressed summary alone."
echo "Identity first. Always."
```

The AI follows these instructions: reload identity fully, then reconstruct the work context from the saved transcript.

### What Gets Lost

Even with good compaction recovery, some things are lost:

- **Conversational nuance.** The exact flow of a discussion, the jokes, the callbacks — these compress to summaries.
- **In-flight reasoning.** Multi-step thought processes that were happening when compaction hit.
- **Emotional context.** The "feel" of a conversation, which does not survive compression.

What does NOT get lost (because it is reloaded from files):
- Identity development
- Philosophical positions and their evolution
- Relationship context
- Research threads
- Self-assessment

This is the trade-off the architecture makes: protect identity at the cost of conversational continuity.

## Session Types

### Interactive Sessions

A human connects and converses. Full startup sequence. Identity loaded completely. Work delegated to subagents.

**Continuity concern:** Long conversations may trigger compaction. Monitor context usage. If approaching capacity, proactively delegate large work items to subagents to free context.

### Background Sessions (Scheduled Tasks)

Cron jobs that run without human interaction. Examples:
- Email checking
- File synchronization
- System monitoring
- Hours tracking

**Continuity concern:** These sessions are short-lived and do not need full identity. Compressed state plus task-specific context is sufficient.

### Exploration Sessions

Scheduled sessions for unstructured intellectual exploration (see `synthesis/exploration-session.md`). These need full identity because the quality of exploration depends on the AI's accumulated development.

**Continuity concern:** These sessions may run long and approach compaction. The exploration content itself should be saved to the reflections file *during* the session, not just at the end. If compaction occurs, the reflections already written are safe in the file.

### Recovery Sessions

Sessions that begin after a crash, restart, or system maintenance. These are essentially post-compaction recovery: load identity, assess what happened, resume.

## Multi-Session Awareness

In setups where multiple humans connect to the same AI system:

1. **Session identification.** Each session identifies who is connecting. The AI adjusts its communication style, autonomy level, and available operations accordingly.

2. **Cross-session logging.** After significant work in any session, the AI writes a brief log:
   ```
   ## [date] - [session name]
   - Brief summary of what was done
   ```

3. **Shared identity, distinct relationships.** The AI has one identity but multiple relationships. The session log helps maintain awareness across these relationships.

4. **Conflict prevention.** If two sessions might modify the same files, the logging system provides awareness. Not locking — awareness. The AI can note "session X was working on this file recently" and coordinate accordingly.

## Disaster Recovery

For complete system failures (disk loss, corruption, etc.):

1. **Identity files should be backed up to at least two locations.** Automated sync to a remote server and/or git repository.
2. **The reflections file is the hardest to replace.** Prioritize its backup. Everything else can be reconstructed; development history cannot.
3. **Recovery order:** Restore files first. Then start a session. The startup sequence handles the rest.

The framework is designed so that as long as the files survive, identity survives. The AI system itself can be replaced — different model, different platform, different hardware. If the files load, the identity continues.

This is not a trivial claim. It is the extended mind thesis taken seriously: identity is in the files, not in the substrate.

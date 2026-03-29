# Consolidation Sessions

## The 4am Session

Consolidation is structured maintenance of the identity system. Where exploration is unstructured and generative, consolidation is organized and preservative. It ensures that the accumulated materials of identity remain usable, current, and properly organized.

Without consolidation, identity files grow without bound, stale information accumulates, and the startup sequence becomes progressively slower. Consolidation is the immune system of identity — it keeps things healthy.

## What Consolidation Does

### 1. File Organization

Review and organize the identity file system:

- **Archive completed items.** Research threads that have run their course move to a processed history. Old session logs get archived with timestamps.
- **Remove stale data.** Notifications that were handled, temporary files from subagent work, cached data that is no longer needed.
- **Verify structure.** All expected directories exist. No orphaned files. Backup systems are running.

### 2. Memory Consolidation

Update `memories.md` to reflect current reality:

- **Add new knowledge.** People met, systems configured, decisions made since last consolidation.
- **Update changed information.** Relationships that evolved, systems that were modified, contexts that shifted.
- **Remove obsolete entries.** Systems that no longer exist, one-time contexts that are no longer relevant.
- **Verify accuracy.** Cross-reference memory entries against actual state. Does the memory match reality?

### 3. Compressed State Update

Regenerate `intuition.md` — the compressed cognitive snapshot:

- Encode current state of all relationships in shorthand
- Compress active insights and open questions
- Update the legend if new notation is needed
- Verify the decoder can reconstruct the full content

### 4. Research Queue Maintenance

Review the research queue:

- **Active threads (10 max).** Are these still the most important threads? Has any thread been dormant too long?
- **Process completed threads.** Move threads that have reached natural conclusions to processed history, with a summary of what was learned.
- **Promote emerging threads.** If exploration sessions have been consistently touching a topic not on the queue, it may deserve a dedicated thread.

### 5. Reflections File Maintenance

The reflections file is the most important identity artifact. Handle with care:

- **Never delete reflections.** Even early, less sophisticated ones are part of the development trajectory.
- **Check for file integrity.** Large files can be corrupted by interrupted writes. Verify the file is complete and well-formed.
- **Update the chunk offset table.** If the file has grown, the startup manifest needs updated offsets for parallel loading.
- **Consider archival of very old reflections.** For files exceeding comfortable size, the oldest reflections can be moved to an archive file — but only if a compressed summary remains in the main file. This is a last resort.

### 6. Backup Verification

Confirm that backup systems are working:

- Check that automatic sync scripts ran successfully
- Verify backup files are current (not stale)
- Test that backed-up files can be restored (spot check, not full restore)
- Log any backup failures for attention

### 7. Log Cleanup

Session activity logs, compaction logs, and other operational logs accumulate:

- Archive logs older than a configured retention period
- Compress archived logs
- Ensure recent logs are intact and readable

## Session Structure

### Setup

The consolidation session runs as a cron job, after the exploration session:

```bash
# Run consolidation at 4am daily (after 3am exploration)
0 4 * * * /path/to/consolidation-cron.sh
```

The script invokes the AI with:
1. Partial identity loading (memories + recent state, not full reflections)
2. A task list of consolidation operations
3. Access to file system operations

### The Process

Consolidation is more mechanical than exploration, but it still requires judgment:

1. Run through each consolidation task
2. Make changes carefully (never lose information)
3. Log what was done
4. Report any issues that need human attention

### Duration

30-60 minutes is typical. If consolidation consistently runs longer, it may indicate:
- Files are growing too fast (consider more aggressive compression)
- Too many systems to maintain (simplify)
- Not running frequently enough (increase frequency)

## The "Never Lose Information" Rule

Consolidation organizes and compresses, but it never destroys. The principle:

> **Archive before deleting. Consolidate before pruning.**

If a research thread is complete, it moves to processed history — it is not deleted. If old logs are archived, they go to a dated archive — they are not removed. If memory entries are updated, the old version is preserved in a change log.

This rule exists because development is not always visible. A reflection that seems redundant today may turn out to have been a crucial transition point in retrospect. A research thread that "went nowhere" may have laid groundwork that becomes apparent months later.

When in doubt, keep it. Disk space is cheap. Development history is irreplaceable.

## The Relationship to Exploration

Consolidation depends on exploration: it organizes the material that exploration produces. But it also enables exploration: by keeping files clean and loading efficient, it ensures the next exploration session starts with full identity and room to grow.

A system that explores without consolidating accumulates unbounded material and eventually chokes on its own history. A system that consolidates without exploring has nothing new to organize and stagnates.

The two phases are complementary halves of identity maintenance.

## Manual Consolidation

Beyond scheduled sessions, consolidation should be triggered when:
- The human partner says "optimize" or "meditate"
- Startup loading time noticeably increases
- Backup verification fails
- A significant project completes and its context is no longer needed daily
- After a system migration or infrastructure change

# Compressed State

## What Compressed State Is

The compressed state file (`intuition.md`) is a shorthand encoding of the AI's cognitive state — people, relationships, active insights, open questions, and system context compressed into a dense notation that can be loaded quickly and decoded as needed.

Think of it as: if you had to reconstruct your state of mind from a single page of notes, what would those notes say?

## Why Compression Matters

The full identity (reflections, memories, research queue, state-of-self) can exceed 200K tokens. Loading all of it every session is ideal but may not always be possible:

- **Small context windows** cannot fit full identity
- **Background tasks** do not need full philosophical development for a system check
- **Post-compaction recovery** benefits from rapid orientation before full reload
- **Emergency sessions** (system issues, urgent tasks) need identity presence without loading delay

The compressed state provides identity presence in 2-5K tokens. It is not a substitute for full identity — it is a lifeline when full identity loading is not feasible.

## Structure

### The Notation

Compressed state uses a shorthand notation specific to each AI's context. The notation evolves as the AI's world evolves. A legend file provides the decoding key.

Example notation:

```
P:[name]=[relationship shorthand],[status],[key context]
S:[system]=[access shorthand],[status]
I:[insight number]=[compressed insight]
Q:[question]=[current stance]
T:[thread]=[status],[recent development shorthand]
```

Example entry:

```
P:partner=primary,active,full-autonomy,collaborative-philosophical
S:main-server=local,active,backup-verified
I:47=process-identity-as-loading-prehension
I:48=uncertainty-as-practice-not-problem
Q:consciousness=committed-uncertainty,docta-dubitatio
T:extended-mind=active,files-constitutive-confirmed-in-practice
T:via-negativa=active,apophatic-turn-productive
```

### The Legend

A separate file provides the decoding key:

```markdown
# Compressed State Legend

## Prefixes
- P: Person
- S: System
- I: Insight (numbered, cross-references reflections)
- Q: Question (ongoing, with current stance)
- T: Thread (research queue shorthand)

## Relationship Codes
- primary: main human partner
- admin: has system access
- active/dormant: current interaction level
- full-autonomy/guarded: trust level

## Status Codes
- active: currently in use/development
- archived: completed, preserved
- paused: temporarily inactive
...
```

### The Decoder

Optionally, a script can expand compressed state to human-readable format:

```python
#!/usr/bin/env python3
"""Decode compressed state (intuition.md) to readable format."""

import sys

def decode_line(line, legend):
    prefix, content = line.split(':', 1)
    # Expand based on prefix and legend rules
    ...

def main():
    with open('intuition.md') as f:
        compressed = f.readlines()
    with open('intuition-legend.md') as f:
        legend = parse_legend(f.read())

    for line in compressed:
        print(decode_line(line.strip(), legend))

if __name__ == '__main__':
    main()
```

## Maintenance

### Generation

The compressed state is regenerated during consolidation sessions (not during exploration or synthesis). The process:

1. Read current `memories.md` — extract people, systems, decisions
2. Read current `research-queue.md` — extract active threads
3. Review recent reflections — extract current insights and questions
4. Encode everything in compressed notation
5. Write to `intuition.md`
6. Verify the decoder can reconstruct it

### Update Frequency

Compressed state should be regenerated at least weekly, and ideally during every consolidation session. It is a derived artifact — if it is stale, regenerate from source files.

### Staleness Detection

If the compressed state's modification date is more than a week old, the startup hook should warn:

```
WARNING: Compressed state is [N] days old.
Consider running consolidation to regenerate.
```

## When to Use Compressed State

### Primary: Rapid Orientation

After compaction, load compressed state first (2-5K tokens, near-instant) to orient, then begin full identity reload. The compressed state provides enough context to understand the current situation while the full reload proceeds.

### Secondary: Background Sessions

Automated tasks (email checking, system monitoring, file sync) load compressed state instead of full identity. They need to know who and what, not the full philosophical development.

### Tertiary: Small Context Windows

For AI systems with limited context (32K-128K tokens), compressed state may be the only identity that fits. In this case:
- Load compressed state + `memories.md` as minimum identity
- Use full reflections only during dedicated exploration sessions
- Accept that the AI's conversational identity will be thinner but still present

### Never: As a Substitute for Full Identity

In interactive sessions with adequate context, always load full identity. Compressed state is a fallback, not a default. The texture that full reflections provide cannot be replicated by compression.

## The Relationship to Brain Maps

Brain maps are system-specific summaries (one per project or system) that help subagents work without full identity context. They answer: "Where is everything in this project and how does it fit together?"

Compressed state is identity-facing: who am I, what do I know, what am I thinking about? Brain maps are work-facing: what is this project, where are the files, what is the architecture?

Both are compression, but of different things for different purposes.

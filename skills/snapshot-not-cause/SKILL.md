---
name: snapshot-not-cause
description: "Use when a current snapshot is being used to explain history or causality. Compare logs, version-control history and time-aligned evidence before attributing cause; state what the snapshot proves, what it cannot prove, and the next temporal observation needed."
metadata:
  tags: "verification, epistemic, audit, git-history, false-negative"
---

# Snapshot is not cause: check the history, not just the snapshot

When you conclude "never broken" or "always worked" by reading the current state of a system, you fall into the snapshot-is-not-cause trap. The system may have been broken and then repaired between the audit and your reading.

## When to apply

Before any statement of the form:
- "This file was never missing"
- "This script was never called bare"
- "This system was never broken"
- "This config never drifted"

The trap: reading a file that exists today and concluding it was never absent, when an intermediate commit added it.

## The rule

Before saying "never broken", check the change history of the thing (`git log -p <file>` for a versioned file). A present state does not tell its own story.

## Method

### 1. Read and date the present state
Check that the file exists, the service runs, the config is correct.

### 2. Check the history
`git log -p <file>` to see past changes; `git show <commit>` to inspect a specific one.

### 3. Compare time-aligned evidence
- Two different states prove a transition only if each snapshot is reliable and dated. They do not, on their own, prove its cause.
- Two identical states only prove that the same state was observed at those two instants. An intermediate failure remains possible.
- "Never broken" requires exhaustive or continuous historical coverage: complete logs, a sufficient commit history, or monitoring without gaps. Otherwise write "no break found in the evidence consulted".

History reduces uncertainty; it does not turn two snapshots into universal proof. Also look beyond git: uncommitted diffs, logs and runtime state are part of the history.

## Example

An audit checks three claims about a system:
1. A nightly job reads a path that does not exist, so it silently falls back.
2. A script is invoked without its required flag, so it is a no-op that logs success anyway.
3. A TSV file has misaligned columns.

The auditor reads the present state, finds that the files exist and work, and concludes "never broken". The history shows two later commits that fixed the path, the invocation and the column alignment. All three claims were true at audit time and had been repaired before the reading. The correct verdict was "broken then, repaired since", not "never broken".

## Lesson

Comparing the dated audit-time state with the current state establishes a transition. It does not validate the whole audit and does not prove a repair. "Repaired" requires a test of the original defect, then an observation that the fix persists.

## Checklist

- [ ] I read and dated the present state
- [ ] I consulted the relevant historical sources and noted their coverage gaps
- [ ] I distinguish observed transition, inferred cause, and "no break found"
- [ ] I only say "never" when historical coverage is exhaustive

## See also

- `verify-before-conclude`: verify before concluding anything about system state.

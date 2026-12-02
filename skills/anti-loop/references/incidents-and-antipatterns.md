# Loop anti-patterns

Consult when a symptom needs to be identified precisely. The main protocol stays in `SKILL.md`.

## Phantom verification

The same read, listing or search re-run with no external change. The tool succeeding proves no progress. After a successful check, the next action must consume the result, produce something or conclude.

## Identical write

Use the writer's receipt: an internal write confirmed `verified: true` (as Hermes Agent's file tools report it) already proves the bytes on disk. Do not rewrite or re-read just to repeat that proof; pick a distinct oracle if the semantics still need checking. An external write, by contrast, requires reading back the exact target. See `verify-before-conclude` for the scope of each check.

## Identical or diverging search

- Same query, same result: consume the result or stop.
- Different queries, identical result: the campaign is not advancing.
- Different queries and results but no gap closed: research drift.

## No-op todo and memory updates

Update the todo list or memory only for a useful transition. A technical `changed` flag may reflect a timestamp or a rewording rather than a closed gap; it does not reset the business no-progress counter.

Calling the todo tool repeatedly with an identical list while "checking that the task is tagged" is a loop: the tool returns the same thing and nothing else happens. A todo list is a tracking tool, not an execution tool; when it returns the same state, stop and take a real action.

## Skill loading

Load a useful dependency, then apply it. Reload only if its content was really lost, or if a read-before-edit guard requires a fresh read; do not treat that exception as an invitation to restore every skill from old branches. A list of pruned skills does not mean every branch must resume.

## Tool rotation

The most dangerous symptom: `search_files -> terminal -> memory -> todo` with the same gap and the same prose. Each per-tool guard may only see a short sequence while the mission as a whole loops. Count no-progress at the level of the outcome, regardless of the shape of the call and of a merely announced mutation.

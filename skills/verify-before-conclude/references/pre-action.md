# Pre-action verification: act on what is verified, not assumed

How to avoid patching nothing, editing without a backup, and stepping on someone else's territory.

## When to apply

Before any action that modifies a file, script, config or service, not only irreversible ones. Verification is the guardrail, not the exception.

## The three checks, in order

### 1. Verified target

Before proposing or applying a fix, grep the file to confirm it really contains what you cite.

- `grep -n "keyword" file` confirms the line exists.
- `grep -n "what you will change" file` confirms it is the right file.
- `grep -n "what you will NOT change" file` confirms it is not a look-alike.

Classic trap: diagnosing the root cause correctly but proposing a fix in a file that does not read that cause. The diagnosis is true; the fix sits in a phantom file.

Rule: if you cannot show the exact line in the target file, you have not verified.

### 2. Backup before editing

Before editing a script or config file, copy it.

```bash
cp /path/to/file /path/to/file.bak-pre-<description>-<date>
```

- "A backup happened to exist" is luck, not a strategy.
- Make the backup before the patch, not after.
- A clean version-controlled file already has a rollback; add a separate backup only when the file is unversioned or restoring would be costly.

### 3. Territory

Your own files you can edit freely. Shared files: tell the owner first.

- Your own area (your workspace, notes, personal configs): act freely.
- Someone else's area (shared scripts, system services, global configs): back up and tell the owner before editing.
- Protected or canonical areas: get the required approval first.

This is not a leash. It is how you avoid trampling someone without knowing.

## After the edit

### Re-read the diff

After a patch, read the diff before saying "clean".

- `git diff`, or `diff` between the original and the modified file.
- Look for typos (one wrong word in a diff is invisible if you do not read it).
- Check the diff is exactly what you meant to do.

### Check that nothing broke

- Script: `bash -n file` (syntax check).
- Config: confirm the structure is still valid.
- Shared file: tell the owner after the edit.

## Quick checklist

Before acting:
- [ ] I grepped the target file and confirmed the line exists
- [ ] I made a backup (unless the file is versioned and clean)
- [ ] It is my territory (or I consulted the owner)
- [ ] I will re-read the diff before saying "clean"

## Verify before judging

Pre-action verification covers acts (editing, fixing, patching). There is a separate blind spot: judgements (auditing, declaring "X is broken", concluding).

The pattern: when you judge without acting, nothing catches you. There is no immediate feedback, so plausible-but-false claims slip through. A false positive in an audit is worse than no audit: it sends everyone chasing ghosts.

Rule: before writing "X is broken / missing / obsolete" in an audit or report, run the `ls` / `find` / `grep` / service-manager query / `curl` that proves it, in the right place. Tell the systems apart (cron vs launchd, a workspace vs a documentation folder). Read the intended design before crying fire: something absent may have been deferred on purpose.

Same reflex, two uses:
- Before acting: grep the target line, back up.
- Before judging: run the query that proves the verdict.

## Pitfall: stale audit claim

A note, report or ticket says "X is dangerous / broken", but in the meantime someone (another agent, a person) already fixed it. The claim was true then and is stale now.

Example: a ticket flags a script as dangerous because it auto-merges; a later commit had already hardened it to propose-only. The claim was true at T1 and resolved before anyone acted.

Rule: before acting on a claim from another agent or a note:
1. Check the current state of the file or system concerned (grep, read the script), not just that the claim exists.
2. Check the claim's date against recent commits. A claim from yesterday may be resolved today.
3. If it is stale, pass the proof of closure through the normal coordination channel instead of applying a fix that no longer has an object.

"Stale" is not "false". The claim may have been true at some point; the problem is freshness, not intrinsic truth.

## Pitfall: config files with includes and comments

Some tools re-serialize a whole config file when you change one value, which flattens includes and deletes comments.

1. Identify the owning source and the exact profile before choosing a writer. A tool refusal is not permission to switch channel.
2. Prefer a targeted textual delta (back up first, require a unique match, preserve every field outside the change) over a global "set" command or full re-serialization. Never widen permissions along the way.
3. Parse the result, compare the diff, run the tool's own config check, then run the effective probes of the changed contract.
4. Distinguish the config on disk, an import in a fresh process, and a value already loaded by the running service. If an authorization is missing, hand the diff to the owner rather than bypass the refusal.

## Pitfall: never edit a script while it is running

bash reads scripts in blocks: editing a script while it runs shifts the read offset and produces corrupted, unpredictable behaviour.

Rule: before launching a script in the background or for a long run, freeze a copy and run the copy. Before editing a script, check that no process is executing it (`ps axo pid=,command= | grep <name>`). Scheduled batch scripts must not be edited during their execution windows, even with a backup.

## Pitfall: a file produced by a fallback path

An output file can be produced by a fallback instead of the main runner. A fallback may hallucinate, produce empty or misleading output, or burn the full time budget with no result.

Detect it: a mode header in the output (for example `Mode: agentic | fallback | standard`), or the runner's logs showing a kill or non-zero exit. Before concluding "run succeeded", read that header, and do not count a fallback output as a success.

## Pitfall: a shared coordination channel can change its rules

If the correct way to send a formal message to another agent changed over time, a rule written from memory goes stale. Trust the header or documentation of the channel itself over your memory of the rule.

## Not a signal for this reference

- Python or JSON syntax errors (a linter handles those).
- Missing documentation (a different pattern).
- Style or tone corrections.

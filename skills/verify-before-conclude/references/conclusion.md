# Verify before concluding: judge on what is verified, not what is plausible

When you conclude "X is broken" or "Y is missing" without running the `ls` / `grep` / service query in the right place, you produce plausible-but-false claims. This reference forces verification before any conclusion about system state.

## When to apply

Before any statement about the state of a system:
- "This file is missing"
- "This service is broken"
- "This config has drifted"
- "This scheduled job never ran"
- "This directory does not exist"
- "This feature is not implemented"

No modifying action is needed to trigger the reflex. Merely formulating a verdict about real state is enough.

## The three checks, in order

### 1. Look in the RIGHT place

Every component lives in a specific location. Do not search in the first folder that comes to mind.

Before searching, identify the canonical location of the component (its config, its logs, its scheduler, its source of truth). If you do not know it, look in the 2-3 probable places, not just one.

Classic traps: searching a working directory for a file that lives in the documentation repository; looking in cron for a job that runs under launchd; looking at a stale copy of a config instead of the one actually loaded.

### 2. Distinguish observed state from expected state

An absence can be intentional, yet a check may still demand the old state. Before repairing a service:

1. Read the exact assertion that fails and the component's current contract in its owner's tracking. Find the source of any authorization that would justify a mutation; a third party's account does not grant it.
2. Match the stop or mode-change record against a current non-mutating observation: process, listener, service-manager state or health endpoint. A closed port confirms that nothing was listening at that moment, not why, nor whether it was authorized.
3. Compare the two. Expected active but absent: a defect to diagnose. Stop explicitly requested and observed: state conforms to that contract. Oracle still demanding an active service: an incompatibility of expectations to name. If the source is missing, keep the intent UNKNOWN.
4. Keep the oracle's FAIL and the targeted PASSes as distinct verdicts. Do not restart a component that belongs to another workstream, and do not loosen the check to produce green. Any change to the oracle needs its own contract and positive/negative cases covering the allowed states; a real outage must not become an intentional stop by default.

### 3. Distinguish SYSTEMS

Two systems are not one broken system. Never conflate separate mechanisms.

- Two schedulers (cron vs launchd, or an agent's own cron tool) are different systems.
- A shell script is not a service definition.
- A log file is not a config file.

Classic trap: saying "the heartbeat does not run" after looking at the cron jobs, when it runs under another scheduler.

Rule: identify the exact system, verify that system, do not generalize.

## Attributing a mutation from partial traces

1. **Fix the action and the interval to explain.** Distinguish the alleged operation, the state currently visible, and the service's recovery events. A local restart and a remote mutation are different facts.
2. **Inventory every relevant path found.** Reconcile the main collector, ad-hoc scripts, media downloads, tests and other known clients with their execution receipts. Reading only the main collector can miss a second path used later. Keep original timestamps and leave an unestablished time unknown.
3. **Separate possible code from attested action.** Sources show which calls a path can make; native arguments and results establish what was actually exercised. A client that contains only GET calls lets you say no explicit mutation call was found in that code, not that the server had no internal side effects or that no other client acted. A session's status (busy, idle) read once establishes its state at that moment, not a conversation's history. Also separate the state of an automation from the state of its execution: a goal marked paused does not show that its session is idle, since an interactive request can continue the work there. Before attributing an absent owner or launching a replacement, reconcile the goal against native events and the latest attributed writes in the scope; a frozen tracking state does not replace that proof.
4. **Answer at the level of coverage obtained.** List the paths inspected, the operations explicitly found, and the zones not observed. Without an exhaustive log, do not turn "no explicit call found" into "nobody modified this object". Do not reproduce the mutation or open extra confidential content just to reassure; choose a non-mutating probe if it can really tell the causes apart.

## Checklist before concluding

Before writing "X is broken / missing / drifted":
- [ ] I identified the component's canonical location
- [ ] I ran the `ls` / `grep` / service query that proves it
- [ ] I compared the observed state with the current contract and its source, to see whether the absence is intentional
- [ ] I distinguished the systems (one scheduler vs another, working copy vs source of truth, and so on)
- [ ] I can show both the command and its output

## Not a signal for this reference

- Syntax errors (a linter handles them).
- Missing documentation (another pattern).
- Style or tone corrections.
- Post-action checks (see `references/completion.md`).

This reference covers only forming conclusions about system state: saying "X is broken" without proof.

## Examples of a false positive avoided

Before (false positive):
> "ROADMAP.md does not exist in the working directory."
> `ls work/ROADMAP.md` returns "not found", so: "BROKEN".

After (correct verification):
> `find ~ -name "ROADMAP.md"` returns `~/docs/ROADMAP.md`: it exists, in the right place.
> `grep "ROADMAP" README.md` shows it is referenced but intentionally not in the working directory: NOT BROKEN.

Before (false positive):
> "The heartbeat does not run: its cron entry has `last_run_at: null`."

After (correct verification):
> The service manager lists the heartbeat job, and its log file exists with a recent entry.
> NOT BROKEN: it runs under the system scheduler, not the cron tool.

## Pitfalls

- **An empty response is not a diagnosis of absence.** Look for explicit not-found, truncation or extraction-failure indicators before interpreting empty content. If still ambiguous, check the exact path with `stat` / `lstat` and keep any error: an actually empty file, a dangling link, denied access and an absent target are different states.
- **"Not found from my sandbox" is not "does not exist."** Your sandbox may not resolve some paths (OS permissions, absolute paths outside the allowed area). Say what you saw, not what is.
- **Separate VERIFIED, INFERRED and UNKNOWN.** Tie each verdict to its source, its timestamp and the boundary tested. Reuse dated evidence while its boundary still applies, without presenting it as a fresh run; a change of turn does not invalidate it by itself. A memory recall is a lead to verify, not an execution receipt.
- **Never "repaired / resolved" on a snapshot.** A state observed once can be transient. Probe again later, or say "holding for now". Persistence is proven, not declared.
- **Overcorrecting the other way.** Do not say "everything is wrong" just because you had false positives before. Some things ARE broken. The aim is to verify, not to deny everything.
- **Absence is not a bug.** Something absent may be deferred, disabled or not implemented. Read the intended design before concluding.

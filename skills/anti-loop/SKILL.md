---
name: anti-loop
description: Use for a complex, long-running or multi-step task that is looping, repeating tools, searches or status checks, or no longer adding evidence. Reuse precedents, fix the observable outcome, track global progress, pivot once, then deliver or hand over. Also use when the runtime warns about repeated identical tool calls.
metadata:
  version: "1"
  tags: "loops, execution, progress, verification"
---

# Anti-loop: execute until a proven outcome

This skill does not reduce initiative. It stops initiative from dissolving into searches, checks, plans and tool changes that close nothing.

## When to use

- The mission needs several tools, sources, files or steps.
- A similar task was already done before.
- The same gap, status, result or reasoning comes back twice.
- The type of tool changes but the outcome does not move.
- The runtime warns about repeated identical calls (in Hermes Agent, a `[hermes note: … consecutive identical call …]` or a `Tool loop warning`).

## 1. Mission contract

Before the first batch of calls, fix this compact contract. It can live in your reasoning or todo list; do not print it as a decorative report.

```text
OUTCOME:    the observable state the user asked for
DONE_WHEN:  the evidence that honestly allows "done"
REUSE:      earlier sessions, skills, scripts, manifests or deliverables to inspect first
GAPS:       unknowns or dependencies still blocking DONE_WHEN
NEXT:       one action that closes one specific gap
STOP:       success, a precise external blocker, or a hand-over
```

## 2. Order of execution

1. **Anchor the outcome.** Keep the user's result stable even if the means change. Preserve its scope and criteria; do not invent a stricter requirement for placement, format or source. If an ambiguity changes the status, show both interpretations instead of silently choosing one.
2. **Reuse before rebuilding.** Read earlier sessions, files, scripts and methods that are similar. A neighbouring folder or platform already handled is a prototype.
3. **Inventory the real state.** Separate `achieved + proof`, `missing`, `uncertain`. "Not found in the sample" never means "does not exist". A snapshot proves a present state, not a history: do not write "moved", "deleted" or "modified" without proof of a transition.
4. **Execute by gap.** Each call must close a named gap, produce evidence, or invalidate a hypothesis. Otherwise it does not deserve a call.
5. **Land after each batch; do not end the mission.** Update `achieved / missing / next`, then run the next authorized gap of the parent contract. A verified sub-batch or an interim report is not a stopping point while a useful action remains possible.
6. **Prove before announcing.** Tie the proof to the code, scope and state actually exercised. A kept receipt remains valid for an unchanged artifact: check that it still matches rather than re-running the same tests because a new turn started. Re-probe volatile states according to how fresh they need to be. A green targeted suite does not prove the full outcome of the parent contract.

## 3. Global no-progress counter

The counter applies to the outcome, not to the name of the tool.

- The same gap with no new evidence across `web_search -> terminal -> memory -> todo` counts as one campaign that is not advancing.
- Two consecutive actions that close no gap: pause and take a factual stock.
- Allow **one material pivot**: a new source, a different causal path, an explicit reduction of scope, or building the part that does not depend on the blocker.
- If the pivot produces nothing new: stop that campaign on that gap and name the exact blocker. Move to the first independent remaining authorized item of the parent contract; do not turn one branch's blocker into a stop for the whole mission. Return a partial state only when no authorized next action can bring evidence.

Changing only the tool, the wording or a marker file is not a pivot. Also count CLI help calls, schema introspection and context reloads when they change neither the evidence nor the next decision. Before exploring another connector, define the minimal read-only operation that would prove access to the target; a discovered schema or a process exiting with code 0 does not replace it. An announced mutation is not proof of an effect.

## 4. Ambitious research, bounded by the outcome

Self-initiated research is free and encouraged when it can change a decision, supply missing evidence or unblock the deliverable.

- Before the first query: name the gap and the stopping criterion.
- Each following query must fill a gap revealed by the previous one.
- Research that changes neither evidence, decision nor deliverable stops.
- Return to the deliverable as soon as the decisive claims are sufficiently sourced.

## 5. Responding to a runtime guard

When a loop guard intervenes:

1. Do not replay the blocked call.
2. Name the gap that has not changed.
3. Restart from the last verified result without re-reading what is already in context.
4. Separate the forbidden call from its consequences for the task: continue with the first independent authorized gap; if an essential dependency stays unavailable, leave only that branch blocked. A refusal to reload does not cancel results already obtained or the mission's other capabilities.
5. Never change tool or superficially alter parameters just to get around the guard. If no authorized action remains, return the last verified results, the evidence still missing, and the exact access or decision needed. Do not ask for a bare "continue" to restart the same preparation when the execution mandate already exists.

## Repeated verification reminders

Hermes Agent sends such reminders when its verification evidence goes stale after an edit. On another agent, apply the same steps to any repeated prompt to re-check your work.

1. Find the last receipt: the command actually run, the raw result, its scope, revision or fingerprints, and what changed since.
2. Tell apart a behaviour failure, evidence that went stale, and evidence the completion mechanism did not recognize. They call for different fixes.
3. If recognition is ambiguous, run the relevant canonical selection directly, or an explicitly bounded ad-hoc check if no recipe is declared. Do not change the code or fabricate a receipt to satisfy the alert.
4. After a pass on the current sources, return to the next real gap. An identical reminder with no source change and no new failure does not justify a new test campaign or a second identical final answer.

## Waiting on something external

1. Name the evidence still awaited, who produces it, and the event that will make looking for it useful: a provider result, a scheduled run, a delivery or a decision. Tell a time-based wait from a need for a user answer; do not ask for approval when only a future result is missing.
2. Finish the independent branches, then keep one checkpoint and the state of the owning component. Before leaving a long run, check separately that the process survives, that batches chain, that the agent will actually be woken, and that the result reaches the user. A launch receipt or a notification request proves none of these on its own. Prefer the platform's own continuation mechanism. Do not force the awaited event or promise an automatic resumption you have not tested.
3. When a completion notification arrives, tie it to its producer and to the contract still active before resuming. A technical success closes only its own phase: it does not reopen a suspended branch, replace a missing authorization, or become a new request to the user. Respect a notification that asks for no reply. If the active contract allows continuing, consume the result and run the next gap without replaying what is achieved.
4. When an identical reminder arrives, check whether it brings the awaited event or whether its production window has become relevant. If not, reuse the last dated finding: do not re-poll the same receipts, regenerate reports or reopen validated tests.
5. If a reminder contradicts the control state, treat that inconsistency as its own gap under the same global no-progress budget. Keep an unproven cause as UNKNOWN and stop after the bounded pivot.

## Resuming after an interruption

- Rebuild the contract of the last request before preparing execution. A restored task list describes a state, not a new order to resume; a branch waiting on a human action keeps that precondition and the authorizations already given. Do not relaunch it during another mission or ask for the same approval again.
- Choose the next authorized gap before reloading its dependencies. Reload what was really lost, or what the current operation explicitly needs fresh; otherwise reuse the full body already readable, not a summary or a pointer. Do not bulk-reload skills from closed or unrelated branches: that preparation can trigger another context compression before any execution.
- After a successful load, execute the chosen gap or deliver the result already prepared.
- Tell apart reasoning repetition, replayed notifications, quota refusals and empty-stream retries from timestamped logs. A live process or a heartbeat does not prove business progress.
- Before relaunching failed sub-tasks, collect their artifacts and check which route failed. A quota failure followed by an unavailable fallback is not solved by an identical new fan-out.

## 6. Exit test

Before saying "done", answer yes to all five:

- Does the observable `OUTCOME` exist?
- Does each element of `DONE_WHEN` have proof?
- Was the final deliverable re-read or tested?
- Are the remaining gaps explicitly separated from the finished work?
- Does the final answer stop after the proven outcome, without restarting its summary?

Otherwise, continue only if a reversible action closes a specific gap. If none does, land honestly.

## References

- `references/incidents-and-antipatterns.md`: symptoms by tool and common anti-patterns.
- `references/runtime-incidents.md`: repeated mutations, syntax validation, cross-turn repetition and user stop contracts.

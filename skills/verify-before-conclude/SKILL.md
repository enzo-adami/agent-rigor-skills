---
name: verify-before-conclude
description: "Use when verifying actions, claims, fixes or completion. Routes through one verification lifecycle (pre-action, conclusion, iteration, completion): check the target before changing it, check the deciding source before saying something is broken, missing, stale or fixed, and run a fresh oracle before saying done. Separate VERIFIED, INFERRED and UNKNOWN."
metadata:
  version: "1"
  tags: "verification, evidence, lifecycle, completion"
---

# Verification lifecycle router

Verification is one lifecycle with four phases, not four competing skills. Load only the reference for the active phase.

## Route

| Phase | Deciding question | Reference |
|---|---|---|
| `pre-action` | Are the target, the authority, the current state and the rollback known before mutating anything? | `references/pre-action.md` |
| `conclusion` | Is a claim such as broken, missing, stale, fixed or causal supported? | `references/conclusion.md` |
| `iteration` | Does generated output need a bounded generate / check / correct / re-check loop? | `references/iteration.md` |
| `completion` | Do fresh tests or observations prove the requested outcome now? | `references/completion.md` |

## Shared contract

1. State the exact claim or decision being verified.
2. Choose evidence that can falsify it. A proxy is not enough when the deciding source is available.
3. Run the smallest relevant check and keep its result.
4. Separate `VERIFIED`, `INFERRED` and `UNKNOWN`.
5. If a correction is needed, change one causal variable and re-run the same oracle.
6. Stop after three failed correction cycles or one precise external blocker.

## Evidence rules

Some rules name native receipts: the `verified` flag that Hermes Agent's file tools return after a write, and the receipts of its verification recipes (`agent/verify`). On another harness, apply them to the record your tools leave, or read the target back.

- After an external write, read back the exact target; an API acknowledgement is not state verification. For an internal file edit, a native `verified: true` receipt already proves the on-disk content, so do not re-read merely to repeat that check. Syntax, behaviour and semantic requirements still need their own oracle.
- A visible client is not automatically the causal client. When investigating an alleged mutation, inventory the relevant clients and code paths over the stated interval before attributing or excluding an action. Finding only GET calls in one reader proves neither the absence of internal side effects nor the absence of mutations by other clients; keep unobserved paths UNKNOWN. See `references/conclusion.md`, "Attributing a mutation from partial traces".
- A snapshot proves the observed state at its timestamp and scope, not the present state, later events or persistence. See also `snapshot-not-cause`.
- If a global test suite timed out or was interrupted, keep that verdict even when the affected files pass in isolation. Isolated replay diagnoses that subset; it neither completes the global run nor proves a repair. Keep per-run counts separate and the cause UNKNOWN until a discriminating experiment establishes it. See `references/completion.md`, "Interrupted suite or timed-out files".
- For changes to skills or tool routing, define the claimed improvement before choosing the probe. Test a proposed solution before presenting it as effective, and distinguish documentation correctness, execution through the native path, and spontaneous selection during an ordinary task. A cold model run explicitly told which reference or tool to use tests guided application, not discovery. Compare like-for-like baselines before claiming a gain; if both already pass, report no demonstrated improvement. Never count a tested but uninstalled candidate as an active repair.
- Build factual citations from the primary evidence record, not from conversational recall. Copy hashes mechanically and check that dates, roles, page counts and quoted wording belong to the same source. A correct hash does not validate the interpretation around it. When a handoff announces hashes, reconcile each artifact separately: a matching structured file does not attest the note that accompanies it. Keep a divergent source and its author UNKNOWN unless traced.
- Capture an already-executed check from its native records before repeating it for presentation. Keep the actual request arguments, the result and the execution identity together. Take the exit status from the terminal completion record: a paged log may omit it, and "exited" or a green summary does not supply a missing code. Never fill a missing evidence field with a presumed zero. See `references/completion.md`, "Capturing evidence already produced".
- Keep targeted or ad-hoc checks, the canonical project suite, and native verification receipts as distinct claims; one passing layer does not validate the others. Interpret `scope: full` relative to the detected recipe, not as proof of unconfigured build, start or readiness phases. Do the intended writes first (final checklists, journals, reports, archives, cleanup), then run the canonical tests of each affected root. Treat a later bookkeeping edit as a real edit and refresh only the receipt it affects.
- An inherited setting is not validated by its age; compare it with its current authorized contract. Before repairing a global health failure, compare the exact failed assertion with the affected component's expected state and owner. A deliberately stopped component or an outstanding operational obligation can fail a global gate without showing a code regression. Keep the actual FAIL next to the scoped artifact results; do not widen the task into unrelated repairs, restart a component, weaken the oracle or clear flags just to get PASS. Report the concrete blocking assertion and the responsible workflow once. See `references/conclusion.md`, "Distinguish observed state from expected state".
- `done`, `fixed` and `resolved` require evidence bound to the current target and the tested boundary, plus a persistence check when the state can rebound. Reuse dated deterministic evidence when its boundary still matches; a new conversation turn alone does not require a re-run. Do not present reused evidence as a fresh execution.

## Counter-triggers

- A broad review of a whole system, or another full audit, is a different task from this router.
- Pure research that does not support an action or claim does not invoke this router.
- On a repeated freshness alert (Hermes Agent's verification nudges), classify the native receipt first: absent, stale, fresh-passing or fresh-failing, using its scope and the last relevant edit. A fresh FAIL is not a missing test. If it already identifies a precise blocker and no relevant input has changed, keep that verdict and stop, rather than re-running the same suite or rewriting the same conclusion. For a duplicate machine-only reminder, do not reload the same material or send another acknowledgement solely to answer it. A new user question still deserves a direct answer. Reopen checks on a changed boundary, new discriminating evidence or an authorized correction. An unchanged artifact alone does not qualify changed producers, data or dependencies.
- In a shared checkout, seal each verification slice against its target hashes, relevant producers and dependencies, and the observed cutoff. A clean integrity scan is a point-in-time result, not a duty to chase every concurrent edit until all writers stop. Reopen checks when a changed input can affect the tested contract; attribute unrelated findings to their actual owner without accepting their unread changes or declaring their work validated. Do not use this boundary to abandon an in-scope defect. Group planned final reports and cleanup before the final gate; if only a delivery document changes afterwards, refresh that root's check rather than replaying unchanged code suites.

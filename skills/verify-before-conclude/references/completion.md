# Verify before declaring done

Use this phase of the `verify-before-conclude` router for a final claim: done, fixed, tests passing, criteria met.

## Contract

1. Name the claim and its scope precisely.
2. Choose the oracle that could refute it: a test of the modified contract, the actual result, a diff, a primary source or a criteria check.
3. Run the check in the current turn and read the relevant output in full: exit code, failures, skips and limits. If earlier evidence is reused, date it and check that the target and version have not changed; do not present it as a new run.
4. Match each requested criterion to a piece of evidence. Partial evidence validates only its scope; the rest stays UNKNOWN, not implicitly PASS.
5. Report the result, the evidence and the limits. After a correction, replay the same oracle.

## Choosing the evidence

| Claim | Expected evidence | Limit |
|---|---|---|
| Tests pass | Command run, exit code and results | A skipped test does not pass |
| Bug fixed | The case that reproduced the bug now passes | Another green test is not enough |
| Build succeeded | A full build on the announced target and version | Lint alone does not prove a build |
| Criteria met | Mapping of each criterion to an observed result | A ticked plan does not prove the deliverable |
| Delegated work integrated | Artifact or diff inspected, plus a local oracle | The delegate's summary is not the oracle |

## RED/GREEN and isolation

Before a code fix, make the test fail on the baseline when the bug is reproducible, then make it pass on the fix. Keep both results. Test a rollback or an old version in an isolated copy; do not blindly restore live files that carry other people's changes. Deterministic document checks do not replace a behavioural test.

When the test harness deliberately blocks the network, neutralizes credentials or forces an error response, attribute the result to that test boundary: it does not demonstrate a real provider outage. A captured request may qualify the transport and data minimization but not the inference. Keep the failure of the canonical suite separate; do not replace its recipe, weaken its expectations, or replay a green targeted cohort to erase a legitimate overall failure.

## Capturing evidence already produced

1. **Reuse native records.** For a background process, retrieve its log and its terminal result for the exit code. Keep both sources: a paged log can show `status: exited` without an exit code. Do not re-run the command to get a nicer display, and do not infer zero from a green summary. A persisted terminal capture may contain a full JSON document followed by transport markers; when a parser reports "extra data", split the document from its suffix (for example with `JSONDecoder.raw_decode`) and examine the whole suffix: only the markers you have identified are metadata, anything else needs an explanation. For a file supposed to be pure JSON, parse its original bytes separately: an error in the rendered view does not by itself prove corruption, and a present success does not establish the cause of an old error. Also check for truncated lines: a "not truncated" flag can hide a long JSON line that was cut. Decode the original bytes read-only and reduce the result before bringing it back into context.
2. **Tie the request to the real result.** For a probe by a session tool, keep the exact arguments, the call id, the native output and the session concerned. If results persist in a transcript database, discover its schema, open it read-only, and filter on the active session and the retained calls only. Link the tool-call arguments to the result by call id rather than copying an expected list from memory. Do not export the whole transcript or messages foreign to the evidence.
3. **Check the contract in a bounded collector.** On a non-sensitive fixture, compare the real sets with the expected positive and the empty negative, including paths with spaces and the modes or orders actually requested. Check the declared total against the enumerated results. A collector that transforms existing results is not a new run of the probe.
4. **Keep provenance and scope.** Emit a derived artifact with references to the source records, command and arguments, results, observation time and process identity where relevant. Leave native receipts unchanged; take values and codes from them, never from constants meant to complete their schema. Distinguish collection time from execution time. For a batch with announced hashes, list per file the exact path, announced hash, observed hash and verdict. If a note diverges but the structured data matches, check the conclusions against that data and its sources in the derived receipt; keep the divergence without invalidating the whole batch or accepting the note by transitivity. Attribute separately the integrity check, the semantic verification, the tests actually run and the owner's adoption. Clean up the ad-hoc collector before the last required native check.

## Interrupted suite or timed-out files

1. Keep the global receipt and its real verdict, the command, the environment, the interrupted paths and the completed results. A file timeout is neither a skipped test nor a passing file; a green native receipt of another scope does not clear it.
2. Replay only the affected files via the owning runner and the same environment. State the diagnostic differences (concurrency, delay, enabled fault handler) instead of presenting the isolation as a comparable global replay. If parallel interaction is suspected, compare a serial and a parallel run of the same subset without changing sources at the same time.
3. Report the global result and each replay separately. Isolated passes, even repeated, only establish that the failure was not reproduced under those conditions. Do not add their counts to the global total or announce a fix without a demonstrated causal change. A snapshot of swap or load does not establish the cause of a timeout.
4. To qualify the whole suite, obtain a full run of the same global contract on the current target. Reconcile the initial manifest, the arguments actually passed to the runner and its collected inventory: a launcher can add a compatibility file that is not in the manifest. Parse according to the launcher's real grammar, without assumed position slices or a total rebuilt from several sub-suites. Keep the historical failure and distinguish a green global replay from a repaired cause. Do not drop slow files or arbitrarily raise the timeout to manufacture PASS.

## Do not repeat a check without reason

- An internal write with a native `verified: true` receipt (Hermes Agent's file tools return one) already proves its on-disk content. Do not re-read just to confirm that write; syntax, semantics and behaviour can need their own tests.
- After an external write, read back the exact target: an API acknowledgement is not the final state.
- Re-probe a state that may rebound before calling it durable.
- For an immutable artifact and a deterministic test, no ritual loop.
- Before recommending a new review after a rejected replay, compare the fingerprints of the payload, the pre-images and the producers with the existing review, respecting its scope and the adopting authority. If they match and the current replay passes, reuse that evidence and the owning writer or lock instead of changing code whose failure no longer reproduces. Keep the historical rejection, the current requalification and the still-unknown cause separate; a receipt that kept only a summary cannot reconstruct a causal story.
- Verification is proportional to the claim. A task, a delegation or a positive sentence does not by itself require an audit.

## Minimal output

`VERIFIED`: what the evidence establishes. `INFERRED`: interpretation, kept separate. `UNKNOWN/BLOCKED`: a criterion not exercised, or a precise obstacle and the next proof. Do not promise to test later when the test can run now.

## Ad-hoc check when no usable suite exists

1. If no relevant canonical suite can be identified, use a temporary script created in an allowed temp directory. Do not move it outside the allowed scope or invent an artificial recipe to get PASS. Separate the result of the check from any recognition by a native verification registry: a successful command does not prove the registry accepted it. Do not call this procedure "project suite green".
2. Verify separately the syntax or compilation, the behaviour of the contract, and the integrity of the real deliverables. For a data reader, exercise synthetic positive and negative fixtures (empty, missing fields, duplicates, orphan references, invalid input) without presenting them as business data or proof of historical completeness. If a one-shot collector makes network calls on load, do not import it whole to test a function: extract the needed definitions with `ast.parse`, then `compile` / `exec` them in a namespace with a mocked client. Check the allowed endpoints and methods and the absence of sensitive bodies in the projection. To exercise its real readers, redirect only the output directory to an allowed temporary fixture, preserve the sources, and test the refusal to overwrite an existing receipt. State this adaptation and the absence of network calls; the harness qualifies the exercised contract, not a new live collection.
3. Keep outside the temp area the raw log, the ids of the tests run, the command, the environment boundary and the fingerprints of tested inputs and outputs; then clean up the fixtures and script before the last native check, when relevant. Tell distinct tests, a subset replay and an integrity check apart: do not add their counts or present a hash comparison as a new functional run. Name the checks omitted and date any reused evidence. A successful compilation is not type validation, and a total of checks does not qualify a causal claim.

## Closing order for a native verification receipt

This section applies where the harness keeps native verification receipts and recipes, as Hermes Agent does (`agent/verify`); elsewhere, skip it.

1. **Pick the right root.** Identify the project whose tracking is stale and its parent repository, if any; a code directory, a workspace and a nested project can carry different recipes. Do not blindly take the Git root or the current directory as the target. Tie each claim to the receipt of its target: a suite run in one checkout may qualify a fix without refreshing the receipt of the workspace. If the workspace receipt is what is asked, inspect and run its recipe from its own root; do not repeat the code suite to fix a target mismatch.
2. **Inspect without running.** Read the project's recipe or manifest: bootstrap, build, test, start and readiness. The runner can install dependencies or start a service, so it is not read-only by nature. Do not widen those effects beyond the mandate.
3. **Finish the writes and cleanup.** Complete the task-list closure, tracking boxes and journals, then reports, application receipts, handoffs, catalogs, skills and temp files, before the last recognized check. Do not add after the check a last ticked box or a presentation copy: these writes can make the receipt stale without changing production code. Once the receipt is obtained, keep delivery read-only; if only a delivery write remains, then refresh that root's receipt without replaying unchanged code suites.
4. **Run directly, from the target to the required parent.** If both roots need a receipt, run the canonical cohort in the candidate checkout first, then the verification command in the delivery root. Each qualifying terminal call carries the command alone, with the checkout as the working directory, with no collector wrapper or chain that re-reads a log to reproduce its summary. Reuse the form announced by the recipe, without inventing a new invocation. Keep the reported scope (for example `targeted`). Wrapped tests can pass without refreshing the recognized receipt; an alert alone does not prove that cause. If no direct receipt matches the current version and cohort, replay that cohort directly, without changing code or widening the suite. If the matching receipt already exists, read it rather than start again.
   **Tests present, recipe absent.** "No recipe" describes detection at that root, not the repository's content. Before fabricating a probe, identify the shipped tests and their runner; run the existing cohort without removing modules. Keep the cases actually run separate from the absence of a native receipt; do not rerun the parent's suite to fill the gap. If permanent adoption of a recipe is requested and authorized, check the current state of the recipe file, plan the rollback and register the cohort with the project's own writer without replacing stricter checks; run it from that root and re-read the receipt before declaring it installed. If the approval request expires or is refused, do not retry by another channel. Never fill the evidence registry by hand.
5. **Read the limits of the result.** Examine `ok`, the exit code, the phases, failures, skips, warnings and readiness. `ok: true` for a test-only recipe proves neither build, nor start, nor readiness; `readiness: null` is not exercised. A PASS can coexist with WARN or UNKNOWN items: do not rephrase them as overall health.
6. **Check the tracking without fabricating it.** Read the available verification status and evidence fields for each required root; the parent's receipt does not implicitly cover the candidate. Before looking for a tracking line, reconcile the working directory, the recipe root and the canonical root recorded by the runner: a nested workspace can be tracked under its parent repository, so the absence of a line at the cwd path does not prove a missing or stale receipt. When inspecting an evidence database, open it read-only, discover the schema, and filter in the query on the active session and the roots concerned. Fetch the status row first, then follow its last-event key to the exact event rather than searching for the literal shell string. Match the verdict to the event, the recorded state and any edits after the receipt; do not confuse a historical list of paths with a delta not yet verified.

   Compare the log and its manifest with the current sources, producers and imports, data, deliverables, runner and dependencies. Replay only the cohort whose comparison reveals a change or missing coverage. For a one-shot mutator, do not re-run the installation to refresh evidence: check its syntax with `ast.parse`, compare fingerprints with the pre-images and the manifest, and read its existing native execution receipt. Syntax alone does not attest behaviour; missing coverage needs an isolated fixture or stays unqualified. If the evidence matches but the status does not recognize it, end with "evidence reused, status not reconciled, cause not established"; do not edit the ledger, weaken the recipe or launch an unrelated qualification to force a PASS.

## Failure whose excerpt is truncated

1. Read the status and exit code before the summary: a tail excerpt can omit the first failing check while keeping the final warnings. Do not blame those warnings by proximity.
2. Read the recipe and the owning script to check their effects. Look first for an existing full log; otherwise, if a diagnostic run is authorized and repeatable without committing mutation, capture one invocation with complete stdout and stderr in a durable artifact. Do not replay an updater, a one-shot bridge or an external action just to recover its display.
3. If the same target passes with no change, keep separately the initial failure, the result of the replay and the unknown cause. A green replay shows neither a repair nor the cause of the intermittence; do not add a speculative fix or loop until green.
4. A direct diagnostic call to the underlying script does not replace its wrapper's native receipt. If it explains an already-fresh native FAIL with no change to the relevant inputs, keep that receipt and attach the diagnosis; do not rerun the wrapper just to repeat the same failure. If a correction, a relevant write or missing evidence invalidates the receipt, finish the needed notes and then run the canonical command of the right root directly.

## Silent outputs

In a transport oracle for a file search, accept a native response `{"total_count": 0}` with no `files` key as an empty list only if no error field is present and the explicit counter is consistent with the returned items. An absent optional key is not by itself a functional failure. Keep raw responses, and tell the correction of a harness false negative apart from a production fix.

An empty output proves neither the absence of an effect nor success. For an authorized command that actually ran, capturing a receipt on disk and reading it can separate a capture defect from a business defect. If the pre-execution guard says the command did not run, do not run it by another channel to avoid the guard: report the block and preserve the unknown effects before any repetition.

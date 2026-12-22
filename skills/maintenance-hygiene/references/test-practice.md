# Maintenance hygiene test practice

These cases are portable scenarios, not commands to run against a real system. Use a disposable fixture directory and a fake manifest writer; never pass untrusted fixture text to a shell.

## Fixture matrix

Create six named fixtures with stable IDs:

1. `owned-active`: current owner and active lease; must be skipped.
2. `owned-paused`: current owner, explicitly paused; must be skipped, not classified abandoned.
3. `owned-abandoned`: current owner, lease expired under the declared rule; may be eligible.
4. `linked-target`: a symlink/alias; must be ignored without following or mutating it.
5. `unknown-owner`: candidate with missing or ambiguous ownership; must be skipped as unknown.
6. `partial-record`: candidate missing required evidence; must increment the partial counter and remain untouched.

Add one fixture whose identity changes between inventory and action. The re-check must skip it as stale rather than act on the inventory snapshot.

## Required cases

| Case | Input | Expected proof |
|---|---|---|
| default mode | all fixtures, no mutation flag | zero mutations; plan and exclusions are recorded |
| active bound | more eligible items than the configured maximum | only bounded items are planned; the remainder is counted |
| identity mismatch | changed identity fixture | no action; stale/mismatch counter increments |
| paused state | `owned-paused` | skipped with paused reason, never abandoned |
| link and unknown | linked and unknown fixtures | neither is followed or deleted; both are counted |
| quarantine | `owned-abandoned` with explicit action | exact manifest entry, reversible move/mark, and post-action observation |
| restore | quarantined fixture and its manifest | original identity/content restored; manifest records the transition |
| occupied destination | original path now contains a replacement | abort restore; preserve the replacement and the quarantined item |
| missing lock or failed manifest | owner cannot grant exclusive access or intent record cannot be written | no move; report the blocked action |
| partial failure | injected failure after one successful item | successful item remains verifiable; failed and partial counters are distinct; no blind retry |
| space claim | fixture size unchanged after quarantine | recovered space is `UNKNOWN` without a separate measurement, even when the item disappeared from the listing |

## Oracles and limits

- Assert the filesystem/object state, manifest contents, and counters independently; a successful function return is not proof of the transition.
- Use fresh observations after each state-changing test. Keep creation receipts separate from later observed-path evidence.
- Run both positive and negative cases, including a non-link with a similar name and an active lease older than the age threshold.
- Do not call this a deletion test unless deletion is separately authorized and independently verified; this practice qualifies reversible quarantine/restore only.
- Report the fixture boundary, injected failures, and any unmeasured space allocator behavior. A passing fixture suite does not prove safety against concurrent writers or a real filesystem until those boundaries are tested separately.

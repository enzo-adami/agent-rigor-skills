---
name: anti-theatre
description: Use when an interface, report, status, toast, progress bar, or "done" claim could imply an effect. Verify the effect first, show pending/failed/unknown states honestly, and emit success only after the observable state has changed.
metadata:
  version: "1"
  tags: "anti-pattern, verification, ui-truth"
---

# Anti-theatre: signals without effects

## Definition

Theatre is a user-facing signal (toast, notification, status line, progress indicator, "done") that announces something that did not happen. It is subtler than a bug: the interface works, but it lies.

### Canonical pattern
1. Some mechanism detects a change (or believes it does).
2. It shows a success or "updated" signal.
3. The real effect did not occur: the render, the data or the state was not updated.

### Example (dashboard)
- `window.__renderDashboard(data)` is called, but the function does not exist and the call throws silently.
- The toast "Data updated" is shown anyway.
- The user sees a toast, but the dashboard has not changed.

## Rules

1. **Signal after the effect, never before.** A toast appears when the effect is done. If a reload is needed, the message must say "reloading", never just "updated".
2. **Check that something exists before calling it.** For a JS function, use `if (typeof fn === 'function')` or an honest fallback.
3. **Compare what matters.** To detect changes, compare raw text or a SHA-256 hash, not `btoa()` (it throws on characters above 0xFF). If the observation or comparison itself fails technically, the effect is `UNKNOWN`, not absent. A valid comparison that contradicts the expected result only proves what it covers. Do not emit success, and do not retry a non-idempotent action, before reconciling the exact target.
4. **If you cannot produce the real effect, do not emit success.** Show `pending`, `failed`, `blocked` or `unknown`, with the next useful observation. Silence is better than a status only when no status can help without misleading.

## Checklist before implementing a notification
- [ ] Does the real effect happen BEFORE the signal?
- [ ] Does the function or resource being called really exist (checked, not guessed)?
- [ ] Is the change comparison robust (not fragile on encoding)?
- [ ] If the effect fails, does the signal stay hidden (or report the failure)?

## Theatre is not limited to UI

The same pattern, signalling without producing, exists outside interfaces.

1. **Narration theatre.** Writing "I'm checking X" or "now I'll read Y" without the tool call following in the same turn. Describing an action is not the action. Any sentence in the near future ("I will...") is a signal: either the tool call follows immediately, or the sentence is theatre.
2. **Research theatre.** Self-initiated research is fine and encouraged. The theatre is research that leaves no trace: no sourced note, no updated estimate, no changed decision, no improved deliverable. Searching is not the signal; what the search changed is the effect. (See `anti-loop`, section on bounded research.)
3. **Completion theatre.** Marking a todo `completed`, or saying "done", "applied" or "fixed", without proof suited to the effect, produced in the same turn. The proof may be a re-read from disk, a test, a diff, live state or a verified external identifier. A "done" without an observation is a toast before the effect.

One test for all three: show the effect (tool output, diff, re-read file), not the signal.

## Diagnosing a premature stop

When an agent ended its turn before the work was done:
- Pick the exact turn boundary in the persisted messages; read the finish reason, the tool calls, and the obligations that were deferred.
- Check which skills were merely listed in the catalog, which were actually loaded, and which demonstrably influenced behaviour. Listing is not influence.
- Follow the real stop path. A stop hook that verifies certain edits does not verify that the whole task was completed, and some of its modes can be inactive in some channels.
- Do not blame a loop guard without proof that it fired, and do not present a characterization of existing behaviour as its repair.

## Pitfalls
- **`btoa()` on JSON:** throws on characters above 0xFF. Use SHA-256 or direct text comparison.
- **Empty `catch {}`:** swallows errors, so the effect fails while the code carries on and signals success.
- **Auto-closing toast:** if the real effect takes longer than the toast, the user sees "success" before reality.

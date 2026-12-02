---
name: constraint-report
description: Use when an audit, diagnosis, review, forecast, comparison, recommendation, or any non-trivial analysis may drive a decision. Add a short constraint report naming what was maximized, what was not examined, and the weakest evidence. Not for one-line verified facts or coordination pings.
---

# Constraint report: declare your blind spots

## Principle

An analysis that does not state its limits passes for exhaustive. A disguised blind spot becomes a false conclusion in the reader's head. Declaring what was not covered costs two lines and makes the rest falsifiable.

## Rule

At the end of any non-trivial analysis (audit, diagnosis, review, forecast, comparison), add a short block:

```
Constraint report:
- Maximized: <the axis actually covered, e.g. structural depth, completeness of the logs>
- Not examined: <axes left out, e.g. degradation over time, security surface, async path>
- Weakest evidence: <the least-verified link in the chain>
```

- The block says what THIS run did, not what the method promises.
- "Not examined" is never empty. An analysis with no declared blind spot is one whose blind spot is the declaration itself.
- "Weakest evidence" names the point where a skeptic should attack. Offering it invites verification instead of suffering it.

## Pitfalls

- **No empty ritual** (see `anti-theatre`): three generic items copied each time ("not everything read, not everything tested, ran out of time") is noise. Each item names a concrete axis of this particular analysis.
- The report does not replace verification; it bounds confidence. Labelling each claim `VERIFIED`, `INFERRED` or `UNKNOWN` (see `verify-before-conclude`) remains the per-claim discipline; the report bounds the whole.
- Trivial work is exempt: a ping, a single verified fact, a one-line answer needs no report. The threshold: as soon as a decision may rest on the analysis, the report is due.

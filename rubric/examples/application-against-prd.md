# Rubric: application against its PRD

Scores a software application out of 10.0 for how effectively it delivers its PRD. Evidence is behaviour the reviewer observed in the running application; code, documentation, and test results the reviewer did not produce are leads to follow, and count for nothing until observed. Bar: 8.0 to release. Uncalibrated.

## Criteria

### Coverage (40%)

What share of the PRD's must-have requirements work?

**Check:** List every must-have requirement with its acceptance criteria. Exercise each in the running application. A requirement passes when every one of its acceptance criteria is observed met; a requirement that partly works fails. Record pass or fail for each, with the action taken and the result seen.

- **10:** Every must-have passes.
- **5:** Four in five must-haves pass.
- **0:** Three in five or fewer pass.

### Outcome (25%)

Can the PRD's primary persona finish the jobs the PRD exists for?

**Check:** List the journeys the PRD states for its primary persona. Starting from a fresh account, attempt each in one continuous pass, using only what the application itself shows. Record every workaround: a retry, a refresh, a manual data fix, a step learned from the code or documentation.

- **10:** Every journey completes in one pass with no workaround, inside every target the PRD sets (steps, time).
- **5:** Every journey completes; exactly one needs a workaround or misses a stated target.
- **0:** A journey stalls before its end.

### Resilience (20%)

What happens off the happy path?

**Check:** In every primary flow run these probes: empty input, invalid input, oversized input, a repeated submission, a refresh mid-flow, a lost connection, access by a user without permission, a first use with no data. A probe fails on a crash, a raw error, a silent failure, or lost input. Record the result of each.

- **10:** Every probe ends with the application stating what happened and what to do next, and the user's input intact.
- **5:** Up to one probe in five fails, none losing input.
- **0:** More than two probes in five fail, or any probe loses input.

### Restraint (15%)

Does everything shipped trace to the PRD?

**Check:** Walk every screen, setting, and menu. List each one that traces to no requirement. Check the application against every non-goal the PRD states.

- **10:** Everything traces to a requirement, and every non-goal is absent.
- **5:** Up to three additions trace to no requirement; all leave the specified flows unchanged.
- **0:** A stated non-goal is built, or an addition changes a specified flow.

## Gates

- A must-have requirement is absent from the application: cap 7.9.
- Any flow exposes or destroys another user's data: cap 7.9.

## Scoring

1. Run every criterion's check and record what you observed. Whatever you did not observe counts as unmet.
2. Score every criterion 0–10, quoting the evidence. Score at an anchor only when you observed every clause of it; otherwise score below it.
3. Total = sum of score × weight, to one decimal.
4. Apply every failed gate's cap.
5. Report the total, the per-criterion scores with evidence, and the one change that would raise the total most.

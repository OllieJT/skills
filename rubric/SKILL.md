---
name: rubric
description: Develop a rubric with the user that scores a kind of work out of 10.0.
argument-hint: "[the work to score]"
disable-model-invocation: true
user-invocable: true
---

A rubric turns "is this good?" into a score out of 10.0 that a reviewer holding only the rubric and the work can reach. Develop one with the user for the work they name; scoring belongs to whoever is handed the rubric.

# The rubric

- **Criterion:** one quality of the work, scored 0–10. A rubric holds three to five; each one added dilutes the rest. A criterion is all of:
  - **Discriminating:** strong and mediocre work land far apart on it.
  - **Observable:** the reviewer can quote or point at the evidence in the work.
  - **Independent:** it can move while the others hold still. Two that always move together are one criterion.
- **Weight:** a criterion's share of the total, as percentages summing to 100.
- **Check:** what the reviewer does to gather a criterion's evidence, covering the whole work ("list every must-have requirement and exercise each"), so two reviewers look in the same places.
- **Anchor:** what the reviewer sees at 10, at 5, and at 0, in the user's own words. An anchor is **strict**: an observation with counts and thresholds ("eight of twelve outputs", "up to six defects") that reads the same to a generous reviewer and a harsh one.
- **Gate:** a pass/fail must-have whose failure sinks the work, capping the total just below the bar.
- **Bar:** the total at which the work is accepted.

# Developing it

Ask in **batches**: every question a step has open, numbered, in one message.

1. **Extract.** Read what exists first: the brief, examples the user accepted or rejected, review comments, any written standard. Then ask, as open questions, whatever reading left unanswered:
   - **Frame:** "What work is scored, and what decision does the score drive?"
   - **Contrast:** "Point me at the best and the most disappointing example of this. What did one have that the other lacked?"
   - **Excellence:** "What does a 10 have that an 8 lacks?"
   - **Rejection:** "What makes you send it back without reading further?"

   Each quality the user names is a candidate. Follow up in one batch on every candidate named without an instance ("feels cheap"), asking where they saw it. Finish when every candidate has an instance or the user says none exists.

2. **Draft** the whole rubric in the format below:
   - **Criteria:** the candidates that pass all three properties. When more than five pass, keep those that most separate the user's best example from their worst.
   - **Weights:** your proposal, each with the trade it implies ("Clarity 40 over Evidence 20: a clear, thinly evidenced piece beats the reverse").
   - **Checks and anchors:** from the user's words and instances. Mark every anchor you invented.
   - **Gates:** from the Rejection answers.

3. **Calibrate.** Score the user's real examples with the draft. The rubric is calibrated when it ranks them as the user did; set the bar between the lowest accepted and the highest rejected. With fewer than two real examples, mark the rubric uncalibrated.

4. **Confirm.** Show the rubric with its calibration scores, and ask in one batch: every implied trade, every invented anchor, every gate, the bar, and "What would still let you down in work that scores 10 here?" Revise and recalibrate until the user confirms the whole rubric, then save it where the user names, otherwise print it.

# Format

Before drafting, read one finished rubric for the grain an anchor needs: [homepage design](examples/homepage-design.md), [application against its PRD](examples/application-against-prd.md), [generative artwork](examples/generative-artwork.md). Its criteria belong to its own user; yours come from step 1.

```markdown
# Rubric: <the work>

Scores <the work> out of 10.0. Bar: <total> to <decision>. <Calibrated against N examples | Uncalibrated>.

## Criteria

### <Criterion> (<weight>%)

<The question the reviewer answers.>

**Check:** <what the reviewer does to gather the evidence>

- **10:** <what the reviewer sees>
- **5:** <what the reviewer sees>
- **0:** <what the reviewer sees>

## Gates

- <Condition>: cap <total>.

## Scoring

1. Run every criterion's check and record what you observed. Whatever you did not observe counts as unmet.
2. Score every criterion 0–10, quoting the evidence. Score at an anchor only when you observed every clause of it; otherwise score below it.
3. Total = sum of score × weight, to one decimal.
4. Apply every failed gate's cap.
5. Report the total, the per-criterion scores with evidence, and the one change that would raise the total most.
```

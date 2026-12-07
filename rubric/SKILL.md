---
name: rubric
description: Develop a rubric with the user that rates each quality of a kind of work 0–10.
argument-hint: "[the work to rate]"
disable-model-invocation: true
user-invocable: true
---

A rubric turns "is this good?" into a 0–10 rating on each quality that matters, which a reviewer holding only the rubric and the work can reach. Develop one with the user for the work they name; rating belongs to whoever is handed the rubric.

# The rubric

- **Criterion:** one quality of the work, rated 0–10 on its own. A rubric holds three to five. A criterion is all of:
  - **Discriminating:** strong and mediocre work land far apart on it.
  - **Observable:** the reviewer can quote or point at the evidence in the work.
  - **Independent:** it can move while the others hold still. Two that always move together are one criterion.
- **Check:** what the reviewer does to gather a criterion's evidence, covering the whole work ("list every must-have requirement and exercise each"), so two reviewers look in the same places.
- **Anchor:** what the reviewer sees at 10, at 5, and at 0, in the user's own words. An anchor is **strict**: an observation with counts and thresholds ("eight of twelve outputs", "up to six defects") that reads the same to a generous reviewer and a harsh one.
- **Gate:** a pass/fail must-have whose failure sends the work back whatever its ratings.

# Developing it

Ask in **batches**: every question a step has open, numbered, in one message.

1. **Extract.** Read what exists first: the brief, examples the user accepted or rejected, review comments, any written standard. Then ask, as open questions, whatever reading left unanswered:
   - **Frame:** "What work is rated, and what decision do the ratings drive?"
   - **Contrast:** "Point me at the best and the most disappointing example of this. What did one have that the other lacked?"
   - **Excellence:** "What does a 10 have that an 8 lacks?"
   - **Rejection:** "What makes you send it back without reading further?"

   Each quality the user names is a candidate. Follow up in one batch on every candidate named without an instance ("feels cheap"), asking where they saw it. Finish when every candidate has an instance or the user says none exists.

2. **Draft** the whole rubric in the format below:
   - **Criteria:** the candidates that pass all three properties. When more than five pass, keep those that most separate the user's best example from their worst.
   - **Checks and anchors:** from the user's words and instances. Mark every anchor you invented.
   - **Gates:** from the Rejection answers.

3. **Calibrate.** Rate the user's real examples with the draft. The rubric is calibrated when, on every criterion, the ratings order the examples as the user would on that quality, and every rejected example fails a gate or rates low on a criterion the user names as the reason. With fewer than two real examples, mark the rubric uncalibrated.

4. **Confirm.** Show the rubric with its calibration ratings, and ask in one batch: every invented anchor, every gate, and "What would still let you down in work rated 10 on every criterion here?" Revise and recalibrate until the user confirms the whole rubric, then save it where the user names, otherwise print it.

# Format

Before drafting, read one finished rubric for the grain an anchor needs: [homepage design](examples/homepage-design.md), [application against its PRD](examples/application-against-prd.md), [generative artwork](examples/generative-artwork.md). Its criteria belong to its own user; yours come from step 1.

```markdown
# Rubric: <the work>

Rates <the work> 0–10 on each criterion. <Calibrated against N examples | Uncalibrated>.

## Criteria

### <Criterion>

<The question the reviewer answers.>

**Check:** <what the reviewer does to gather the evidence>

- **10:** <what the reviewer sees>
- **5:** <what the reviewer sees>
- **0:** <what the reviewer sees>

## Gates

- <Condition that sends the work back.>

## Scoring

1. Run every criterion's check and record what you observed. Whatever you did not observe counts as unmet.
2. Rate every criterion 0–10. Rate at an anchor only when you observed every clause of it; otherwise rate below it.
3. Check every gate.
4. Report every failed gate, then one bullet per criterion, `**<Criterion>:** <rating>/10`, with a sub-bullet for every issue that held it below 10, quoting the evidence.
```

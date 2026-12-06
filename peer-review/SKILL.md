---
name: peer-review
description: Get a blind review of work from a fresh agent, judged against an evaluation the user provides.
argument-hint: "[evaluation] [the work to review]"
disable-model-invocation: true
user-invocable: true
---

Get a **blind** review: a fresh reviewer judges the work against the user's evaluation.

The **evaluation** is whatever the user provides to judge by: a rubric, a checklist, a set of questions, as a file or pasted text. The **work** is what they name, otherwise what this conversation just produced. The **intent** is what the work was asked to do, in the user's own words. Ask for whichever is missing.

**1. Brief the reviewer**

Dispatch one new subagent that starts with only your brief. Use the model or provider the user names, otherwise the harness default. The brief holds exactly four things:

- **The evaluation**, verbatim or by path.
- **The work**, by pointer: file paths, a diff range, a PR. Work that lives only in this conversation goes in verbatim, unedited.
- **The intent**, quoted.
- **The terms**: read-only; return what the evaluation asks for, with evidence for every judgement (a quote or `file:line`).

Everything else you know stays with you: your reasoning, your opinion of the work, its known weak spots, the result you expect.

**2. Check the review is complete**

The review is complete when every item of the evaluation has a judgement with evidence. Send the same reviewer back for any item it skipped, naming only those items. Where the reviewer cannot be resumed, brief a new one from step 1 for those items.

**3. Report**

- **The review**, as the reviewer gave it: scores, verdicts, and evidence intact.
- **Your response**, kept apart from it: for each finding, whether you agree, and your reason where you dispute it.

A re-review after changes goes to a new reviewer, briefed from step 1.

---
name: audit-taste
description: Audit a project's design doc against its principle rules. Use when an existing README.DESIGN.md has drifted into a glossary, spec, or log, or reads unclearly.
disable-model-invocation: true
user-invocable: true
---

The design doc (`README.DESIGN.md`) is a design bible: confirmed principles that govern every design decision. Audit it back into that shape without inventing taste. Restructure what the user confirmed; every change of meaning is the user's call.

The rules come from the doc's fixed preamble, kept verbatim in [`../develop-taste/TEMPLATE.md`](../develop-taste/TEMPLATE.md). [DRIFT.md](DRIFT.md) lists how docs drift from them, each as a _write this / not this_ pair.

Run every question to the user as **rounds** with the `grilling` skill: number each question, give a recommended answer, and wait. A question the user defers becomes a `Taste` issue.

## Setup

1. Read the whole design doc, and the code it references.
2. Find the issue tracker defined in `docs/agents/issue-tracker.md` (if the repo defines none, ask the user where to track them), and list its open `Taste` issues.
3. If the doc holds no extractable principles (a token spec, an art brief), stop: file any confirmed intent as `Taste` issues and recommend `develop-taste` to build the doc from scratch.

## Format pass

Covers the whole doc in one run. Walk every [DRIFT.md](DRIFT.md) pattern over every entry.

1. Present the **batch**: every change DRIFT.md marks _batch_, listed by pattern. The user approves or rejects each pattern.
2. Run **rounds** for every change DRIFT.md marks _round_, one question per entry, recommendation included.
3. File every open item as a `Taste` issue, skipping questions an open issue already asks.
4. Apply the agreed changes. When a principle is renamed or merged, update every italic reference to its title across the doc.

Finish when every DRIFT.md pattern is resolved or filed for every entry, and no reference points at a title that no longer exists.

## Quality pass

Covers one discipline per session; ask the user which, or take the first heading not yet audited. Check every principle under it:

- **Principle:** it states a relationship and its effect, as [`../develop-taste/PRINCIPLES.md`](../develop-taste/PRINCIPLES.md) defines.
- **Clarity:** a designer who never saw the explorations could apply it.
- **Positive:** it states the target quality rather than only what to avoid.
- **Coherence:** it neither duplicates nor contradicts another principle, in this discipline or another.
- **Revision over exception:** exceptions carved out of it read as one revised principle.

Every rewrite, merge, or removal is a round question with your recommended wording. Apply only what the user confirms.

Finish when every principle under the discipline passes each check or carries the user's decision.

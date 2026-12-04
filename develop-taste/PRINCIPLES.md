# Principles

A principle describes how elements relate and the effect they create: headings that dominate supporting text, generous space between groups, restrained accent color. It governs every component and screen size while preserving the intended character.

## Anatomy

Each principle states:

- **Title:** the relationship or quality it governs ("Grouped density"), never a component or screen.
- **Relationship and effect:** the design relationship or approach it guides, and what that achieves.
- **Limited to** (optional): the only cases the principle governs, present only when the user narrowed it.

> **Grouped density:** Keep related items close enough to scan together, with stronger separation between groups. Prioritise simultaneous visibility while preserving clear grouping and readable labels.

> **Compact rows:** Keep rows short enough that a full set fits on screen without scrolling.
>
> **Limited to:** data tables and lists the user scans to compare entries.

## What the doc holds

Before every save, check the design doc holds only:

- the fixed preamble from [TEMPLATE.md](TEMPLATE.md)
- one heading per discipline
- confirmed principles, in the anatomy above

Everything else has another home: values in the code, open questions in `Taste` issues, demos and exploration artifacts nowhere. Component inventories and decision history belong to the code and its history.

## Intent here, values in code

The code defines exact values; the doc captures the intent behind them. A value can illustrate a principle, but leave the full set to the code so the doc stays current as values change.

> "Use large, bold headings that clearly dominate supporting text, such as 64px bold over 16px body."

## Positive guidance

When feedback is phrased as a contrast, explore what the distinction means to the user and write the relationships that produce the desired quality.

- **Feedback:** "Spacious, not empty."
- **Principle:** "Use space to establish clear groups and give important content prominence, keeping related elements close enough to read together."

If the intended quality is still unclear, keep exploring before documenting.

## Reach

A principle is universal: it governs every screen and component. A comparison tests it on one representative screen, so at confirmation ask the user whether it holds everywhere or only within a limit. Record **Limited to:** only when the user names a limit.

**Limited to:** narrows what the principle governs. Where the principle currently appears is a fact about the code, and stays out of the doc.

## Self-contained

The design doc carries the reasoning and distinctions needed to apply each principle. A principle may point to the source file that implements it, such as the global stylesheet, but must read fully without opening that file.

## Confirming

Before saving, show the proposed wording and its reach (universal, or the named limit), covering only qualities the user chose between in a narrow round. When feedback supports visually different interpretations, compare them before asking the user to choose.

## Revising

When feedback conflicts with a principle, decide with the user whether its wording, limit, or intended effect should change. Prefer revising, merging, or removing the principle over adding an exception.

# Drift

How design docs drift from principles. Each pattern pairs the target (**Write**) with what drift looks like (**Not**), and says how the change is agreed:

- _batch_: no interpretation needed; approved per pattern in one batch.
- _round_: needs the user's intent; one round question per entry.

## Preamble — batch

**Write:** the fixed preamble from [`../develop-taste/TEMPLATE.md`](../develop-taste/TEMPLATE.md), verbatim, at the top.

**Not:** "The authoritative record of this project's design taste." or no preamble.

## Discipline headings — batch

**Write:** one heading per discipline from [`../develop-taste/DISCIPLINES.md`](../develop-taste/DISCIPLINES.md), each principle under the discipline it governs.

**Not:** "## Direction", "## Inputs", "## Awards", or colourway rules under "## Hero".

## Decision history — batch

**Write:** the principle as it stands now.

**Not:** "**Rejected:** Pitch black, a lifted charcoal page (too bright)…", "It replaces the earlier in-page `DisplayTitle`…", "Source: Round 3".

## Demos and references — batch

**Write:** a principle that reads fully on its own, optionally pointing at the source file that implements it.

**Not:** "Compared in the [marker hand prototype](apps/coaching/prototypes/…)", `/dev/` routes, screenshot lists, reference images.

## Value tables — batch

**Write:** intent, with at most one value that illustrates the relationship ("such as 64px bold over 16px body").

**Not:** "| `primary` | `oklch(0.650 0.238 17.9)` |", "The current values are a 2px border, a 6px radius and a 3px shadow."

## Open items — batch, filed as issues

**Write:** a `Taste` issue per open question.

**Not:** "## Unresolved", "## Open explorations", "UNCONFIRMED\*: Probably…", "Set by the agent, to confirm", "**Serif (provisional):** … a placeholder".

## Scope as provenance — round

Ask: is this a limit the user chose, or where the principle was tested or used?

**Write:** no reach line (universal), or "**Limited to:** data tables and lists the user scans to compare entries."

**Not:** "_Scope:_ tested on a résumé page on light paper.", "Applies wherever transaction filters are shown, which is every page."

## Component entries — round

Ask: what relationship and effect sits behind this component?

**Write:** "**Compact rows:** Keep rows short enough that a full set fits on screen without scrolling."

**Not:** "### Ledger Block … **Rows, not cards:**", "**Edit Play** is the same form over a draft of a saved Play…"

## Implementation instructions — round

Ask: what intent does this instruction serve?

**Write:** the relationship the code realises, optionally pointing at the implementing file.

**Not:** "Use the `Text` component (`packages/ui/src/components/text.tsx`)."

## Untitled principles — round

**Write:** a title naming the relationship or quality.

**Not:** a bare bullet with no title.

## Duplicates and overlaps — round

Ask: one principle or two? Propose the merged wording.

**Write:** one principle per relationship.

**Not:** "Headline line breaks" and "Text wrapping" both balancing headings; "Dividers" and "Separators".

## Stale entries — round

Ask: does the principle still hold, given the code has moved on?

**Write:** principles that match the current direction.

**Not:** asking "where top tabs stop working" after the tab bar became native tabs.

## Removals — round

Any entry the audit would delete outright, beyond the batch patterns above. Ask what it intended before removing it.

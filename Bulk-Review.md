# Bulk Review

Bulk Review is a table for checking and fixing many episodes of **one season** at once. Unlike [[Manual Edit]]'s "Set for N Checked", each row is prefilled with **that episode's own** detected boundaries, so you only touch what's wrong.

## Open it

1. In **Results**, tick the episodes (one show/season per open).
2. Right-click → **Bulk Review N Checked Episode(s)…**.
3. One row per episode, with entry/exit for intro and recap.

## Work through it

- Each row has a **VLC preview** button, same as the single editor.
- Edit any field and the row **ticks itself**. Leaving a row alone never re-confirms it.
- Only **ticked rows** are applied when you press **OK**. Nothing is saved before that.
- The header checkbox on the row-select column, **Intro?** and **Recap?** ticks every row, or unticks all if every row is already ticked. It shows ticked / empty / partly filled.
- **Tab: → Row / ↓ Column** chooses whether Tab moves across a row or down a column. Switch to column mode to type one field for many episodes quickly.
- **↺ Revert row to detected value** (right-click a row) undoes your edits to the original detection.

## Shared tools

| Tool | What it does |
|---|---|
| **Fill Down** | Copies one column's value from the active row into every other ticked row. |
| **Offset Intro Entry / Offset Intro Exit** | (Intro only) Shifts each row's own entry or exit by a shared amount. Good for a systematic bias across a season. |
| **Set Intro Duration** | (Intro only) Sets each row's exit to its own entry plus a shared duration. |
| **Recap Starts After Intro** / **Intro Starts After Recap** | (When the window shows both) Each row's recap entry = its own intro exit + a gap (0.20 s by default), or the mirror for recap-then-intro shows. |
| **Recap Ends Before Intro** | Recap exit = intro entry − the same gap, when the intro is right and the recap was cut short. |

Rows where a result would cross the other edge of the segment are left as they were and marked red.

## Appearance

Under **Settings → Appearance → Theme & Colors** you can adjust **Reviewed-Row Dim**, **Domain Tint** and **Readability Contrast**, each with its own Restore Defaults.

## After OK

Edited boundaries become human-confirmed (violet), are scan-proof, are logged in the gold ledger and are deployed per your [[Exporting and Sidecars]] settings. With [[Family Share]], a conflict asks **Overwrite with mine** or **Keep theirs**.

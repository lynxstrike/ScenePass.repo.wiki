# Results and Manual Edits

Details: [[Manual Edit]] · [[Bulk Review]] · [[Right-Click Menus]]

The **Results** tab (named after your Operation Mode) lists intro/recap entry, exit, duration and precision. Right-click episodes for actions. Most act on the ticked episodes, or on the row you clicked if none are ticked.

## Finding held episodes

The **status box** at the top of the tab (next to the search bar) filters the table: **All, Deployed All / Intro / Recap, Hold All / Intro / Recap**. If it says *Deployed All* you only see deployed rows, so switch it to **Hold All** to find episodes waiting for review. The counts line under the search bar shows how many of each you have.

## Status

- **Deployed**: marker files are on disk and your player will skip using them.
- **Hold**: detected, waiting for your confirmation. Markers are withheld from your player.

Deployed and Hold rows are **not** told apart by colour in this table. Use the status box to switch between them. The green and blue times are only the intro and recap colours.
- **Violet name**: a human confirmed or edited every detected boundary.
- **Half violet**: one boundary confirmed, the other still open (violet + green = intro open, violet + blue = recap open).

Use the **Deployed / Hold** and **Precision** filters to narrow the list. `≤ 0.3s` is tightest. `> 1.0s` includes un-anchored detections.

## Actions

| Action | What it does |
|---|---|
| **Manual Edit…** | Set boundaries by hand, with a VLC preview per boundary. Logged to the gold ledger. |
| **Timeline** | Popup showing detected intro/recap as bars along the episode. |
| **Clear Intro / Clear Recap** | Remove detected boundaries. |
| **Confirm Held** | Accepts held results and deploys them. |
| **Mark as Held** | Demote deployed episodes back to Hold and un-deploy their markers. |
| **Confirm / Unconfirm No-Segment Episode(s)** | For episodes with neither intro nor recap: mark "nothing to deploy here". |
| **Set Intro/Recap for N Checked…** | Apply one window to every ticked episode. |
| **Bulk Review N Checked…** | Per-episode review table prefilled with each episode's own boundaries, with Fill Down, offset and duration tools. |
| **Open File Location** | Opens Explorer at the episode. |

Review windows don't block the app, and nothing is saved until you press **OK**.

## Bulk Review tips

- Only ticked rows apply on **OK**, and a row ticks itself when you edit it, so leaving a row alone never re-confirms it.
- **↺ Revert row to detected value** (row right-click) undoes edits.
- **Offset Intro Entry/Exit** and **Set Intro Duration** fix systematic drift across a season.

## No-segment episodes

An unconfirmed no-segment episode keeps its show or season from turning fully green. Confirm it in Results, or use the bulk **Confirm N No-Segment Episode(s) Here** on a show/season node.

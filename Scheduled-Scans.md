# Scheduled Scans

The Dashboard's **Scheduled Scans** card lists every scan waiting or running. Top of the list runs first. **Drag a row by its grip** to reorder.

## Row buttons

| Button | What it does |
|---|---|
| **Pause** / **Keep going** | Pause stops after the **season being scanned is saved**. **Keep going** takes it back. A paused scan moves to the top. |
| **Resume** | Carries on where it stopped, in the Operation Mode and scan type it started with. A paused Force Scan doesn't restart from zero. |
| **Edit** | Opens the Library panel with that scan's ticks loaded. Change the selection, then save. On a **running** scan, the season in progress finishes, then it continues with the new selection minus everything already done. |
| **Cancel** | Stops the scan and removes the row. On the Library panel's schedule editor, Cancel changes nothing. |
| **View report** | For a finished scan: episodes, scan time, runs and results by season. |
| **Delete** | Removes a finished or paused row. Never removes results already saved. |
| **Run now** | (Scan New row) Starts it immediately. |

## Your own scans appear here

Every Scan, Force Scan and Scan New shows up the moment it starts, marked **In progress**. Starting a scan clears your Library ticks, so change a running scan with **Edit**, not the ticks. A manual scan that finishes leaves no row.

## Add one

1. Click **+ Schedule scan**. The Library panel is handed over to this scan: your own ticks are set aside, the tree starts empty and the Scan buttons wait.
2. Tick shows, seasons or episodes.
3. Pick the scan type and detection mode ([[Operation Modes]]).
4. Click **Save scheduled scan**. Your own ticks come back.

## Scan window

**Settings → Library → Scheduler**: tick **Run scheduled scans**, choose days and a from–to time (may cross midnight, e.g. 21:00–05:00). Inside the window ScenePass starts the first waiting scan itself, one at a time. When the window closes, the scan pauses after the current season and picks up next window. **Scans you paused by hand are never started for you.**

**Warn before starting** (default on) shows a 60-second countdown before the window's first scan:

- **Start now**
- **Skip tonight** (nothing starts again until the window closes)
- **Postpone 1h** (asks again in an hour)

No answer, and it starts on its own, so an unattended night never stalls.

## Scan New on a schedule

Tick **Scan New on a schedule** (Settings → Library → Pre-made scans). A pinned row runs Scan New in its own days and hours, separate from the scan window, and recurring. Each time its hours open it scans everything not yet scanned. When they end it pauses. The row offers **Run now / Resume / Pause, Settings, Cancel, Report**.

## ScenePass closed

Tick **Launch ScenePass for scheduled scans when it is closed**. A Windows Task Scheduler task starts ScenePass minimized when the window opens (and for Scan New's hours). Options: wake the PC from sleep, don't start on battery. It closes itself when nothing is left, unless you open its window. If ScenePass is already open, that window runs the scans.

- It only runs while you're **signed in** (no password stored).
- It can launch only one ScenePass copy. Settings shows the folder it points at. **Point it here** and **Remove task** fix a wrong one.

## Priority

**Your scans first, then Monitor, then scheduled scans.**

- Starting a scan during a scheduled one asks whether to start yours **now** (the season in progress is scanned again later) or **after** that season is saved. The scheduled one resumes by itself either way.
- Monitor's auto-scan makes a scheduled scan pause first. Monitor itself waits while your own scan runs.

## Closing, shutdown and drives

- **Closing mid-scan** asks **Save & exit** or **Keep scanning**. Save & exit files the rest (the season in progress too) as a paused scan on top. The same happens on Windows shutdown or tray **Quit**.
- **If ScenePass starts with a paused scan waiting**, a notice offers **Resume now / Keep scheduled / Delete** and fades after 3 minutes.
- **Library offline**: the scan pauses at the next season boundary (**Paused (library offline)**) and continues once the drive is back.
- Unattended starts (scheduler, Monitor) never leave a dialog waiting. Errors and missing FFmpeg/fpcalc go to the log and Recent activity.
- With [[Family Share]], a season another PC is scanning shows **Waiting on** that PC.

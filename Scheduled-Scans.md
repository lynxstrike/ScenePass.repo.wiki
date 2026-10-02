# Scheduled Scans

The Dashboard's **Scheduled Scans** card lists scans waiting to continue (top first, drag a row to reorder). Your own scans appear there too while running, marked **In progress**, with Pause, Edit and Cancel.

## Scan window

Under **Settings → Library → Scheduler** choose days and a from–to time (it may cross midnight, e.g. 21:00–05:00). Inside the window ScenePass starts waiting scans one at a time. When the window closes, the scan pauses after the current season and resumes next window. Scans you paused by hand are never started for you.

**Warn before starting** (default on) shows a 60-second countdown: *Start now*, *Skip tonight*, or *Postpone 1h*. No answer and it starts on its own.

## Scheduling

- **+ Schedule scan** opens the Library panel for ticking shows, seasons or episodes. Pick scan type and mode, then **Save scheduled scan**.
- **Scan New on a schedule** (Settings → Library → Pre-made scans) adds a recurring pinned row with its own days and hours.

## ScenePass closed

Tick **Launch ScenePass for scheduled scans when it is closed** and a Windows Task Scheduler task starts ScenePass minimized when the window opens. It can wake the PC and skip battery power, and it closes itself when done. It only runs while you're signed in.

## Priority

Your scans first, then Monitor, then scheduled scans. Starting a scan during a scheduled one asks whether to start yours now or after the current season.

## Safety

- **Closing mid-scan**: *Save & exit* files the remainder as a paused scan.
- **Library offline**: the scan pauses at the next season boundary and continues when the drive returns.
- Unattended starts never leave a dialog waiting. Errors go to the log and Recent activity.

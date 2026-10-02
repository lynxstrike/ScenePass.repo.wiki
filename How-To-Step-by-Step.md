# How To: From First Install to a Monitored Library

A complete walkthrough, in order. Each step links to a reference page if you want the detail.

---

## Part 1: Install

1. Download `ScenePass-<version>-Setup.exe` from [Releases](https://github.com/lynxstrike/ScenePass.repo/releases/latest).
2. Run it. It installs for your user only, with no admin prompt. Finish the wizard and launch ScenePass. ([[Installing ScenePass]])
3. Optional: **Settings → General → Language** to switch between English and Español (ScenePass restarts).

## Part 2: Dependencies

On first run ScenePass opens **Settings → Dependencies**.

1. Click **Download** on each row: FFmpeg, Chromaprint fpcalc, VLC, Tesseract-OCR and Whisper models.
2. Optional: pick a Whisper size with the slider (`tiny.en` is the default). Larger is more accurate and slower.
3. Optional, NVIDIA card only: download the **CUDA runtime** so Whisper runs on the GPU.
4. Make sure every row shows a valid (green) status, then click **OK**.

Everything lands inside ScenePass's own `Dependencies\` folder. ([[Dependencies]])

## Part 3: Mount your library

1. In the Library panel click **+ Mount** and choose the folder that holds your TV shows (e.g. `D:\TV`). For a single show use **+ Add Show**.
2. If ScenePass finds existing sidecars, choose **load them** or **fast mount**.
3. Wait for the progress window, or click **Run in Background** and keep working (a ⏳ note appears in the status bar).
4. Mount more folders the same way. They queue.

Season and episode numbers come from the filename tag (e.g. `S01E03`), so make sure your files have one. ([[Mounting a Library]])

## Part 4: Choose what to detect

At the top, pick the **Operation Mode**: **Intro + Recap**, **Intro**, or **Recap** ([[Operation Modes]]).

Optional tuning before you scan:

- **Settings → Intro**: worker threads (more = faster, more CPU).
- **Settings → Recap**: tick extra recap languages and review the phrase table.
- **Settings → Exclusions**: add anything to skip (trailers, sync folders).
- **Settings → Library → Chapter Detection**: *Engine* (default) or *Chapters*.
- **Settings → General → Marker Deployment Options**: choose `.sp.json`, `.edl` and/or chapter files.
- **Settings → General → Hardware Acceleration**: NVDEC / Quick Sync decode.

## Part 5: Scan

1. Tick a library, show, season or episodes in the Library tree.
2. Click **🔍 Scan**. Or **✨ Scan New** to find everything not yet done, across all libraries (untick anything that should wait).
3. Watch the **Dashboard**. The live Scanning card shows the current show, steps, progress and **time left**.
4. Use **Pause** (stops after the current season), **Abort** (stops, asks first) or close ScenePass and choose **Save & exit** to resume later.
5. Use **⚡ Force Scan** only to re-detect from scratch. Your confirmed edits are never overwritten.

([[Scanning]])

## Part 6: Review the results

1. Open the **Results** tab. It is the tab named after your Operation Mode, usually **Intro + Recap**, between *Dashboard* and *Engine System Pipeline Output*.
2. Use the status box at the top (it may say **Deployed All**) to choose what you see:
   - **Deployed**: ScenePass was confident and already wrote the markers. Nothing to do.
   - **Hold**: ScenePass wasn't sure, so it withheld the markers until you decide. **Choose Hold All** to see the episodes that need your review.
   - The line under the search bar shows the counts, e.g. `Deployed [I:75, R:55] · Hold [I:187, R:169]` (I = intro, R = recap).
   - The green and blue times are just the intro and recap colours, not a status.
3. Right-click a held episode: **Manual Edit…** to adjust with a VLC preview ([[Manual Edit]]), or **Confirm Held** to accept it. Every right-click action is listed in [[Right-Click Menus]].
3. For a whole season with small drift, use [[Bulk Review]] and its Fill Down, offset and duration tools.
4. For episodes with nothing detected, **Confirm No-Segment Episode(s)** once you've checked.
5. Check the Dashboard's **Needs your review** card, and **Review first** jumps to the first held episode.
6. Use **Timeline** to see detected intro/recap bars on an episode.

Check the colours with the **Color Legend** button. ([[Results and Manual Edits]], [[Library Colors]])

## Part 7: Get markers to your player

1. Confident results are written next to your episodes automatically. Confirmed holds deploy on confirmation.
2. To write more, click **📂 Export…**. Choose scope (checked, last scan, whole library) and what (deployed, held, all, user-confirmed).
3. Install the ScenePass Kodi service add-on to get Skip Intro / Skip Recap buttons in Kodi. Other players can use the `.edl` or chapter files.

([[Exporting and Sidecars]])

## Part 8: Link shows to TheTVDB (optional)

1. **Settings → Library → TheTVDB Linking**: paste a free TMDB API key.
2. Turn on **Match shows from NFO files** and/or **search online by show name**.
3. Right-click shows for **Open TVDB Page**, **Set TVDB ID…**, **Re-check TVDB Links**, and **Check Missing Episodes**.

([[TVDB Linking and Missing Episodes]])

## Part 9: Keep it running

### Monitor

1. Click **🔔 Monitor: Off** to turn it **On**. New episodes are detected and scanned automatically.
2. **Settings → Monitor**: launch at startup, collapse to tray on close/minimize, refresh interval, deploy after scan, and media-file integrity checks.
3. With the app in the tray, right-click the icon for **Show Window**, **Refresh Now** or **Quit**.

([[Monitor and System Tray]])

### Scheduled scans

1. **Settings → Library → Scheduler**: tick **Run scheduled scans** and set days and hours (e.g. 21:00–05:00).
2. On the Dashboard click **+ Schedule scan**, tick what to scan, then **Save scheduled scan**.
3. Optional: **Scan New on a schedule**, and **Launch ScenePass for scheduled scans when it is closed** (uses Windows Task Scheduler).

([[Scheduled Scans]]: Pause, Edit, Cancel, Resume, reports)

### Health

Run **🩺 Health Scan** now and then to catch drift between files, database, sidecars and the ledger, and apply the one-click fixes. ([[Health Scan]])

### Missing-episode checks

**Settings → Monitor → Local library missing episodes**: choose how often and the grace period.

## Part 10: Extras

- **More than one PC on the same library?** Turn on [[Family Share]] on each.
- **Check scans from your phone**: **Settings → Remote** → Status page On, scan the QR code. ([[Mobile Remote]])
- **Customise the look**: **Settings → Appearance** (themes, colours). Rearrange the Dashboard with **Customize**.
- **Already have markers from another tool?** [[Sidecar Import]].
- **Automation**: the [[Command Line]].
- **Updates**: **⬆ Updates** lights up when a new version is available. ([[Application Updates]])

## Part 11: Back up and recover

- **Settings → General**: database backup/restore and settings export/import.
- If something goes wrong: **Reconstruct DB from Sidecars**, then **🏅 Reapply Gold Ledger** to restore every human decision.
- Stuck? See [[Troubleshooting]], and attach the latest log (**Settings → General → Open Current Log**) when you ask for help.

---

Read [[Before You Rely On It]] before trusting results on content you haven't reviewed.

# Right-Click Menus

ScenePass hides a lot of power in right-click menus. This page lists every action.

## Library tree (left panel)

Right-click a library, show, season or episode. Which items appear depends on what you clicked.

| Item | Shown on | What it does |
|---|---|---|
| **🔄 Refresh** | any node | Re-reads **just that show/season/episode's folder** (whatever is ticked, that show only). Files you deleted leave the tree. Quick, and doesn't rescan your whole library. |
| **📂 Open Location** | any node | Opens Windows Explorer at the folder or file. |
| **▶ Play with VLC** | episode | Plays the episode in VLC. |
| **Disable / Enable Tracking Mapping** | library | Turns tracking of that library off or on without unmounting it. |
| **🌐 Open TVDB Show / Season / Episode Page** | show, season, episode | Opens the matching thetvdb.com page. Greyed out (with a tooltip) if there's no link or no TMDB key. |
| **✏ Set TVDB ID…** | show | Enter a numeric ID or paste a thetvdb.com URL. |
| **🔍 Check Missing Episodes** | show, season | Checks the **whole show** against TMDB's list. |
| **🗑 Remove Show / Remove Season** | show, season | Stops tracking it. Never deletes files. With several ticked it says "Remove N Show(s) + N Season(s)". On a shared library you choose *Stop tracking on this PC* or *Reset results for everyone* ([[Family Share]]). |
| **✓ Confirm N No-Segment Episode(s) Here** | show, season | Bulk-confirms every "nothing found" episode underneath. |
| **🩺 Health Scan This Show / Season** | show, season | Read-only drift check scoped to that node ([[Health Scan]]). |
| **🔄 Re-check TVDB Links** | library | Re-runs matching for that library's shows. |
| **🔍 Check Missing Episodes (All Linked Shows)** | library | Checks every linked show in that library. |
| **🩺 Health Scan This Library** | library | Drift check scoped to that library. |
| **🔄 Recheck TVDB ID Links (All Libraries)** | Libraries node | Same, for everything. |

Notes:

- Refresh, Remove and Export run in the **background**. The ⏳ status-bar note brings the window back.
- Tick boxes first and the action applies to the ticked items.

## Results tab

Right-click one or more episodes. Most actions use the **ticked** episodes, or just the row you clicked if none are ticked.

| Item | What it does |
|---|---|
| **✏ Manual Edit…** | See [[Manual Edit]]. |
| **▶ Play with VLC** | Plays the episode. |
| **📊 Timeline** | Popup with intro/recap bars along the episode, times, confidence and Hold/Deployed status. Follows the episode you select. |
| **🗑 Clear Intro / Clear Recap / Clear Intro & Recap** | Removes detected boundaries for the selection so a scan can re-derive them. |
| **Confirm Held** | Accepts orange (Hold) results and deploys them. |
| **Mark as Held** | Demotes deployed episodes back to Hold and un-deploys their markers. |
| **Confirm / Unconfirm No-Segment Episode(s)** | For episodes with neither intro nor recap. |
| **Set Intro/Recap for N Checked Episode(s)…** | One identical window for every ticked episode ([[Manual Edit]]). |
| **Bulk Review N Checked Episode(s)…** | See [[Bulk Review]]. |
| **Open File Location** | Opens Explorer at the file. |

Which items appear depends on the episode's state (e.g. Confirm Held only for held episodes) and the [[Operation Modes]].

## Dashboard rows

Scheduled Scans rows have **Pause / Keep going, Edit, Cancel, Resume, View report, Delete**. See [[Scheduled Scans]].

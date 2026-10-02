# Mounting a Library

1. Click **+ Mount** and choose the folder that contains your TV show folders (e.g. `D:\TV`). To add a single show, use **+ Add Show**. It appears under **Standalone Shows**.
2. ScenePass scans for video files (`.mkv`, `.mp4`, `.avi`, `.m4v`, `.ts`, `.mov`, `.wmv`). System and recycle-bin folders are skipped.
3. If ScenePass sidecars already exist, you're asked whether to **load them** or do a **fast mount** (folder structure only).

Default behaviour is set in **Settings → General → Mounting**: *Ask each time* (default), *Always load sidecars*, or *Never load, fast mount only*.

## Rules and tips

- A folder already mounted, inside a mounted library, or containing one is refused (junctions, `subst` and mapped drives count as the same folder). No show ends up in ScenePass twice.
- Mounting shows a progress window. **Run in Background** keeps the app usable. **Cancel** adds nothing.
- Mounting another folder while one is running queues it. The ⏳ note shows how many are waiting.
- **− Unmount** removes a library from ScenePass. It never deletes files.
- **🔄 Refresh** re-reads folders and sidecars. The **˄** button refreshes one library or all.
- A library shown in **amber** was fast-mounted. Use **Refresh** to load its sidecars.
- A newly mounted library is picked up by [[Monitor and System Tray]] but never auto-scanned all at once.

## Season and episode naming

ScenePass reads the season from the **filename tag** (e.g. `S01E01`), never from folder names. Files without a tag go to an "unscanned" group. Name folders `Show Name (Country) (Year)` for best results.

Next: [[Scanning]].

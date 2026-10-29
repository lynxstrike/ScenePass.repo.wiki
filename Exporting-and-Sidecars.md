# Exporting and Sidecars

ScenePass **never modifies your video files**. It writes small marker files next to them.

| Format | Filename | Used by |
|---|---|---|
| ScenePass marker JSON | `Show S01E01.sp.json` | ScenePass, Kodi service add-on |
| MPlayer/Kodi EDL | `Show S01E01.edl` | Kodi, MPlayer, compatible players |
| FFmpeg chapters | `Show S01E01.intro.chapters.ScenePass.json` | Chapter-aware players |
| Hash cache | `Show S01E01.sp.hash.json` | ScenePass's own cache (always written) |

Choose which formats are written under **Settings → General → Marker Deployment Options**.

## Export dialog (📂 Export…)

- **Scope**: checked selection, last scan only, or whole library.
- **What**: deployed only, not deployed (held), all, or user-confirmed only. Exporting held items bypasses the safety check, and the dialog warns you.
- **Hashes**: refresh only the cache sidecars.
- **Overwrite**: rewrite cleanly instead of merging. Confirmed values are always kept.

**🗑 Delete Sidecars** removes sidecars for ticked episodes, optionally with their database entries.

## The gold ledger

`Manual_Edits\confirmed_registry.jsonl` is an append-only history of every human-confirmed or hand-edited boundary, matched by file content-hash, so it survives renames and moves.

- **Reapply Gold Ledger** (toolbar): re-applies every human decision to files currently in the library without re-scanning. This is the disaster-recovery path.
- **Import Ledger** (Settings → Library): merges a ledger from another ScenePass copy. Entries for episodes you don't have sit dormant until a matching file shows up.
- **Export Confirmations** (Settings → Library): saves every decision you made by hand to a `.spconfirm.json` file, choosing shows, seasons and episodes first. Episodes are identified by show and `SxxEyy` tag, not path, so a copy with a **different encode** can use it.
- **Import Confirmations** (Settings → Library): reads that file in another copy and shows a report first (to confirm, held, conflict, already the same, skipped, not found). Your own confirmations there are never overwritten, a value from a file whose length differs by more than 10% arrives held, and a backup is made before anything is written.

## Recovery layers

1. Restore a database backup (Settings → General).
2. **Reconstruct DB from Sidecars**.
3. **Reapply Gold Ledger**.

See also [[Health Scan]].

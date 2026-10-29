# Settings Reference

Open **⚙ Settings**. Checkboxes and most switches apply immediately. The rest save on **OK**. Hover for tooltips.

> **No setting changes what the engine detects.** Thresholds are fixed so every PC gets identical results.

| Tab | Contents |
|---|---|
| **General** | Language; hardware summary and GPU Whisper; power management (inhibit sleep); mounting behaviour; marker deployment formats; database maintenance and backup/restore; settings export/import; app updates; log level and open current log |
| **Dependencies** | Per-tool paths and downloads, see [[Dependencies]] |
| **Intro** | Worker threads, Reset Intro Engine Defaults |
| **Library** | Refresh at launch; Scheduler; Scan New schedule; Hold uncertain detections; Family Share; Import Ledger, Export / Import Confirmations; TVDB linking; A-Z view |
| **Appearance** | Theme family (Kiln, Classic, Glass, Quiet dark workbench, Fluent), Light/Dark, Library colours, Bulk Review tints, Kiln palette presets |
| **Exclusions** | A grid of patterns to leave out of the library and scans, each with an On switch, see below |
| **Monitor** | See [[Monitor and System Tray]] |
| **Remote** | See [[Mobile Remote]] |
| **Sidecar Import** | Import markers from EDL, embedded chapters or custom JSON into ScenePass sidecars |

## Hardware and power (General)

- **Video decoding is automatic**, with no options: ScenePass uses every graphics card in the PC at once (NVIDIA, Intel, AMD), each for the kinds of video it decodes correctly, and the CPU for the rest. Results are the same either way, on any PC. During a scan its video and audio tools run at low priority so the PC stays responsive.
- **GPU-accelerated Whisper**: needs the CUDA runtime ([[Dependencies]]).
- **Re-detect Hardware** refreshes the hardware summary.
- **Inhibit sleep** while scanning and/or while Monitor is on.

## Dashboard layout

Click a card title to collapse it. **Customize** lets you drag a card by its grip onto another to swap (each keeps its size) or into empty space, drag the bottom-right corner to resize, and **Hide** cards (bring them back from **Hidden cards**). **Save Dashboard Layout** keeps the arrangement, **Restore Layout** returns to it, **Reset layout** returns to the original. The Scanning card always stays on top.

## Database maintenance (General)

- **Reconstruct DB from Sidecars**: rebuild the database from `.sp.hash.json` files.
- **Reconstruct Ledger from Sidecars**: rebuild the gold ledger (old one backed up).
- **Full Reset Structural Schema Database**: wipes the DB. Sidecars and the ledger are untouched.

## Hold uncertain detections until I check them (Library)

On by default. When the engine isn't sure of an intro or recap it marks it uncertain (verify-hold, orange). **On**: its sidecars are withheld until you confirm it. **Off**: they're written right after the episode is scanned, and the episode stays orange so you can still check or correct it later. Confident detections deploy either way. A change applies to episodes saved from then on.

## Exclusions

A video is left out when its path contains a pattern, in any case (plain text, not wildcards). Starts with `tvshow-trailer`, `.sync`, `@eaDir`, `Featurettes` and `Specials`.

- **On**: untick a row to switch a pattern off without deleting it.
- **+ Add / Remove** (or the Delete key). Double-click to edit. Paste several lines to add several rows.
- **Count matches**: shows how many videos each pattern matches, so a typo (0 matches) stands out. Nothing is changed.
- The grey rows at the top (`$RECYCLE.BIN`, `Recycle Bin`) are built in: those folders are always left out and can't be switched off.

## Settings export/import

Round-trips settings to a portable JSON. Only import a file from this PC or one with matching hardware.

# Settings Reference

Open **⚙ Settings**. Checkboxes and most switches apply immediately. The rest save on **OK**. Hover for tooltips.

> **No setting changes what the engine detects.** Thresholds are fixed so every PC gets identical results.

| Tab | Contents |
|---|---|
| **General** | Language; hardware acceleration (NVDEC, Intel Quick Sync, AMD AMF, GPU Whisper); power management (inhibit sleep); mounting behaviour; marker deployment formats; database maintenance and backup/restore; settings export/import; log level and open current log; app updates |
| **Dependencies** | Per-tool paths and downloads, see [[Dependencies]] |
| **Intro** | Worker threads, Reset Intro Engine Defaults |
| **Recap** | Languages and the recap phrase (marker) table |
| **Library** | Refresh at launch; Scheduler; Scan New schedule; Chapter Detection; Auto-deploy sidecars; Family Share; Import Ledger; TVDB linking; A-Z view |
| **Appearance** | Theme family (Kiln, Classic, Glass, Quiet dark workbench, Fluent), Light/Dark, Library colours, Bulk Review tints, Kiln palette presets |
| **Exclusions** | One glob or name fragment per line to skip (defaults include `tvshow-trailer`, `.sync`, `@eaDir`, `Featurettes`, `Specials`, `$RECYCLE.BIN`) |
| **Monitor** | See [[Monitor and System Tray]] |
| **Remote** | See [[Mobile Remote]] |
| **Sidecar Import** | Import markers from EDL, embedded chapters or custom JSON into ScenePass sidecars |

## Hardware and power (General)

- **GPU (NVDEC) decode**: NVIDIA hardware video decoding.
- **Intel Quick Sync HEVC decode**, with an option to also send H.264 to Quick Sync.
- **Split concurrent H.264 recap decode across NVDEC + Quick Sync**: faster scans, off by default, needs both options enabled and both GPUs present.
- **AMD AMF decode**: unvalidated, off by default.
- **GPU-accelerated Whisper**: needs the CUDA runtime ([[Dependencies]]).
- **Re-detect Hardware** refreshes the hardware summary.
- **Inhibit sleep** while scanning and/or while Monitor is on.

## Dashboard layout

Click a card title to collapse it. **Customize** lets you drag a card by its grip onto another to swap (each keeps its size) or into empty space, drag the bottom-right corner to resize, and **Hide** cards (bring them back from **Hidden cards**). **Save Dashboard Layout** keeps the arrangement, **Restore Layout** returns to it, **Reset layout** returns to the original. The Scanning card always stays on top.

## Database maintenance (General)

- **Reconstruct DB from Sidecars**: rebuild the database from `.sp.hash.json` files.
- **Reconstruct Ledger from Sidecars**: rebuild the gold ledger (old one backed up).
- **Full Reset Structural Schema Database**: wipes the DB. Sidecars and the ledger are untouched.

## Auto-deploy sidecars

Off by default. Turning it on deploys held (low-confidence) results immediately, so unreviewed markers reach your player. They still show as verify-hold so you can correct them later.

## Settings export/import

Round-trips settings to a portable JSON. Only import a file from this PC or one with matching hardware.

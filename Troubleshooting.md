# Troubleshooting

**Scan produces no results or the log shows errors.** Almost always missing [[Dependencies]]. Open Settings → Dependencies and download or browse to FFmpeg, fpcalc, Tesseract and Whisper.

**"ScenePass is still running" on launch.** Close the existing window (check the system tray). Only one instance can hold the database.

**A scan or button asks me to wait for the library refresh.** A refresh is running, possibly in the background (look for ⏳ in the status bar). Choose **Continue** and the action starts when it finishes.

**A network drive isn't there at start-up (NAS off, away from home).** ScenePass waits at most 3 seconds for each library drive, then opens with that library marked *Drive not connected*. When the drive comes back, its colours update by themselves.

**A scan paused and says "library offline".** The library's drive disappeared. Once it's back, resume from Scheduled Scans on the Dashboard.

**A season is skipped or marked ⟳ with another PC's name.** [[Family Share]] is on and another PC is scanning it. Your scan waits and continues when it's free. Nothing is scanned twice.

**Library colours look wrong.** Click **Refresh**, or open the Color Legend ([[Library Colors]]).

**A show won't turn green though intro/recap look done.** An unconfirmed "no segments" episode is holding it back ([[Results and Manual Edits]]).

**Database and sidecars are out of sync.** Run a [[Health Scan]] (scope it if you know where). Then use **Reconstruct DB from Sidecars** or **Reapply Gold Ledger**.

**TVDB actions are greyed out.** Set a TMDB API key under Settings → Library → TheTVDB Linking. Some actions also need the show to be linked ([[TVDB Linking and Missing Episodes]]).

**Window is off-screen.** Maximize from the taskbar.

## Asking for help

Open an [issue](https://github.com/lynxstrike/ScenePass.repo/issues) and **attach the latest log** from the `logs\` folder (or **Settings → General → Open Current Log**), plus the details from **❓ Help ˅ → About ScenePass → Copy Info** (version, engine revision, build date). Set the log level to **DEBUG** in Settings for more detail.

# Installing ScenePass

## Requirements

| | |
|---|---|
| **OS** | Windows 10 / 11 (64-bit) |
| **Install type** | Per-user installer, no admin rights |
| **Disk** | The base app is small. [[Dependencies]] add up to a few GB |
| **Updates** | Built-in updater, see [[Application Updates]] |

## Steps

1. Download the latest `ScenePass-<version>-Setup.exe` from [Releases](https://github.com/lynxstrike/ScenePass.repo/releases/latest).
2. Run it and follow the steps. It installs for your account only and adds a Start-menu entry. It removes itself cleanly from *Apps & features*.
3. Launch ScenePass from the last setup page, the Start menu, or the optional desktop shortcut.
4. The first run opens **Settings → Dependencies**. Click **Download** on each row ([[Dependencies]]).
5. [[Mounting a Library]], then [[Scanning]].

## Good to know

- **Single instance.** ScenePass won't start a second copy while one is running (it protects the database). Check the system tray if you get a "still running" message.
- **Language.** English or Español under **Settings → General → Language**. ScenePass restarts in the chosen language.
- **Portable data.** Caches, logs, temp files and downloaded dependencies live inside the ScenePass folder, not your user profile.

## Player support

Today [Kodi](https://kodi.tv/) is the only player wired up, through a companion service add-on that reads ScenePass markers and shows a Skip Intro / Skip Recap button. Other players can use the `.edl` and chapter files ScenePass writes (see [[Exporting and Sidecars]]), but there is no dedicated Jellyfin, Emby or Plex bridge yet.

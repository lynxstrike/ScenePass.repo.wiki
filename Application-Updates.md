# Application Updates

ScenePass updates itself from this repository's [Releases](https://github.com/lynxstrike/ScenePass.repo/releases).

- On startup (if enabled), every 6 hours, and whenever you click **⬆ Updates**, ScenePass checks for a new release. A newer version makes the button pulse in the theme's accent colour, then stay lit with the version number.
- Click it to see release notes. Confirming downloads and stages the update.
- Installing **closes ScenePass**, applies the update and relaunches. Your database, cache, `Dependencies\`, and `Manual_Edits\` are preserved.
- If a scan is running you're asked once. **Yes** saves the scan and restarts: what's left of it, including the season in progress, waits in Scheduled Scans. **No** changes nothing and the scan carries on.
- Downloads are verified against a SHA-256 fingerprint in the manifest.

Settings: **Settings → General → Application Updates** has **Update ScenePass automatically**, **Don't update over a metered connection** and **Check for updates now**.

## Metered connections

**Don't update over a metered connection** is on by default. When Windows marks the connection as metered (a mobile hotspot, phone tethering, a data plan, roaming), ScenePass doesn't look for or download updates on its own, and tries again later. **Check for updates now** and the **⬆ Updates** button still work when you ask. If your hotspot isn't marked metered, turn on *Metered connection* for that network in Windows Settings → Network & internet.

If another PC sharing your library runs a newer engine ([[Family Share]]), you'll get a one-time notice to update.

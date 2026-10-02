# Application Updates

ScenePass updates itself from this repository's [Releases](https://github.com/lynxstrike/ScenePass.repo/releases).

- On startup (if enabled) and whenever you click **⬆ Updates**, ScenePass checks the update manifest. A newer version lights the button orange with the version number.
- Click it to see release notes. Confirming downloads and stages the update.
- Installing **closes ScenePass**, applies the update and relaunches. Your database, cache, `Dependencies\`, and `Manual_Edits\` are preserved.
- If a scan is running you're asked whether to abort it first.
- Downloads are verified against a SHA-256 fingerprint in the manifest.

Settings: **Settings → General → Application Updates** has *Check for updates on startup* and *Check for updates now*.

If another PC sharing your library runs a newer engine ([[Family Share]]), you'll get a one-time notice to update.

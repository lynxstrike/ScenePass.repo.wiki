# Monitor and System Tray

Toggle **🔔 Monitor: Off / On** to watch your libraries for new, deleted or renamed episodes and scan new ones automatically.

## Settings → Monitor

- **Launch Monitor at startup**
- **On app close**: Exit or Collapse to tray
- **On app minimize**: Collapse to tray (default) or normal
- **Auto-scan new episodes** (default on)
- **Deploy after monitor scan**
- **Check media file integrity**: flags 0-byte or corrupt files, shown in the Health tab's Library Integrity panel
- **Refresh interval**: default every 30 minutes
- **Local library missing episodes**: see [[TVDB Linking and Missing Episodes]]

## Nothing slips through

Monitor remembers what it has seen, so episodes added while ScenePass was closed are caught at next start, and a cut-short Monitor scan is picked up again. Only episodes that still need work are scanned. New episodes found during one of your own scans wait behind it. A just-mounted library is taken in as-is, not auto-scanned.

## Tray

Right-click the tray icon for **Show Window**, **Refresh Now**, **About ScenePass** or **Quit**. Double-click to restore the window. The icon appears and disappears with the Monitor toggle.

# Mobile Remote

Check on scans from your phone. In **Settings → Remote** set **Status page** to **On**. While ScenePass is open (the tray counts), it serves a page showing the current scan, Scheduled Scans and held episodes.

## Pairing

Scan the QR code (or open the pairing link) once on your phone, on the same network or over Tailscale, then **Add to Home screen**. **New pairing link** invalidates the old one.

## Controls

**Pause after this season**, **Keep going**, **Stop scan** (asks first), **Start / Resume** for a scheduled scan. Held episodes are read-only. Confirm them on the PC, where you can preview them. Nothing on the phone opens a dialog on the PC.

## Notifications

Paste an [ntfy](https://ntfy.sh) topic URL (free Android/iPhone app) to get a push when a scan finishes, pauses or stops. **Send test** checks it.

## Away from home

Install Tailscale on the PC and phone with the same account and use the pairing link that starts with `100.`.

## Security

- The page answers only your home network and Tailscale, and only with the pairing link.
- **Never forward the port on your router.**
- Each ScenePass copy running at once needs its own port (default 8765).

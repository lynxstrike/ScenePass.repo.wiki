# Family Share

Keeps several ScenePass copies that use the **same library** in step: other PCs on one network library, or several copies on one PC. Turn it on at **Settings → Library → Family Share** (off by default) on every copy that should take part.

## How it works

Everything goes through the library itself. Results stay in sidecars beside the videos, and each copy writes to its own journal in a `.scenepass` folder at the library root. Nothing has to run at the same time. A PC that was off catches up when it starts.

## What is shared

- **Edits, confirmations, clears and holds**: picked up by other copies within seconds, including ledger entries.
- **Scan results**: a season scanned on one PC isn't scanned again. While a PC scans a season it holds a claim. Others show **Waiting on** that PC, and the tree marks the season **⟳**.
- **Engine version**: a newer engine's result always wins. You get a notice if another PC runs a newer ScenePass.

## Options

- Help scan the rest of the library when your queue is empty
- Keep a backup copy of the shared folder on this PC (**Restore now** available)
- Share the scan cache through the library (about 0.15 MB per episode)
- Take turns reading the drives (**Readers per drive**, default 2; just 1 while Kodi is playing from it)
- Hide or protect the `.scenepass` folder
- **This copy appears as**: the name other copies see
- **Recent resets…** with **Undo reset**

## Removing things on a shared library

- **Remove Show**: *Stop tracking on this PC* or *Reset results for everyone*.
- **Delete Sidecars** becomes a reset for everyone.
- **Unmount** affects only this copy.

If another copy changed an episode while your edit window was open, saving asks **Overwrite with mine** or **Keep theirs**.

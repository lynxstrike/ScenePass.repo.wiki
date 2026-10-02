# Manual Edit

Use Manual Edit when detection is close but not right, or when an episode has no intro/recap detected and you want to add one.

## Edit one episode

1. Open the **Results** tab and right-click the episode → **✏ Manual Edit…**.
2. A window opens with the intro and recap start/end boundaries (entry and exit).
3. Click the **VLC preview** button beside a boundary to play from that point and check it by eye and ear.
4. Type the new time. An invalid range keeps the window open with your values so you can fix it.
5. Press **OK** to save. **Nothing is saved until you press OK.**

What happens next:

- The boundary is tagged as **human-sourced** and logged to the [gold ledger](Exporting-and-Sidecars#the-gold-ledger).
- The episode name turns **violet** in Results.
- The boundary is **scan-proof**: even Force Scan won't overwrite it. Use **Clear Intro / Clear Recap** first if you want it re-detected ([[Scanning]]).
- Markers are written to the sidecars (per [[Exporting and Sidecars]]).

The window doesn't block the app. You can open Settings, switch tabs, or tick another episode while it's open, and it has its own taskbar button. Each episode can be in only one review window at a time (opening it again brings it forward). Closing ScenePass with review windows open asks first.

With [[Family Share]] on, if another PC changed the episode while your window was open, saving asks **Overwrite with mine** or **Keep theirs**.

## Same window for many episodes

Tick the episodes, right-click → **Set Intro/Recap for N Checked Episode(s)…**. One start/end window is applied to **every** ticked episode, overwriting what each has. It's gated by the [[Operation Modes]] (Intro mode sets intros, Recap mode sets recaps).

For a window that is *roughly* right but drifts per episode, use [[Bulk Review]] instead, which keeps each episode's own detected values.

## Undo

- **Clear Intro / Clear Recap** removes the boundary.
- **Mark as Held** demotes a deployed episode to Hold.
- **Reapply Gold Ledger** restores your confirmed values after a rebuild.

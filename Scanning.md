# Scanning

Tick episodes in the Library tree (ticking a library, show or season includes everything under it), then pick an action.

| Action | When to use |
|---|---|
| **Scan** | Normal scan of the ticked selection. Skips episodes already cached. |
| **Scan New** | Everything that still needs work in the current Operation Mode, across all libraries. A list opens first so you can untick what should wait. |
| **Force Scan** | Re-fingerprints from scratch, ignoring caches and sidecars, and overwrites sidecar files. Embedded chapters are ignored, as on every scan. |
| **Force Scan (read chapters)** | The only scan that reads embedded chapters: an embedded "Intro"/"Recap" chapter mark is used directly, and the engine runs only where there is none. Chapters are wrong more often than not, so every other scan ignores them. Greyed out while [[Family Share]] is on. |

**Operation Mode** (top row): *Intro + Recap*, *Intro*, or *Recap*.

Starting a scan lists it on the Dashboard under Scheduled Scans and clears your ticks.

## How detection works

- **Intro**: audio fingerprinting (Chromaprint) compared across the whole season, cross-checked with silence and black-frame cues.
- **Recap**: tries embedded subtitles first, then Whisper speech-to-text, then OCR on burned-in cards. Phrases and languages are built in (English, Spanish, French, German, Italian, Portuguese, Dutch, Danish, Swedish, Norwegian and Finnish, always on); each episode is analysed in the language of its own default audio track.
- **Confidence tiers**: confident results deploy. Uncertain ones go on **Hold** until you confirm them ([[Results and Manual Edits]]).

No setting changes what the engine detects. Thresholds are fixed so every PC sharing a library gets identical results. Settings only change speed, scope and appearance.

## Stopping a scan

- **Pause**: stops after the season in progress is saved. The rest waits in Scheduled Scans.
- **Abort**: asks first, then stops within seconds. Saved seasons keep their results. The season in progress is never saved half-done and is picked up next time (its caches are kept).
- **Closing ScenePass** mid-scan offers **Save & exit**, which files the rest as a paused scan.

## Manual boundaries are scan-proof

Once you confirm a Hold or manually edit an intro or recap, even Force Scan won't overwrite it. To let ScenePass re-detect, use **Clear Intro / Clear Recap** first.

## Scan settings

- **Settings → Intro**: worker threads (speed vs CPU use). Recap detection uses the same number.

Recap detection has no settings, and video decoding picks the graphics card or CPU by itself.

## Gold ledger precheck

If human-confirmed boundaries exist for episodes you're about to scan, ScenePass asks whether to **Load ledger values** or **Scan fresh**. See [[Exporting and Sidecars]].

# Dependencies

Before your first scan open **Settings → Dependencies** and make sure each tool shows a valid (green) path, or click **Download**.

| Tool | Purpose |
|---|---|
| **FFmpeg** | Audio/video decoding (full GPL build, includes DTS and hardware decode) |
| **Chromaprint fpcalc** | Audio fingerprinting for intro detection |
| **VLC** | Boundary preview when confirming held episodes or editing by hand |
| **Tesseract-OCR** | Reads burned-in recap cards ("PREVIOUSLY…") |
| **Whisper models** | Transcribes spoken "Previously on…" |
| **CUDA runtime** | Optional. Runs Whisper on an NVIDIA graphics card (about 550 MB) |

## Buttons

- **Download**: fetches a known-good build into ScenePass's own `Dependencies\` folder. Nothing is installed elsewhere, there is no admin prompt, and your PATH is untouched. Fixed-version downloads are checked against a published fingerprint.
- **Update**: backs up the current install to a `.old` folder, then fetches a fresh build.
- **Delete Old**: removes leftover `.old` backups (or non-selected Whisper model sizes).
- **Browse…**: point at an existing install instead (not offered for CUDA).
- **Update All / Delete All Old**: apply to every row at once.

## Whisper

A size slider runs from `tiny.en` (default) to `medium.en`. Larger is more accurate but slower and bigger. Recap languages other than English (**Settings → Recap**) share one multilingual model that downloads the first time you tick one.

Without CUDA, Whisper runs on the processor: slower and warmer, but with the same results. Only download CUDA if the PC has an NVIDIA card.

The TMDB API key for TheTVDB linking is on the **Library** tab, see [[TVDB Linking and Missing Episodes]].

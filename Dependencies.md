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
- **Delete Old**: removes leftover `.old` backups (for Whisper: any model other than the two ScenePass uses).
- **Browse…**: point at an existing install instead (not offered for CUDA).
- **Update All / Delete All Old**: apply to every row at once.

## Whisper

Whisper uses two fixed models, the same on every PC so every PC hears the same recaps: `tiny.en` for English episodes and the multilingual `tiny` for the other recap languages (about 75 MB each). **Download** on the Whisper row fetches both; **Delete Old** removes any other model left over from an older version.

Without CUDA, Whisper runs on the processor: slower and warmer, but with the same results. Only download CUDA if the PC has an NVIDIA card.

The TMDB API key for TheTVDB linking is on the **Library** tab, see [[TVDB Linking and Missing Episodes]].

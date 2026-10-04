# Before You Rely On It

ScenePass is a personal project. The concept, design decisions and testing are the author's. **Every line of code is written by an AI coding assistant (Claude)**, directed and reviewed by the author. There is no traditional dev team and no formal QA. It is tested against a hand-graded benchmark set, not a commercial test matrix.

Detection is heuristic (audio fingerprinting, speech-to-text, OCR) and will occasionally be wrong. That's why confidence tiers exist: uncertain results sit on **Hold** until you confirm them, rather than being guessed silently.

Provided "as is", with no warranty of accuracy, merchantability or fitness for a particular purpose.

## Recommendations

- Back up your library and sidecar metadata before bulk scans or imports.
- Review Hold results before trusting them, especially on content you haven't confirmed.
- The author isn't liable for data loss, misplaced markers or downstream effects in players that consume ScenePass output.

## What ScenePass touches

- It reads your video files and writes its results as sidecar files beside them. It never alters, re-encodes or deletes video. The one action that moves video files is **Move Now** for misfiled episodes, which you start yourself.
- It runs 100% locally and installs per-user with no admin rights.
- Dependencies are downloaded into ScenePass's own folder, never your PATH.

## Licence

ScenePass is **proprietary software, all rights reserved** (© 2026 lynxstrike). It is free to download and use on your own computers. It is not open source: the source code is not published, and the program may not be redistributed, sold or modified without the author's written permission.

## Third-party components

ScenePass includes third-party components under their own licences, including Qt / PySide6 (LGPL-3.0, used unmodified as separate replaceable library files), faster-whisper, CTranslate2, ONNX Runtime, NumPy and SciPy. The full notices and licence texts are inside every download (`THIRD_PARTY_NOTICES.txt` and the `licenses` folder). Nothing in ScenePass's licence limits the rights those licences give you.

FFmpeg, Chromaprint, VLC, Tesseract and the Whisper models are not included. ScenePass downloads them from their publishers on request, and each stays under its own licence. TMDB data is used for TheTVDB linking and missing-episode checks. This product uses the TMDB API but is not endorsed or certified by TMDB.

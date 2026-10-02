# Before You Rely On It

ScenePass is a personal project. The concept, design decisions and testing are the author's. **Every line of code is written by an AI coding assistant (Claude)**, directed and reviewed by the author. There is no traditional dev team and no formal QA. It is tested against a hand-graded benchmark set, not a commercial test matrix.

Detection is heuristic (audio fingerprinting, speech-to-text, OCR) and will occasionally be wrong. That's why confidence tiers exist: uncertain results sit on **Hold** until you confirm them, rather than being guessed silently.

Provided "as is", with no warranty of accuracy, merchantability or fitness for a particular purpose.

## Recommendations

- Back up your library and sidecar metadata before bulk scans or imports.
- Review Hold results before trusting them, especially on content you haven't confirmed.
- The author isn't liable for data loss, misplaced markers or downstream effects in players that consume ScenePass output.

## What ScenePass touches

- It reads your video files and writes only sidecar files beside them. It never modifies, re-encodes or deletes video.
- It runs 100% locally and installs per-user with no admin rights.
- Dependencies are downloaded into ScenePass's own folder, never your PATH.

## Third-party components

ScenePass relies on FFmpeg, Chromaprint, VLC, Tesseract and Whisper, each under its own licence. TMDB data is used for TheTVDB linking and missing-episode checks.

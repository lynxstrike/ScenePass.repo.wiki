# Operation Modes

The **Operation Mode** buttons on the top row choose which segment types ScenePass works with:

| Mode | Detects | Results tab |
|---|---|---|
| **Intro + Recap** | Both | Both columns and actions |
| **Intro** | Intros only | Intro columns and actions |
| **Recap** | Recaps only | Recap columns and actions |

The mode affects:

- **What a scan detects.** Scan, Force Scan and Scan New all work in the current mode. *Scan New* finds episodes missing the intro or recap the mode covers.
- **Which columns and actions appear** throughout the app. The Results tab is named after the mode, and actions like **Set Intro/Recap for N Checked** only apply to the mode's segment type.
- **Resumed scans.** A paused scan resumes in the mode it started with.

Tips:

- Pick **Intro** if your shows have no recaps, since it's faster and avoids Whisper/OCR work.
- Pick **Recap** to re-check only recaps without redoing intros.
- Switching mode never deletes results. It only changes what you see and what the next scan does.

The command line has the same choice: `--mode {intro,recap,both}` ([[Command Line]]).

See also [[Scanning]] and [[Results and Manual Edits]].

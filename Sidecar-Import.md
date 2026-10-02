# Sidecar Import

Already have intro/recap markers from another tool? Import them into ScenePass instead of scanning again. Imported markers are written into ScenePass's own `.sp.hash.json` ("hash") sidecars.

Find it at **Settings → Sidecar Import**.

## Steps

1. Choose a **source-format preset**: a built-in (such as EDL or embedded chapters), or **Custom JSON**.
2. For **Custom JSON**, fill in:
   - the **format name**
   - the **file-pattern glob(s)** that find the files
   - the **sidecar suffix**
   - the **JSON dot-paths** for start and end (e.g. `intro.start`)
   - the **time unit**: seconds, milliseconds or frames (and **FPS** if frames)
3. Set the behaviour toggles:
   - **Run this import automatically before Reconstruct DB**
   - **Write ScenePass .hash sidecars**. Turn it off to pause importing without losing your format.
   - What to do with the source file afterwards: **Preserve** or **Erase**
4. Click **Import External Markers → .hash Now…** to run it immediately. This doesn't trigger an engine rescan.

## From the command line

`python scene_pass.py import-markers --library D:\TV`, see [[Command Line]].

## After importing

Load the results with **Refresh** or **Reconstruct DB from Sidecars** (Settings → General), then deploy via [[Exporting and Sidecars]].

## Don't confuse with

- **Import Ledger** (Settings → Library): merges another ScenePass's *confirmed* decisions ([[Exporting and Sidecars]]).
- **Settings Import**: restores app settings ([[Settings Reference]]).

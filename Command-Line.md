# Command Line

A headless mode for scripted or unattended work, run from the ScenePass folder with `scene_pass.py`.

```bat
python scene_pass.py scan --library D:\TV
python scene_pass.py scan --file "D:\TV\Show\Season 01\Show S01E01.mkv" --force
python scene_pass.py scan --library D:\TV --season "Season 05"
python scene_pass.py scan --library D:\TV --mode intro --no-deploy
python scene_pass.py deploy --library D:\TV --mode recap --no-edl
python scene_pass.py reconstruct-db --library D:\TV --redeploy
python scene_pass.py import-markers --library D:\TV
```

| Command | Purpose |
|---|---|
| `scan` | Detect intro/recap (needs `--library` or `--file`) |
| `deploy` | Write player files from DB data |
| `reconstruct-db` | Merge `.sp.hash.json` sidecars back into the DB |
| `import-markers` | Import external intro sidecars |

| Flag | Applies to | Effect |
|---|---|---|
| `--force` | scan | Ignore cache, re-fingerprint |
| `--no-deploy` | scan | Cache sidecars only |
| `--season SUBSTR` | scan | Only seasons whose folder name contains the text |
| `--mode {intro,recap,both}` | scan, deploy | Segment type(s) for this run |
| `--no-json` / `--no-edl` / `--no-chapters` | deploy | Skip a format |
| `--redeploy` | reconstruct-db | Also write deploy files |
| `--no-import-external` | reconstruct-db | Skip the external import step |
| `--db PATH` | all | Use a different database file |

# TVDB Linking and Missing Episodes

## Linking (Settings → Library → TheTVDB Linking)

- **TMDB API Key**: a free key from themoviedb.org. TheTVDB has no public season/episode API, so ScenePass uses TMDB, which cross-references TVDB IDs. Powers linking, missing-episode checks and "Open TVDB Page".
- **Match shows from NFO files** (off by default): reads a `tvshow.nfo` from your media manager, or a folder tag like `{tvdb-269533}` or `[tvdbid-269533]`. Works offline, no key needed.
- **Search online by show name** (off by default, needs the key): links only unambiguous matches.
- Without a key, TVDB actions stay visible but greyed out with a tooltip.

Right-click in the Library tree:

- **Open TVDB Show/Season/Episode Page**
- **Set TVDB ID…**: enter a number or paste a thetvdb.com URL
- **Re-check TVDB Links**: re-runs matching for a library (or all libraries from the Libraries node)

With matching on, shows are also matched about 3 minutes after mounting.

## Missing episodes

- **Check Missing Episodes** (show or season node): checks the whole show.
- **Check Missing Episodes (All Linked Shows)** (library node).

Results list missing `S0#E0#` entries by show.

Background checks live in **Settings → Monitor → Local library missing episodes**:

| Option | Behaviour |
|---|---|
| Check for missing episodes | On/off |
| Check every | 1 / 2 / 3 weeks, or monthly |
| Ignore episodes aired within | 7 / 14 / 21 / 30 days (still-airing shows only) |
| Include specials | Whether Season 0 counts |

TMDB attribution: this product uses the TMDB API but is not endorsed or certified by TMDB.

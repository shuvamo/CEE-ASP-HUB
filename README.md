# CEE ASP HUB

Free video lectures for CEE aspirants: Botany, Zoology, Physics and Chemistry, with one page per lecture set.

## Run or edit
1. Edit the lecture list in `tools/build.py` (the `PLAYLISTS` table).
2. To get one page per video, add `tools/videos.json`, for example:
   `{"botany-a": [{"id": "VIDEO_ID", "title": "Video title"}]}`
3. Rebuild into the repo root: `python3 tools/build.py .`

## Publish with GitHub Pages
Settings > Pages > Deploy from a branch > `main` / root.

# Bookly releases

- `updates/<version>/releasenote.json`: the release notes, summary, pictures and videos for that update. This is what the app shows.
- `updatesheet.json`: the list of releases (version, build, download link, required, size). Its notes are only a fallback if an update's `releasenote.json` can't be loaded.
- Installers (.apk, .exe) go in GitHub Releases.

New update: copy `updates/_template` to `updates/<new version>`, edit `releasenote.json`, add media, then add a new entry at the top of `updatesheet.json` with a higher `build`.

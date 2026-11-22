# How it works

Two Python programs and a browser app. No database server, no account, no cloud library. ARCHITECTURE.md in the repository is the full version of this page.

## The parts

**server.py** serves the app and the JSON API. It owns the catalog in memory, the shared playback session, settings, metadata lookups, the Discover Weekly build, and a watchdog thread that keeps everything current.

**runner.py** is the offline pipeline. It prepares the catalog from the lists on disk, runs bulk downloads, processes individual requests, and writes the status report. The server and the runner communicate through files in `state/`, not through each other.

**The frontend** is one page with four views (Listen, Playlists, Sources, Settings), written in plain JavaScript with no framework and no build step. A service worker caches the app shell; it never caches the API.

## The flow

1. Lists arrive as CSV, M3U, or XSPF and become XSPF in `lists/`. See [Sources and imports](Sources-and-imports).
2. The runner's prepare step reads every list and builds the catalog: one entry per unique track, matched by identifier or by normalized artist, title, and album.
3. Downloads run through Sockseek in tmux workers. Every candidate is probed with ffprobe and checked against the verification rule before it counts. See [Downloads and verification](Downloads-and-verification).
4. The server reads the catalog and the coverage records, and serves tracks, playback state, and audio (with range support) to paired browsers.

## The invariants worth knowing

- A song plays only if a verified file exists under the configured audio folder. Imported locations from another computer are hints, never proof.
- One playback session exists. Every device reads and writes that session; there is no per-device queue to diverge.
- Credentials and the pairing token live in the app config folder, outside the workspace and outside every export.
- Host-only operations (settings, imports, exports, process control, file opening) refuse non-local requests.
- External metadata is an enhancement, never a dependency. If MusicBrainz or ListenBrainz is down, playback and downloads continue.

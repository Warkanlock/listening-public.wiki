# Storage, settings, and moving

## Where files live

By default the workspace is `~/Music/ListeningRoom`. Override it with the `OFFLINE_MUSIC_ROOT` environment variable or by changing the folder in Settings. Lists, audio, and player playlist exports each have their own path in Settings; `state/` always stays inside the workspace.

- `lists/`: portable XSPF lists, plus optional original CSV and M3U inputs.
- `audio/`: verified audio files, plus `_requests/` and `custom/` staging.
- `playlists/`: generated M3U8 files, one per playlist, containing only verified playable songs.
- `state/`: manifest, summary, coverage, master list, download cursor, probe cache, the requests database, and logs.
- `reports/`: a human-readable status report.

Configuration and secrets do not live in the workspace. The app config, the Soulseek credentials file, the Nicotine+ sharing profile, and the pairing token live in the user's application configuration folder: `~/Library/Application Support/OfflineMusic/` on macOS, `~/.config/listening-room/` on other systems. The `LISTENING_ROOM_CONFIG` environment variable overrides that path. Credential files are written with 0600 permissions.

## The Settings tabs

- Get started: what is ready, and a jump to the next setup step.
- Sources: find list folders, watch folders, link one playlist file, import files, check for changes.
- Downloads: connect Soulseek, control the scan, inspect worker output.
- Spotify: connect or disconnect the optional adapter.
- Devices: pair browsers, name them, send announcements.
- Sharing: offer a folder back to Soulseek through Nicotine+.
- Storage: change workspace paths, export or import host settings.

## Moving to a new computer

1. On the old host, choose Export library in Settings, then Storage, and save the ZIP. It contains XSPF lists, general CSVs, and M3U8 playlists: no audio, no host paths, no credentials, no pairing token.
2. On the new host, start the app and import the ZIP in Sources.
3. To reuse settings, choose Export host settings on the old host, then Load settings JSON on the new one. Review every path before saving; the new computer's folders are its own.
4. Enter the new host's Sockseek path and Soulseek credentials. Credentials and the pairing token are never exported, by design.
5. Copy your music directory separately if you want to keep the downloaded library. The export contains no audio on purpose, so it stays small enough to hand to someone as a list of music.

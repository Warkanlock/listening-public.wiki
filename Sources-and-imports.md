# Sources and imports

Import owned audio through host setup. Use **Settings → Sources** to add playlists. The server reads files from paths it can access.

- **Owned music.** [Run host setup](https://github.com/Warkanlock/listening-public/blob/main/docs/private-install.md#add-your-music-and-claim-the-room) and choose the folder that holds your music. In Docker, mount the source folder before setup. To watch an existing folder after setup, [provide a playlist in its Playlists subfolder](https://github.com/Warkanlock/listening-public/blob/main/docs/private-install.md#import-a-collection-of-existing-audio). An imported copy remains available after you disconnect the import mount.
- **Portable playlists.** Import CSV, M3U, M3U8, XSPF, or a Listening library ZIP. Playlist entries can appear before the room has a verified copy of the recording.
- **Linked playlists.** Link a playlist file on the server if you want Listening to check it for changes. Editing the file changes the same playlist. A one-time file import stays as it was at import time.
- **Spotify.** Import your account export locally, or connect the optional [Spotify adapter](Spotify-adapter) to sync eligible lists.
- **Bandcamp.** Download your purchase, then open **Extensions → Bandcamp** as the room owner. Drop the album ZIP or choose its extracted folder and select **Import to Owned music**. The room can keep running while Listening verifies and adds the audio. [Import Bandcamp purchases](https://github.com/Warkanlock/listening-public/blob/main/docs/onboarding-walkthrough.md#browse-and-import-bandcamp-purchases)

Read [Music storage and playback](https://github.com/Warkanlock/listening-public/blob/main/docs/music-storage-and-playback.md) for import and storage behavior, or the [portable library format](Portable-library-format) for list fields. To move original audio and catalog data together, use a collection snapshot. [Storage, settings, and moving](Storage,-settings,-and-moving)

# Spotify adapter

Spotify is an optional adapter. Listening Room works fully without it, from CSV, M3U, and XSPF sources. The adapter exists for one job: mirroring a Spotify account's saved music into the same local catalog, read-only.

## What it does

Connect a personal Spotify app in Settings, then Spotify. The connection uses OAuth with PKCE and asks only for read access: saved tracks, private and collaborative playlists, and basic profile identity. No Spotify password and no client secret are stored. Access and refresh tokens live in the host's private application configuration folder, outside the repository and outside exports.

The first sync mirrors liked tracks and playlists you own or collaborate on into `spotify_*.csv` files in the lists folder. The list watcher converts them to XSPF, and the catalog treats them like any other list. Later checks run every 15 minutes, with a Sync now action for an immediate pass. Playlist snapshot IDs and the liked-song head let the sync skip unchanged lists; a full liked-song check runs daily to catch removals. New additions normally appear within 15 minutes.

If Spotify returns an empty or incomplete playlist page, the sync reports an error and keeps the last linked playlists for the next retry. It never replaces your library with a partial read.

Disconnecting removes the tokens and keeps the local lists.

## What it cannot do

- Followed playlists owned by other people are out of reach of Spotify's playlist API for this use. Export those as CSV, M3U, or XSPF and link them in Sources instead.
- Spotify development mode requires the app owner to have Premium and each user to be allowlisted. Every person running their own copy creates their own Spotify app and enters their own Client ID.
- The mirror writes CSV as an input format only. The catalog never talks to Spotify directly, so turning the adapter off changes nothing else in the system.

The CSV dialect Spotify exports is also accepted by the plain CSV importer, with no account connected. The accepted columns are listed in [Portable library format](Portable-library-format).

# Spotify adapter

Listening can import portable playlists or mirror your Spotify Liked Songs and playlists you own or collaborate on. For a local transfer, export your Spotify account data and convert it using `listening spotify convert`. Import the resulting ZIP from **Settings → Sources**.

To sync directly, connect your own Spotify developer app in **Settings → Spotify**. Use the Redirect URI shown there. The connection uses OAuth with PKCE and stores tokens in the server's private application folder.

Older read-only connections can still sync eligible playlists. To create private playlists or edit eligible lists and Liked Songs in Listening, reconnect and grant the requested write permissions. Use **Manage playlists** to choose the list to edit. Unlinking preserves the last local copy and pauses sync for that playlist.

Follow [Spotify setup and playlist management](https://github.com/Warkanlock/listening-public/blob/main/docs/operations.md#spotify-adapter-optional) for the current connection steps and write-permission requirements.

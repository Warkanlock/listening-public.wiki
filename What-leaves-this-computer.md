# What leaves this computer

Listening stores your library, accounts, and configuration on your server. External requests depend on the features you use.

| Feature | Data or connection |
| --- | --- |
| Recording metadata and discovery | MusicBrainz and ListenBrainz receive recording or artist requests. LRCLIB receives track details for lyric lookups. |
| Catalogs and artwork | External catalogs receive the search or browse requests you choose. Artwork can load from the URLs included in imported metadata. |
| Spotify | After you connect an account, Listening makes authorized requests to sync and edit eligible lists. |
| Radio | External stations and saved YouTube mixes connect to their providers. Library Radio streams from your room. |
| Extensions | Search extensions receive recording details. Each extension may contact its configured sources. A sharing extension can serve files from the selected folder. |
| Fediverse | When you choose to publish a playlist, the command sends the title, track count, and public page link to the Mastodon instance you configured. |

Keep pairing links, credentials, and private backup data off public sites. See [Operations](https://github.com/Warkanlock/listening-public/blob/main/docs/operations.md#what-leaves-this-computer) for the current provider list and [Download plugins](Download-plugins) for what the worker receives.

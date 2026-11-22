# What leaves this computer

Which destinations your room contacts depends on the features and plugins you enable. Built-in features can contact the following destinations.

- MusicBrainz, for search, recording metadata, and Song DNA. Requests are rate-limited to roughly one per second, cached locally (searches for a day, recording metadata for 30 days), and sent with a `ListeningRoom/1.2` user agent.
- ListenBrainz, for Deep Dive artist radio, once per weekly build.
- LRCLIB, for song lyrics, when you open a song's information. The lookup sends the track name, artist, album, and duration; answers, including "no lyrics found", are cached locally for 30 days. No account or key.
- Soulseek, through Sockseek, and through Nicotine+ if you enable sharing. This is the network you download from. Searches send song queries to peers. Enabling Nicotine+ makes your chosen share folder available to other Soulseek users.
- Artwork image hosts, in the browser only, to display album covers whose URLs arrived with imported lists or the Spotify mirror.
- The Spotify Web API, only after you connect the adapter in Settings, to read your saved tracks, playlists, and basic profile details.

## Download plugins

When the host installs or updates a plugin, it retrieves the worker image from the registry named in the signed catalog. If the host is configured with a remote catalog, it also contacts the catalog publisher.

When you choose **Find copy**, the search plugin receives the recording details. Sockseek sends the artist and title as a search query. The example catalog plugin reads the recording list from your configured catalog URL, matches the artist and title locally, and requests the selected audio file from that server. Other plugins can contact their own sources and use the credentials you configure for them. [Download plugins](Download-plugins)

# Playback and devices

## One shared queue

Every paired device controls the same session: the same queue, the same position, the same play state. Play, pause, seek, next, previous, shuffle, enqueue, and jump all apply to that one session, and devices poll the server about every two seconds to stay in sync. The server saves the current song, position, and full queue in its private configuration folder, so a restart resumes the session.

The queue supports drag to reorder, plus move, remove, and Play next from each song's menu. Open file plays a verified song in the host computer's default desktop player instead of the browser.

Press `?` for shortcuts: Space toggles playback, Ctrl or Cmd+K focuses search, the left and right arrows skip tracks, and Q toggles the queue.

## Open artist and album profiles from Now Playing

Use Listening 1.5.7 or later and open a song from your room.

### Mac

1. Click the song title in the bottom player to open **Now playing**.
2. Click the artist name to open the artist profile, or click the album title to open the track list.

### Android

1. Tap **Playing** in the bottom navigation.
2. Tap **More playback options** (the three-dot button).
3. Tap **Artist** for the artist profile or **Album track list** for the album.

The album option appears when Listening has an album title for the song.

## Retry MusicBrainz

When a profile says MusicBrainz is temporarily unavailable, select **Retry MusicBrainz** in the profile. Listening shows any library matches it finds while MusicBrainz is unavailable.

If the whole profile fails to load, select **Try again**. If the problem persists, wait a moment before retrying. You can still play songs already available in your library.

## Pairing a device

The computer running the server is the host. Settings, imports, process controls, exports, and file operations can only be changed from the host; those endpoints refuse non-local requests.

Copy the paired local-network link from Settings to another device on the same network. The link carries a pairing token, which the server exchanges for an HttpOnly cookie. After that exchange the browser uses its cookie. The token stays valid while it is in the host config, so treat the link itself as access to your library.

Paired devices can browse, search, request songs, and control playback. Settings shows the devices seen in the last 45 seconds. A browser may require one tap on Play before it allows audio to start.

If a device shows "Open this app using the paired link", open the exact link from Settings once in that device and browser so it can set its cookie.

## Announcements

From the host, Settings, then Devices, then Send an announcement sends a short message (1 to 280 characters) to all paired browsers or to one connected device. The browser shows an in-app alert, and the envelope in the top bar opens the recent-messages inbox. The server keeps the latest 50 messages for up to 24 hours, in memory only; a restart clears them.

Announcements appear while the Listening Room page is open. They do not use browser or OS notification permission. Sending to one device routes the message to that browser's inbox; it is not private messaging, so do not send secrets.

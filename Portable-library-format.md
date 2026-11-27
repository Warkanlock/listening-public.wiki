# Portable library format

The how-to companion to [SPEC.md](https://github.com/Warkanlock/listening-public/blob/main/SPEC.md), the normative specification in the repository.

## The principle

Listening is vendor-agnostic. Anything that can describe songs with the fields below can feed it, and everything in it can leave again in open formats. A source reduces to one track shape: title and artist (required), plus album, duration, identifier, ISRC, artwork, and location (all optional). A source is accepted when at least one track has both a title and an artist. Tracks missing one of the two keep their place and are flagged as metadata issues, never dropped silently.

Getting audio is the one place the system is not symmetric today, and that
is worth stating plainly. Lists and exports are vendor-agnostic, as above.
Finding a copy of a song has exactly one download adapter: Soulseek,
reached through the Sockseek CLI. Verification, not the network, is the
invariant every adapter must satisfy: a file counts only when it passes
the same checks, whichever network it came from.

## CSV criteria

- A header row is required. Header matching ignores case, spaces, and punctuation.
- Title column, any of: Track Name, Title, Song, Song Title, Name.
- Artist column, any of: Artist Name(s), Artist, Artists, Performer, Creator.
- Album (optional): Album Name or Album.
- Duration (optional): Track Duration (ms), Duration (ms), or Duration ms for milliseconds; Duration, Length, or Seconds for seconds.
- Identifier (optional): Track URI, URI, Identifier, or MusicBrainz ID. Any stable URI works.
- ISRC (optional): ISRC. Artwork (optional): Album Image URL, Image, or Artwork. Location (optional): Location, File, or Path.

The minimal useful CSV is two columns:

Title,Artist
Blue in Green,Miles Davis

## M3U and M3U8

Each entry needs Artist - Title, in its #EXTINF line or in the file name. The following path or URL becomes the track's location hint. #EXTINF durations, in seconds, are kept when present.

## XSPF

XSPF version 1, standard namespace, at least one track with title and creator. Documents with DOCTYPE or ENTITY declarations are rejected. Field mapping is in SPEC.md.

## Bringing information in

1. Import files in the app (Sources): CSV, M3U/M3U8, XSPF, or an export ZIP from another Listening installation.
2. Drop files into the lists folder, or any watched folder.
3. Link a playlist file that changes over time; each edit updates the same library copy.
4. Connect the optional Spotify adapter, which mirrors playlists into a CSV that the watcher converts.

## Taking information out

1. Export library: a portable ZIP with bundle.json, lists as XSPF, CSVs (one per list), and generated M3U8 playlists. No host paths, no credentials, no pairing tokens.
2. The generated M3U8 files work in other local players (copy the audio alongside them).
3. The XSPF files in the lists folder are the portable form themselves and can be copied or versioned.

Matching is by identifier when present, otherwise by a normalized artist, title, and album tuple, so an export reimported on another machine preserves catalog indexes, downloaded matches, and requests.

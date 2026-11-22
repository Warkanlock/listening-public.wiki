# Discover Weekly and Song DNA

## Discover Weekly

Discover Weekly is a weekly set of up to 12 songs you do not already have. It is seeded from your own saved artists: the build asks ListenBrainz for artist radio based on those artists, checks candidates against MusicBrainz, and excludes anything already in your catalog. Each card says which saved artist it came from. Card artwork is a noise-gradient portrait generated locally in your browser.

It is metadata only. A Discover Weekly song is a name, an artist, and artwork, not a file. Nothing downloads until you request a copy of that song yourself, and the copy then goes through the same verification as everything else: see [Downloads and verification](Downloads-and-verification).

The build runs once a week and makes one ListenBrainz request per build. If the metadata services are unreachable, Discover Weekly is empty for that week and the rest of the room is unaffected.

## Song DNA

Song DNA shows documented relationships for a recording: samples, remixes, and mash-ups, taken from MusicBrainz relationship data. Each entry links out to MusicBrainz and to a WhoSampled search. Listening Room reads MusicBrainz only; it does not scrape WhoSampled.

MusicBrainz requests are rate-limited to roughly one per second and cached on the host: searches for a day, recording metadata for 30 days.

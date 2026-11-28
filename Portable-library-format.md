# Portable library format

Listening accepts playlist files as references to recordings. The [library format specification](https://github.com/Warkanlock/listening-public/blob/main/SPEC.md) defines the supported fields, matching rules, and exports.

## CSV criteria

Start with a title and an artist. Give each column a header. The [CSV specification](https://github.com/Warkanlock/listening-public/blob/main/SPEC.md#csv) lists the accepted column names and optional fields.

```csv
Title,Artist
Blue in Green,Miles Davis
```

## M3U and M3U8

The importer reads the recording information in the playlist entry or filename. The referenced path or URL is a location hint. See the [M3U specification](https://github.com/Warkanlock/listening-public/blob/main/SPEC.md#m3u-and-m3u8).

## XSPF

Listening uses XSPF 1 for portable playlists. See the [XSPF field mapping](https://github.com/Warkanlock/listening-public/blob/main/SPEC.md#xspf).

## Bringing information in

Use [Sources and imports](Sources-and-imports) to import a list, watch a folder, or link a playlist file. Imported location hints do not make a recording playable. Listening checks the audio separately.

## Taking information out

Use **Export library** under **Settings → Storage** for playlists and metadata. Use a collection snapshot to move original audio and catalog data together. [Storage, settings, and moving](Storage,-settings,-and-moving)

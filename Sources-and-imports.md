# Sources and imports

Every source ends up as an XSPF list in the workspace `lists/` folder, and from there in the catalog. The format rules for each file type are in [Portable library format](Portable-library-format) and, normatively, in SPEC.md in the repository.

## The four routes in

**Import files.** In Sources, pick files with the file picker or drag them in. The picker checks file type and size before sending, lets you review and remove the selection, shows per-file progress, and reports partial failures file by file. The server validates everything again on arrival; the browser checks are a convenience, not the authority.

**Watched folders.** Sources suggests likely playlist folders under Downloads, Music, Documents, and Desktop on the server computer. It reads file headers locally to recognize list files, and it skips the workspace itself. Nothing is imported until you choose Watch folder. You can watch up to 20 folders. Listening Room copies matching lists into `lists/` as XSPF, checks watched folders for changes, and leaves your original files untouched. Names from different folders stay distinct even when the filenames match. Stopping a watch keeps the copies already in your library.

**A linked playlist.** For one playlist file that changes over time, use Sources, then Linked playlists, and enter its path on the server computer. Listening Room imports it and remembers the path; the next edit to that file updates the same XSPF copy and the same catalog entries. Unlinking, or the file disappearing, leaves the last imported copy in place. A one-time browser import has no ongoing access to its original file.

**An export ZIP from another Listening Room.** Import it in Sources. It restores the XSPF playlists without the old computer's paths. Moving house is covered in [Storage, settings, and moving](Storage-settings-and-moving).

## What happens to a list after import

Each unique track gets a stable catalog number. Duplicates across playlists collapse into one catalog entry, matched by identifier when present and otherwise by normalized artist, title, and album. Playlist order and repeated entries are preserved. Tracks that arrive without a title or an artist keep their place and appear as metadata issues until repaired; the original input file stays available.

## Upgrading from the old CSV layout

On the first launch after upgrading, Listening Room creates `lists/` and writes XSPF copies of the CSVs in the previously configured CSV directory. Originals remain in place, and catalog numbers and verified matches carry over because track identifiers do not change.

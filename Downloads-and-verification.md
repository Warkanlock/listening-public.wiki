# Downloads and verification

Listening’s download workers search for missing recordings and retrieve candidates for verification. Room owners can select a search engine and a compatible download engine in **Settings → Extensions**. For supported sources, setup, and the plugin repository, see [Download plugins](Download-plugins).

## What counts as verified

A download counts only when `ffprobe` confirms all of these:

- The file is real audio.
- Its bitrate is at least 192 kbps.
- Its duration is within 5.5 seconds of the expected duration.
- Its title tag matches the expected title.

Anything else is rejected and never played. Rejections are recorded per track in `state/coverage.csv` with the reason, and summarized in the status report under `reports/`. Track states in the app (ready, queued, searching, waiting for space, planned, not found, needs review) come from the same records.

## Bulk mode

Bulk works through the whole catalog in resumable batches. A cursor in `state/` records where it stopped, so an interrupted run resumes instead of starting over. Requests run first when both are active; bulk resumes after them.

Bulk keeps a hard 20 GiB free-space reserve, checked before and during every batch. When free space approaches the reserve, bulk pauses itself and the activity bar says so. Downloading cannot fill the disk.

## Requests mode

Requests are for individual songs: a missing track you pick in the library, or a custom request by artist and title for a song that is in no playlist. The progress strip opens an activity view with ready, missing, and rejected counts, recent song events, and failure details.

A failed search offers Retry search with an editable search phrase. The retry broadens the search on purpose instead of repeating the strict one. A missing-song search also tries simpler queries when the exact artist and title returns nothing, and Find copies shown in the library retries up to 50 visible songs at once.

## Reading download activity

The Downloads tab in Settings shows whether the bulk and request processes are running and their latest output. The activity view parses the worker logs into per-song events (searching, downloading, succeeded, failed), so you can see what happened to a specific track without reading raw logs.

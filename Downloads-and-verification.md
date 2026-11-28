# Downloads and verification

Use **Find copy** for a missing recording. An owner chooses the search and download sources in **Settings → Extensions**. Search finds candidates and a compatible download source retrieves the selected file. [Download plugins](Download-plugins)

## What counts as verified

For a downloaded recording, Listening checks the requested format and uses `ffprobe` to confirm real audio, at least 192 kbps, duration within 5.5 seconds of the expected duration, and a matching title tag. Rejected files stay out of playback. **Requests** and **Recent downloads** show which recordings are ready.

## Bulk mode

Start bulk work from **Jobs**. Listening saves progress and pauses downloads when free space approaches its 20 GiB reserve.

## Requests mode

Use **Find copy** from the library or add a request by artist and title. Use **Review copies** to choose a candidate. To remove the request from automatic searching, choose **Stop searching**. Listening marks it **Unavailable** and retains the request. Choose **Retry now** to search again.

See [Find copy states](https://github.com/Warkanlock/listening-public/blob/main/docs/request-states.md) for the current statuses and actions.

## Choose MP3 for a song

Choose **MP3 only** or **MP3 or AAC (prefer MP3)** in the format picker before searching. The selection applies to that request. To change an existing request, choose **Change format**.

## Try MP3 after a lossless search

When a lossless request shows **No copy found**, use **Try MP3** to search for an MP3 copy of the same recording. On web and Mac, look in **Requests → Recent requests**. On Android, open the missing song's details. The retry applies to that request. [How plugins handle Try MP3](Download-plugins#how-plugins-handle-try-mp3)

## Reading download activity

Use **Jobs** to check background work. Open **Download activity** to see recent transfers and failures. **Requests** lists the next action for each missing song.

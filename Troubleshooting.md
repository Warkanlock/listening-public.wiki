# Troubleshooting

**Settings says a dependency is missing.** The Downloads tab shows a live checklist for tmux, ffprobe, Sockseek, and Nicotine+. Downloads report ready only when credentials exist, the Sockseek binary is present and executable, and both tmux and ffprobe are found.

**Nothing is downloading.** Open Settings, then Downloads. It shows whether the bulk and request processes are running, and their latest output. Bulk also pauses itself when free space approaches the 20 GiB reserve, and the activity bar says so when it does.

**A song will not play.** Only verified files can play. Look the track up in `state/coverage.csv` for the exact rejection reason; bitrate, duration, and title mismatch are the usual ones. Or use Retry search on the failed request, which broadens the search instead of repeating it.

**A familiar song is missing.** Search the library and use Find copy on its row, or Find copies shown to retry up to 50 visible missing songs. Transfers that exhaust Sockseek's memory, file handles, or connections show as retryable errors rather than "not found".

**An artist or album profile says MusicBrainz is temporarily unavailable.** Select **Retry MusicBrainz** in the open profile. See [Retry MusicBrainz](Playback-and-devices#retry-musicbrainz).

**A paired device gets "Open this app using the paired link".** Open the exact link from Settings once, on that device and in that browser, so it can set its pairing cookie.

**Downloads seem stuck after a crash.** Restart the server. On startup and in its watchdog loop it re-syncs changed lists, returns interrupted requests to the queue, and resumes bulk from the saved cursor instead of starting over.

**Two Soulseek clients fight over one login.** Expected behavior: one login allows one connection. Keep the searching account and the sharing account different, as described in [Sharing back to Soulseek](Sharing-back-to-Soulseek).

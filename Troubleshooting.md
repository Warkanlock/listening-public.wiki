# Troubleshooting

| Symptom | Where to check |
| --- | --- |
| The browser cannot reach the room | Start with the localhost URL on the server. On another device, check the room's private address and network. [Private installation](https://github.com/Warkanlock/listening-public/blob/main/docs/private-install.md#choose-how-devices-reach-the-room) |
| Pairing expired | Open a fresh invitation from **Settings → Devices** in the browser or app you want to pair. Treat the invitation as private. |
| Nothing is downloading | Check the selected search and download sources under **Extensions**. In **Jobs**, check whether the request is waiting, paused, or retrying. [Find copy states](https://github.com/Warkanlock/listening-public/blob/main/docs/request-states.md) |
| A copy will not play | Check its verification result in **Requests**. Rejected files do not become playable. [Downloads and verification](Downloads-and-verification) |
| The room has a storage or setup problem | Run `listening doctor` on the host. To check the SQLite collection, add `--check-database`. [Operations](https://github.com/Warkanlock/listening-public/blob/main/docs/operations.md#troubleshooting) |
| No Android update appears | Check the signed APK and release notes. A 2.x preview needs a direct APK install to move to 1.0.0 once it is published. [Android releases](https://github.com/Warkanlock/listening-public/blob/main/docs/client-releases.md#verify-an-android-update) |

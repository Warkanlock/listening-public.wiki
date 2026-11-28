# How it works

A server you control stores your music and gives your devices a shared place to play it. A portable collection stores original audio and its catalog in SQLite. Older file-backed rooms continue to use the same playback interface.

- **Server.** `backend/server.py` serves JSON, audio, and the built React web app. It checks owner accounts, household accounts, and paired device permissions.
- **Background work.** `backend/runner.py` runs catalog and acquisition work. The supervisor manages worker processes. The job queue retains pending work across restarts.
- **Extensions.** A host manager verifies a signed catalog and runs optional extensions in Docker. A search returns candidate identifiers. A compatible fetcher places the audio in staging. Listening verifies the audio before adding a playable copy.
- **Clients.** The web and native clients use the room API. The shared queue supports listening together. Radio and household playback can run separately. Offline saves keep selected audio on the device.

Read the [architecture overview](https://github.com/Warkanlock/listening-public/blob/main/ARCHITECTURE.md) for the code map and the [architecture decision records](https://github.com/Warkanlock/listening-public/blob/main/adrs/README.md) for design history.

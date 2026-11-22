# Security model and production readiness

## The operating boundary

Listening Room is built for a trusted local network: your home, your devices, people you would hand the Wi-Fi password to. Inside that boundary it still separates two kinds of access:

- The host computer can change settings, import and export, control worker processes, and open files. Those endpoints check that the request is local and refuse anything else.
- Paired devices can browse, search, request songs, and control playback. Pairing exchanges a token in a link for an HttpOnly cookie. The token stays valid while it is in the host config, so the paired link itself is a credential; share it the way you would share a key.

Traffic on the LAN is plain HTTP. That is a stated tradeoff of the current design, not an oversight, and it is the main reason the boundary is the trusted network.

## What must change before anything wider

PRODUCTION_READINESS.md in the repository holds the gates. In order:

1. Safe access on a real network (P0): an HTTPS deployment path, explicit host validation against DNS rebinding, and expiring or revocable device credentials, with tests for cross-origin and unauthorized requests.
2. Import without silent data loss (P0): stage and validate a whole import before committing it, surface filename conflicts, keep a recoverable prior version, and commit the bundle atomically.
3. Repeatable installation and updates (P1): a packaged release, a dependency preflight, pinned or verified external binaries, and defined upgrade and rollback steps.
4. Automated product and accessibility checks (P1): a small browser test suite for the core flows, and a WCAG 2.2 AA pass over the interface.
5. Operational visibility (P1): a health endpoint and a diagnostic export that strips tokens, passwords, outside paths, and listening history by default.

Until the two P0 gates are done, do not expose the server port to the public internet.

# Security and private installation

Listening is designed for a network you control. The standard Compose file binds to localhost and requires owner sign-in. To connect other devices, give the room a reachable private address. Use a trusted HTTPS origin for administration away from localhost.

- The owner manages the room, sources, extensions, and device access.
- A household member has a named account and their own listening profile.
- A paired device gets access to room features within its permissions. Treat invitations and device credentials as private.

The extension manager checks a catalog signature against the publisher key you configure and runs digest-pinned images. Choose a publisher you trust and share only a folder you intend to make available.

Use [Private installation](https://github.com/Warkanlock/listening-public/blob/main/docs/private-install.md) for network, account, and streaming key setup. Use the [private reporting instructions](https://github.com/Warkanlock/listening-public/blob/main/SECURITY.md) to report a vulnerability. The [public release runbook](https://github.com/Warkanlock/listening-public/blob/main/docs/public-release.md) covers checks for the project release.

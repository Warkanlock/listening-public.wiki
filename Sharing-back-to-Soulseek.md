# Sharing back to Soulseek

Downloading and sharing are separate mechanisms. Sockseek 3.x does not upload files, so Listening Room shares through Nicotine+ instead.

## Setup

1. Install Nicotine+.
2. Pick a folder to share.
3. In Settings, then Sharing, enter a separate sharing account.
4. Listening Room runs an isolated headless Nicotine+ profile for that folder only. Settings reports whether it is running.

## Why a second account

Soulseek allows one connection per login. The searching account belongs to Sockseek; if Nicotine+ used the same login, the two clients would fight over it and disconnect each other. The sharing profile is isolated and uses its own account, so searching and sharing never collide.

The shared folder is the only thing the profile offers. Nothing else in your library is visible to the network unless it sits in that folder.

Only share files you have the right to distribute.

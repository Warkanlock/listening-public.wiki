# Storage, settings, and moving

New rooms store the catalog, playlists, and original audio in `collection.sqlite3`. The application folder holds host configuration, credentials, device data, and logs. The default Compose setup maps these two kinds of data to separate persistent storage.

Choose the backup that matches what you want to move.

| Goal | Use |
| --- | --- |
| Move the catalog and original audio | [Collection snapshot and restore](https://github.com/Warkanlock/listening-public/blob/main/docs/operations.md#preserve-or-move-a-collection) |
| Move playlists to another player or room | **Export library** under **Settings → Storage**. Import the ZIP in **Settings → Sources**. This export contains playlists and metadata. |
| Move selected host settings | **Export host settings** under **Settings → Storage**. On the new host, load the settings JSON and review the paths. Enter credentials and pair devices on the new host. |
| Recover an entire installation with its private state | Back up the private configuration and library together. Protect the backup as you would the room's credentials. [Update and recover](https://github.com/Warkanlock/listening-public/blob/main/docs/private-install.md#update-and-recover) |

For configuration paths and what each tab does, read [Operations](https://github.com/Warkanlock/listening-public/blob/main/docs/operations.md#settings-at-a-glance).

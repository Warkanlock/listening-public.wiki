# Share through an extension

Folder sharing is an optional extension capability. The host manager gives the extension read access to a folder you select. The extension handles its own network connection, account, and sharing behavior.

## Setup

1. Set a dedicated sharing root on the Linux Docker host. Follow [Share a folder through a plugin](https://github.com/Warkanlock/listening-public/blob/main/docs/download-engines.md#share-a-folder-through-a-plugin).
2. Open **Settings → Extensions**, then configure a plugin that supports sharing. Select a folder under the sharing root.
3. Select **Start sharing**. Use **Stop sharing** before changing the folder. Restart sharing after changing its settings.

Share files you have permission to distribute. Store private files outside the sharing root.

## Sockseek

Sockseek's sharing worker uses Nicotine+ inside the extension. Use a separate account for sharing. Reusing the download account can cause the services to disconnect each other. [Sockseek setup and account migration](https://github.com/Warkanlock/listening-plugins-public#share-files-with-sockseek)

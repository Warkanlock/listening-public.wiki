# Download plugins

Listening can import and play your own music files on its own. To find a missing recording, the room can also use a **search engine** to find possible copies and a **download engine** to retrieve one. The host manager runs extensions for the room. Use a signed catalog that lists your exact server version and host architecture. [Listening Plugins repository](https://github.com/Warkanlock/listening-plugins-public)

## Available plugins

| Plugin | When to use it | What to configure |
| --- | --- | --- |
| **Example catalog** (`example-catalog`) | Search and download from an HTTP or HTTPS music catalog you operate. | The catalog’s base URL. It must serve a recording list at `catalog.json` and the corresponding files under `audio/`. |
| **Sockseek** (`sockseek`) | Find and retrieve recordings that you have permission to download through Soulseek. The packaged worker supports Linux on amd64. | Your account name and password. An existing installation can use its privately staged `sockseek.conf`. |

## Set up Find copy

1. On the Linux Docker host, configure the engine manager with a signed plugin catalog compatible with your room version and host architecture. The manager uses the publisher’s verified public key. [Host setup guide](https://github.com/Warkanlock/listening-public/blob/main/docs/download-engines.md)
2. In the room, open **Settings → Extensions**. Choose **Install** beside the plugin, open **Configure**, enter its settings, and choose **Save engine settings**.
3. Choose **Check setup**, then **Enable**. Under **Song downloads → Change download sources**, select the plugin under **Search with** and **Download with** and choose **Save sources**. You can also pair different plugins if the download engine supports every source the search engine returns.
4. In **Library**, choose **Find copy** on a missing recording you have permission to retrieve. Once the room marks it ready, choose **Play**. This checks the full path, including the source connection, transfer, and audio verification. [Downloads and verification](Downloads-and-verification)

If you already have a working downloader, save its current selection before changing it. For a trial, test a recording in an isolated room first. The CLI lists extension commands under `listening extensions --help`.

## How plugins handle Try MP3

**Try MP3** sends an MP3-only request to the search plugin selected in **Settings → Extensions**. The selected download plugin retrieves a matching candidate. MP3 availability depends on those plugins and their sources. [Try MP3 instructions](Downloads-and-verification#try-mp3-after-a-lossless-search)

For plugin authors, this retry passes `formats: [".mp3"]` and `preferred_format: "mp3"` to the search capability. Filter candidates by the allowed formats. If your source has no match, return an empty candidate list. Listening verifies the retrieved audio before adding it to the library. [Worker protocol](https://github.com/Warkanlock/listening-public/blob/main/examples/engines/README.md)

## Build your own plugin

A worker reads one versioned JSON request and writes one JSON reply. A search plugin returns ranked candidates with a source name and opaque ID. A download plugin accepts a compatible candidate and writes a file to temporary storage. Listening verifies the recording and writes it to the library. The signed catalog declares the plugin’s capabilities, settings, supported versions, architecture, and image digest. [Worker protocol](https://github.com/Warkanlock/listening-public/blob/main/examples/engines/README.md) · [Example implementations and packaging](https://github.com/Warkanlock/listening-plugins-public#build-a-plugin)

In the plugins repository, create `plugins/<id>/manifest.json` and `provider.py` beside it. The manifest declares setting names, supported rooms, and the source names your provider can search or fetch. The provider implements `test()` and the declared provider methods. For search, implement `list(recording)` or the supported legacy `search(recording)` method. The shared SDK handles requests and replies. Keep plugin IDs, source names and setting keys stable across upgrades so existing rooms keep their configuration. [Authoring and packaging guide](https://github.com/Warkanlock/listening-plugins-public#build-a-plugin) · [Example catalog plugin](https://github.com/Warkanlock/listening-plugins-public/tree/main/plugins/example-catalog)

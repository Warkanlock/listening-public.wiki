Welcome to the listening wiki.

Listening is a small, self-hosted music room for one household. It starts from playlists you already have, builds a local catalog, can find missing recordings through optional download plugins, and plays your music in one shared queue that every paired device on your network can control.

It is vendor-agnostic. The library lives in open formats, in folders on your own computer. Spotify is one optional adapter among several ways in, and everything can leave again in the same open formats.

## Using the room

- [Getting started](Getting-started): requirements, install, first run.
- [Sources and imports](Sources-and-imports): folders, watched folders, linked playlists, file imports, ZIP bundles.
- [Portable library format](Portable-library-format): what a source file must contain, and how information moves in and out.
- [Downloads and verification](Downloads-and-verification): how copies are found, what counts as verified, bulk and requests modes.
- [Download plugins](Download-plugins) explains how to set up Find copy or build your own engine.
- [Playback and devices](Playback-and-devices): the shared queue, pairing, announcements, shortcuts.
- [Spotify adapter](Spotify-adapter): the optional read-only mirror, and its limits.
- [Deep Dive and Song DNA](Deep-Dive-and-Song-DNA): where recommendations come from, and what they are not.
- [Sharing back to Soulseek](Sharing-back-to-Soulseek): the optional Nicotine+ setup, and why it needs its own account.
- [Storage, settings, and moving](Storage,-settings,-and-moving): where files live, what each Settings tab does, moving to a new computer.
- [What leaves this computer](What-leaves-this-computer): destinations used by room features and plugins.
- [Troubleshooting](Troubleshooting): the failure cases the README and the app itself document.

## Understanding the system

- [Why I built Listening](Why-I-built-Listening)
- [How it works](How-it-works): the moving parts, in one page.
- [Security model and production readiness](Security-model-and-production-readiness): the trusted-LAN boundary, and what must change before anything wider.

## In the repository

- [README](https://github.com/Warkanlock/listening-public): setup and day-to-day use.
- [SPEC.md](https://github.com/Warkanlock/listening-public/blob/main/SPEC.md): the normative library format specification. If this wiki and SPEC.md disagree, SPEC.md wins.
- [ARCHITECTURE.md](https://github.com/Warkanlock/listening-public/blob/main/adrs/README.md): the full internal design.
- [PRODUCTION_READINESS.md](https://github.com/Warkanlock/listening-public/blob/main/docs/public-release.md): the release gates.

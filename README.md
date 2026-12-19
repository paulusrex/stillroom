# stillroom

**Your channels, not their algorithm.**

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
![Status: early development](https://img.shields.io/badge/status-early_development-orange)

*The room where you keep what you chose.*

## What it does

stillroom is a self-hosted YouTube archiver built on
[yt-dlp](https://github.com/yt-dlp/yt-dlp). It keeps three kinds of work,
equally first-class:

- **Sources** — point it at channels and playlists **you** decide matter.
  It indexes them on a schedule and keeps them current, deduplicated, and
  laid out on disk for [Jellyfin](https://jellyfin.org), Plex, or Kodi.
- **One-offs** — paste a single video URL and it downloads it with the same
  pipeline, naming and subtitles as everything else. No rules, no setup.
- **Agents** — every capability is exposed through a clean REST API and an
  MCP server, so AI assistants (Hermes, Claude Code, any MCP client) can
  search the library, queue downloads, and manage sources on your behalf.
  AI is not a bolted-on feature; it is the third way to drive the app.

It is not a viewer. There is no feed, no recommendations, no algorithm —
a stillroom is a quiet place where things you chose wait for you.

## Why it exists

The great archivers in this space taught us what breaks after years of
daily use: queues that forget, duplicates that creep in, rate limits that
stall everything. stillroom is a clean-room rewrite designed around those
lessons:

- **Durable by design** — every download is a [Temporal](https://temporal.io)
  workflow. Crashes, restarts, rate limits and deploys don't lose work;
  they resume.
- **Video ID is the truth** — deduplication and naming key off the YouTube
  ID, never off a filename.
- **Rate-limit first** — a single download slot, exponential backoff on
  `429`, cookies only when strictly needed.
- **Your retention rules** — per-source windows and cutoffs, applied at
  index time, not by a cleanup job after the fact.
- **Jellyfin-native** — sane NFO generation, predictable naming, and
  library-refresh notifications, because the end consumer is your TV.
- **Agent-native** — API-first by construction; the MCP server and the web
  UI are both thin clients over the same API.

## Status

Early development — the design is being written before the code.
See the issue tracker for the roadmap:

1. Core pipeline (index → download → subtitle) as durable workflows,
   including one-off URL downloads
2. Self-hosted stack (FastAPI + Temporal + Postgres)
3. Jellyfin integration: NFO, naming, library refresh
4. Web UI (read-only, then control)
5. MCP server over the public API

## Similar projects

This project stands on the shoulders of great ones — if stillroom doesn't
fit your use case, check them out:

- [Pinchflat](https://github.com/kieraneglin/pinchflat) — the original
  inspiration for this project. Lightweight, elegant, and unmaintained
  since December 2025. stillroom is what we wished its successor to be.
- [Tube Archivist](https://github.com/tubearchivist/tubearchivist) — a
  full-featured archiver with its own search and player.
- [TubeSync](https://github.com/meeb/tubesync) — a sync-first approach for
  channels and playlists.
- [ytdl-sub](https://github.com/jmbannon/ytdl-sub) — config-driven
  yt-dlp orchestration without a web app.
- [MeTube](https://github.com/alexta69/metube) — simple one-off downloads
  with a web UI.

And underneath them all, [yt-dlp](https://github.com/yt-dlp/yt-dlp) — the
engine everyone runs on. The [EFF](https://www.eff.org/) defended
`youtube-dl` against its 2020 takedown and defends the principles that
make tools like this possible.

## Legal note

stillroom downloads publicly available media for **personal, private use**
via yt-dlp. No DRM circumvention, no piracy-site support, no YouTube
branding. Respect the platforms you archive from and the creators you
archive.

## License

[Apache-2.0](LICENSE)

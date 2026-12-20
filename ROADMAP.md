# Roadmap: stillroom

> Draft v0.1: pending review. Order and scope may change.

stillroom is a durable, self-hosted YouTube archiver. This roadmap traces the path from the first commit to the cutover from the previous archivers, [Pinchflat](https://github.com/kieraneglin/pinchflat) and [TubeSync](https://github.com/meeb/tubesync), in seven phases. Each phase is born with measurable acceptance criteria; once a phase is approved, they become GitHub issues.

## Phase 0: Bootstrap

Done: the repository, `README.md` and the Apache-2.0 licence are in place.

## Phase 1: Core pipeline (local, no deployment)

**Deliverable**: a CLI/worker that indexes and downloads one channel end to end with Temporal in development mode (`temporal server start-dev`).

- Workflow: index → metadata → download (yt-dlp as a library) → subtitles → sidecar files.
- Deduplication by video ID; a single global download slot with exponential backoff on `429`.
- One-offs: a pasted URL enters the exact same pipeline.

**Acceptance criteria**:

1. A test channel downloads completely, with subtitles and NFO files.
2. `kill -9` the worker mid-download: it resumes with no duplicates and nothing lost.
3. A simulated `429` triggers backoff and recovery without intervention.
4. A one-off downloads exactly like a subscribed source.

**Estimated issues**: ~8-10 (scaffolding, models, index workflow, download activity, subtitles, NFO, dedupe, rate limiter, CLI, chaos tests).

## Phase 2: Self-hosted stack

**Deliverable**: a self-hosted stack (app + Temporal + PostgreSQL, ARM64) running the real sources.

- Import of the source list from an existing TubeSync database (active sources only). Open question: the exact scope and mechanism of the TubeSync import.
- Index schedules: every 12 hours for news-like sources, every 24 hours for the rest.
- Backups: database dump plus an archive of the media tree.

**Acceptance criteria**:

1. All active sources index with no new errors.
2. A full day of downloads runs without intervention.
3. A host restart loses zero work.
4. RAM stays at or below 500 MB.

## Phase 3: Jellyfin integration

**Deliverable**: a library consumable by Jellyfin with no manual touch-ups.

- Correct UTF-8 NFO files, thumbnails and sidecars; library refresh through the Jellyfin API.
- Migration of the legacy tree: match files by video ID; files whose name carries no `[ID]` are matched via their `.info.json` metadata or a file hash.

**Acceptance criteria**:

1. A new video is visible in Jellyfin in under 15 minutes.
2. Zero duplicates after migrating the legacy tree (thousands of items).
3. Metadata displays correctly in the Jellyfin UI.

## Phase 4: Web UI

**Deliverable**: a web UI served by FastAPI. v0 is read-only (queue, sources, media, workflow history); v1 adds control (add/edit sources, retry, global pause, paste-URL). Open question: React + Vite from the start, or a server-rendered read-only v0.

**Acceptance criteria**:

1. Every API operation is usable from the UI.
2. Usable on mobile (2-second polling).
3. Zero direct database calls from the UI; everything goes through the API.

## Phase 5: MCP server

**Deliverable**: MCP tools (`search_library`, `enqueue_oneoff`, `add_source`, `status`, `retry`) over the same API, registered with assistants such as Hermes and Claude Code. Open question: the MCP transport and client-registration model.

**Acceptance criteria**:

1. From an assistant, "download the latest video from X" works end to end.
2. The MCP server respects token authentication.
3. Tools are versioned together with the API.

## Phase 6: Cutover

**Deliverable**: stillroom becomes the only archiver, and the previous archivers (Pinchflat, TubeSync) are retired.

- A two-week window with both queues frozen before the switch.
- Retirement: a final backup of the legacy configuration and a written rollback procedure.

**Acceptance criteria**:

1. Two weeks of operation with zero incidents that force a rollback.
2. The rollback plan is tested once (start the previous archiver, then stop it).
3. README and docs are updated.

## Dependencies and order

- Phase 1 does not depend on the deployment target (local development with `temporal server start-dev`), so it can overlap with the stack decision. Open question: where the stack is deployed.
- Phase 3 can start after Phase 2 (it needs the media tree and PostgreSQL in production).
- Phase 5 can be built in parallel with Phase 4 (it only needs a stable API from Phase 2).

## Risks

| Risk | Mitigation |
|---|---|
| Sustained `429`s or an IP ban | A single global download slot with exponential backoff; cookies only when strictly needed; a global pause switch. |
| Temporal on low-power ARM64 hardware (RAM/CPU) | A 500 MB RAM budget; validate on the target hardware in Phase 2 before migrating the whole library. |
| Migrating the legacy tree (file names without the video ID) | Match by `.info.json` metadata or file hash; a scripted, reversible migration. |
| Web UI scope creep | Read-only UI first; the MCP server ships before the control UI. |
| Limited maintainer time | Small, committable phases that each deliver value on their own. |

## Not planned for v1

- RSS podcasts
- Multi-user support
- A built-in viewer
- SponsorBlock
- Push notifications (Apprise)
- Support for other platforms (Vimeo, etc.)

To be evaluated after the cutover.

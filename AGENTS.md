# AGENTS.md

Instructions for coding agents (and humans) working in this repository. Read this before changing anything.

## What this is

stillroom is a durable, self-hosted YouTube archiver: you choose the channels, playlists and single videos to keep, and it captures, names, subtitles and serves them as a personal library. See `README.md` for the intent and `ROADMAP.md` for where the project is going.

## Status

Pre-implementation. Phase 0 (repository, README, licence) is done; there is no application code yet, so there are no build or test commands to run. The commands below will be filled in as Phase 1 lands; until then, do not invent any.

## Decided stack

- Python 3.12+ for the backend, FastAPI as the API layer.
- Temporal (self-hosted) for durable workflows; PostgreSQL as the only state store.
- yt-dlp used as a library, not as a subprocess.
- React + Vite for the web UI, served by the same FastAPI process.
- The YouTube video ID is the identity of a download; the file name is only a projection of it.

## Rules for agents

- Never push to `master` and never merge a pull request yourself. Open a pull request and wait for a human review.
- One branch and one pull request per task. Keep the change to what the task asks; do not refactor unrelated code.
- Never commit secrets, cookies or credentials. Cookies are live credentials and stay outside the repository and the database.
- Do not add dependencies or change the decided stack unless the task explicitly says so.
- Commit messages follow Conventional Commits (`docs:`, `feat:`, `fix:`, `test:`, `chore:`).
- Report what you verified and how. A change you did not verify is not done.

## Running and testing

To be completed when the first code lands (Phase 1). The agreed commands will be recorded here.

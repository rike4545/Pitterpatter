# CONTEXT

Short working state for the next session (person or AI). Read this first, then `README.md`.
Keep it under ~40 lines. Update it at the end of every working session. Keep this file technical — no credentials or private notes.

## Current focus
- Private fork of Nitter (zedeus/nitter).

## Decisions locked
- Dependabot limited to non-major updates (PR #5).

## Verify (run before calling anything done)
```bash
docker build -t nitter .   # compose.yml uses prebuilt images, so build the Dockerfile directly
pip install -r tests/requirements.txt && pytest tests   # needs a running instance
```
Expected: the image builds; tests match `run-tests.yml` (some are skipped on CI).

## Open questions / deferred
- Open PRs #4, #7, #8 (test and tool dependency bumps).

## Pick up here
Check the dependency PRs pass tests so the owner can merge them.

_Last updated: 2026-12-06_

---
type: runbook
title: Release (draft)
updated: 2026-12-09
---
# Release (draft)

Draft: it summarises `.github/workflows/release.yml`. The workflow is authoritative.

1. Write the notes under the version's heading in `CHANGELOG.md`.
2. Tag and push: `git tag v0.2.0 && git push origin v0.2.0`.
3. The workflow tests the runner, widget and intake, publishes a GitHub release, publishes `pr-goblin-widget` to npm (OIDC trusted publishing) and moves the major tag (`v0`).
4. Release candidate: tag `v0.2.0-rc.1`. It is a pre-release, goes to npm under `next`, and the major tag does not move.
5. Check: the Release workflow run is green and the release page shows the new version.
Rollback: a published tag cannot be unpublished safely; ship a patch release.

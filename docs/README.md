---
type: reference
title: pr-goblin docs map
updated: 2026-12-10
---
# pr-goblin docs

What this repo is: see the [README](../README.md). Agent rules: [AGENTS.md](../AGENTS.md).

## Reference
- [Specification and status](reference/spec.md): decisions, what is built and tested, what is not verified
- [Threat model](reference/threat-model.md): trust boundaries, mitigations and accepted risks
- [Architecture (draft)](reference/architecture.md): the four parts and how a report flows through them

## Decisions
None recorded yet; the decisions table lives in [Specification and status](reference/spec.md).

## Runbooks
- [Install and run (draft)](runbooks/install.md): runner on GitHub Actions or as a daemon
- [Release (draft)](runbooks/release.md): tag a release or release candidate

## Work
Plans, handoffs, reviews and one-off checklists: [work/](work/), newest first. Each expires (see its header);
the Friday sweep folds lasting facts into Reference or a decision and deletes it.

## Exempt
Folders owned by tools or read by code, and legal files, skipped by the docs check:
- `runner/skills/`: skill files the runner loads at runtime
- `NOTICE.md`: third-party attribution next to `LICENSE` (linked from `LICENSE` and the README)

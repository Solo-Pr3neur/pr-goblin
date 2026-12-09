---
type: reference
title: Architecture (draft)
updated: 2026-12-09
---
# Architecture (draft)

Draft: it states only what the README and code layout show. Review before relying on it.

pr-goblin turns a bug report into a proposed fix as a pull request. It never merges; a human and CI decide.

```
widget ──▶ intake ──▶ ticket (Linear or GitHub Issues) ──▶ runner ──▶ pull request
```

| Folder | Role |
|---|---|
| `widget/` | Feedback button and form in the host web app; captures page context and an optional screenshot |
| `intake/` | One HTTP endpoint (Cloudflare Worker or Node 20+) that turns a report into a ticket; holds the tracker token |
| `actions/triage/` | GitHub Action that classifies a new report, sets severity and drafts a plan as a comment |
| `runner/` | Bun program that polls the tracker, runs Claude Code or Codex in a git worktree per ticket and opens a PR |
| `runner/skills/` | Skill files the runner loads at runtime |

Lanes (urgent, batch, normal) and the trust rules (untrusted reports are held; urgent untrusted ones get a read-only investigation) are described in the [README](../../README.md). Trust boundaries are in the [threat model](threat-model.md); decisions and verification status are in the [specification](spec.md).

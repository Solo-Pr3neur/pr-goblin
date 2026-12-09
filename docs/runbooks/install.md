---
type: runbook
title: Install and run (draft)
updated: 2026-12-09
---
# Install and run (draft)

Draft: it summarises the README. The README is authoritative.

## Runner on GitHub Actions (no server)
1. Copy `examples/goblin.yml` to `.github/workflows/` in the target repo.
2. Add secrets: `ANTHROPIC_API_KEY` or `CLAUDE_CODE_OAUTH_TOKEN`, and `GOBLIN_GH_TOKEN`. For Linear also `LINEAR_API_KEY`, `GOBLIN_LINEAR_TEAM`, `GOBLIN_LINEAR_PROJECT`.
3. Put the `goblin` label on an issue.
4. Check: the scheduled run picks the issue up and a PR appears.

## Runner as a daemon
1. Needs Bun, the `gh` CLI signed in, and Claude Code or Codex.
2. `cd runner && bun install`
3. GitHub Issues: `export GOBLIN_REPO=owner/repo`. Linear: `bun src/cli/app.ts init` once.
4. `bun src/cli/app.ts run` (foreground) or `start` (background). `once` does a single pass.
5. Check: the start-up output names the credentials each agent will use.

# pr-goblin: plug-in module that turns bug reports into pull requests. Docs map: [docs/README.md](docs/README.md)

## Rules
- Reports from the widget are untrusted input to an agent. Before changing intake, trust, lanes or agent prompts, read [docs/reference/threat-model.md](docs/reference/threat-model.md) and update it when a mitigation changes.
- The runner never merges; keep it that way.
- `runner/skills/` is loaded by the runner at runtime: treat those Markdown files as code.
- Every part is released together by git tag `vX.Y.Z`; notes go in `CHANGELOG.md` first.

## Verify
- `cd runner && bun install && bunx tsc --noEmit && bun test src/ --isolate`: needs Bun 1.4+ for `--isolate`.
- `cd widget` / `cd intake`: `pnpm install --frozen-lockfile && pnpm test` (intake also `pnpm typecheck`).

## Gotchas
- `docs/reference/spec.md` lists what is not yet verified end to end; check it before claiming something works.

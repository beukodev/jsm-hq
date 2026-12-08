# Hivewright fork notes

Hivewright is a fork of [jsmastery-pro/jsm-hq](https://github.com/jsmastery-pro/jsm-hq). This file says what the fork changes and how to pull in new upstream versions.

## Rules that keep upstream merges easy

1. **Fork code goes in `server/ext/`** (and `src/ext/` for UI, if needed). Upstream files only get short calls into it.
2. **Only the visible brand is renamed.** The product name lives in `src/data/brand.ts`. Internal names stay as upstream has them: the `.jsmhq/` folders, the `hq` MCP server, `hq-<project>-<agent>` tmux sessions, `bin/jsm-hq.mjs`, and the agent instructions in `server/agentFiles.ts`.
3. **One improvement = one branch = one PR** in this repo. Never commit straight to `main`.
4. **Anything generally useful goes upstream too** (as a PR to jsm-hq), so we don't maintain it alone.

## What the fork changes so far

| Change | Files |
| --- | --- |
| Visible name "Hivewright", honeycomb logo | `src/data/brand.ts`, `TopBar.tsx`, `WelcomeModal.tsx`, `SetupChecklist.tsx`, `OfficeCanvas.tsx`, `names.ts`, `index.html` |
| Server messages and generated file headers say Hivewright | `server/main.ts`, `planExport.ts`, `sbx.ts`, `adapters.ts` |
| Command `hivewright`, package `hivewright` (private, not on npm) | `package.json`, `bin/jsm-hq.mjs`, `scripts/smoke-test.mjs` |
| Own README and this file | `README.md`, `FORK.md` |

## Pull in a new upstream version

Get notified: on the upstream repo, **Watch → Custom → Releases**.

One-time setup:

```bash
git remote add upstream https://github.com/jsmastery-pro/jsm-hq.git
```

Each time:

```bash
git checkout main
git pull origin main
git fetch upstream --tags
git checkout -b sync-upstream
git merge upstream/main
pnpm install
pnpm build
git push origin sync-upstream   # open a PR into main, merge when CI is green
```

If the merge has conflicts:

- **`README.md`**: keep ours (`git checkout --ours README.md`), then copy over anything useful from upstream's README.
- **Files listed above**: keep upstream's change, then re-apply our brand line (usually `BRAND` from `src/data/brand.ts`).
- **`package.json`**: keep upstream's dependencies and version, and keep our `name`, `private`, `description`, URLs and `bin`.
- **`pnpm-lock.yaml`**: take upstream's (`git checkout --theirs pnpm-lock.yaml`), then `pnpm install`.

## Line endings on Windows

The repo uses LF. With `core.autocrlf=true` (the Git for Windows default), git shows a clean tree. Tools that read the folder without that setting (WSL, a Linux VM) may report every file as modified; that's only line endings.

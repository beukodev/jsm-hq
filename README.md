# Hivewright

**A team of AI coding agents on your repo: one lead plans, workers build, every change arrives as a pull request.**

Hivewright is a fork of [JSM HQ](https://github.com/jsmastery-pro/jsm-hq) by JavaScript Mastery (MIT). It is not made, endorsed or supported by JavaScript Mastery. See [FORK.md](FORK.md) for what this fork changes and how it stays in sync with upstream.

![The office: a lead and two developers at their desks, the task board on the wall, pull requests on the board and the review gate on the belt](docs/images/office.png)

One **lead** agent plans the work and hands out tasks. Each **worker** gets its own desk, its own copy of your repo and its own Docker Sandbox, then opens a pull request. Agents run **Claude Code** or **Codex**, on your own subscription. Everything runs on your machine.

## Goal of this fork

Turn the "task → PR" line into a small software factory for client work:

- [ ] **Verification gate:** failing CI goes back to the PR's author to fix; workers must run tests, lint and typecheck before opening a PR.
- [ ] **Spec first:** a spec and plan (Superpowers / Spec Kit skills) before the lead splits work into tasks.
- [ ] **Work queue:** the lead assigns the next task as soon as a worker is free; optional night mode.
- [ ] **Metrics:** token use and outcome per agent and per task.
- [ ] **Many clients:** one overview across projects.

Fork-specific code lives in [`server/ext/`](server/ext/).

## Run it

Hivewright isn't published to npm. Run it from a clone:

```bash
git clone https://github.com/beukodev/hivewright
cd hivewright
pnpm install
pnpm hq --repo <path-to-the-repo-agents-should-work-on>
```

Needs Node.js 20+ and pnpm (`corepack enable`). The repo the agents work on must be a git repo with a GitHub remote.

`pnpm dev` starts the UI with fake data (no agents), handy for UI work. More commands: [CONTRIBUTING.md](CONTRIBUTING.md).

## Requirements

| What | Why |
| --- | --- |
| Node.js 20+ and pnpm | Runs Hivewright |
| git and a GitHub repo | Each agent clones it, pushes a branch and opens a PR |
| GitHub CLI (`gh`) | Reads PRs, checks and reviews |
| Docker Sandboxes (`sbx`) | Each agent runs in its own VM |
| tmux (macOS, Linux) | Agents keep running if you close Hivewright |
| A Claude or ChatGPT account | For the agents themselves |

Sandboxes need **macOS 14+ on Apple silicon, Windows 11, or Ubuntu 24.04+**. Elsewhere, set agents to **Local** in Settings → Team. On Windows there's no tmux, so agents stop when Hivewright stops.

## How it works

1. **You tell the lead what to build.** It creates a board of small tasks, each with the files it may touch, and assigns them.
2. **Workers build in their own sandboxes.** Each one pulls `main`, makes a branch, writes the code and opens a PR titled `[TASK-ID] …`.
3. **Hivewright follows the PRs on GitHub.** Review comments go back to the author; a passing PR is reported to the lead; a merged PR marks the task done.
4. **Agents ask when they're stuck.** A question, a blocked website or a missing key shows up in **Action items**.
5. **You review and merge.**

Details: [Getting started](docs/getting-started.md) and [How it works](docs/how-it-works.md). These guides come from upstream and still say "JSM HQ" and `npx @therealjsmastery/jsm-hq`; with Hivewright, use `pnpm hq --repo <path>` instead.

## License

MIT, see [LICENSE](LICENSE). The JSM HQ name and logo belong to JavaScript Mastery and are not used by this fork; see [TRADEMARKS.md](TRADEMARKS.md).

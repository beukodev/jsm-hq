# server/ext

Hivewright's own server code. Upstream (jsm-hq) never touches this folder, so code here never conflicts when we merge a new upstream version.

Keep changes to upstream files small: import from here and call in, one or two lines.

Planned:

- `ciFeedback.ts`: send failing CI checks on a PR back to its author.
- `queue.ts`: assign the next task when a worker is free; night mode.
- `usage.ts`: token use per agent and per task.

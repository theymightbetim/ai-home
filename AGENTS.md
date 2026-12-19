# ai-home

Tim's personal Home Repo: shared skills (`.agents/skills/`), shared docs (`docs/`) and memory (`memory/`), plus pointers to the repos below. Start agent sessions here. `CLAUDE.md` is a symlink to this file.

## Other Repos

bumblebee-status (fork of tobi-wan-kenobi/bumblebee-status, Python status line for i3): /home/theymightbetim/Projects/bumblebee-status. Clone from git@github.com:theymightbetim/bumblebee-status.git if missing. Default branch `main`; `upstream` remote is tobi-wan-kenobi/bumblebee-status, so upstream PRs go there and fork-only work to `origin`.

theymightbetim.github.io (personal blog and site, React/Vite/TypeScript with Cypress and Playwright e2e): /home/theymightbetim/Projects/theymightbetim.github.io. Clone from git@github.com:theymightbetim/theymightbetim.github.io.git if missing. Default branch `master`; deployed to the `gh-pages` branch.

## Working in another repo

Before running a skill against a repo, work from that repo's directory and read its `AGENTS.md`. Its issue tracker and domain docs live in its own `docs/agents/`; if they are missing, run `setup-repo-workflow` there first.

## Memory

Read `memory/MEMORY.md` at the start of every session, and `memory/local/MEMORY.md` if it exists. Open a memory file when its index line is relevant to the task. Use the `remember` skill to add, update or remove memory.

# ai-home

A template Home Repo, following [The Home Repo Pattern](https://www.aihero.dev/the-home-repo-pattern): one repository that holds shared skills, `AGENTS.md` and shared docs, with pointers to the other repos. Agent sessions start here, not inside a single repo.

Fork or clone this repo to make it yours, then run the `setup-home-repo` skill inside your copy. The skill inventories your repos and shared material, and populates your fork; it never creates the Home Repo itself — the fork is the Home Repo.

## Why

- One place for steering files and tooling, instead of a copy per repo.
- One place to run agents.
- Changes that span several repos from a single session.

## Layout

| Path | Contents |
| --- | --- |
| `AGENTS.md` | Short intro plus an "Other Repos" section: one navigation pointer per repo. Created by the `setup-home-repo` skill. |
| `.agents/skills/` | Skills shared across repos, one folder per skill, each with a `SKILL.md`. |
| `.claude/skills` | Symlink to `.agents/skills` for harnesses that load from `.claude`. |
| `docs/` | Shared docs: coding standards, glossary, system-wide decisions. |

## What belongs here

- Skills used across repos.
- `AGENTS.md` and its pointers.
- Shared docs that are true of every repo.
- Tooling that connects agents to external services.

Anything true of one repo alone stays in that repo: its own `AGENTS.md`, build and test commands, repo-specific docs. Code, history, remotes and issue trackers stay where they are.

## Pointers

One line per repo in `AGENTS.md`:

```md
## Other Repos

<name> (<what it is>): <local path>. Clone from <remote> if missing.
```

If the repo is at the pointer's path, the agent works there; otherwise it clones it there. Each feature gets a worktree inside that clone. Past about 20 repos, group pointers into one file per area under `repos/` and point at those files.

## Setup

Start an agent session in your fork and run the `setup-home-repo` skill. It inventories the repos, shared material and MCP servers on the machine, suggests MCP servers worth adding, asks for decisions in rounds, and changes nothing until the plan is approved. It then installs the servers you chose, walking you through any sign-in or token step it cannot do itself.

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
| `memory/` | Shared memory: durable learnings that are safe to publish, indexed in `memory/MEMORY.md`. Maintained by the `remember` skill. |
| `memory/local/` | Personal memory, gitignored: anything about you or your machine. |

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

Start an agent session in your fork and run the `setup-home-repo` skill. It inventories the repos, shared material, memory and MCP servers on the machine, suggests MCP servers worth adding, asks for decisions in rounds, and changes nothing until the plan is approved. It then seeds memory from what your harnesses already hold and installs the servers you chose, walking you through any sign-in or token step it cannot do itself.

## Memory

Agents read the memory indexes at the start of each session and use the `remember` skill to add, update or remove entries. Memory is split by who may see it: `memory/` is committed and published with the repo, `memory/local/` never leaves the machine. If your fork is public, treat `memory/` as public.

## The workflow

The skills in `.agents/skills/` form one pipeline. Run stages by name (`/grill-with-docs`, `/to-spec`, …) or let the agent reach for them:

| Stage | Skill | What it does |
| --- | --- | --- |
| Sharpen | `grill-with-docs`, `grilling` | Relentless interview that sharpens the plan; `grill-with-docs` also builds the project's glossary and ADRs via `domain-modeling` |
| Specify | `to-spec` | Turns the conversation into a spec on the repo's tracker |
| Break down | `to-tickets` | Tracer-bullet tickets with blocking edges, published to the tracker |
| Build | `implement`, `implement-spec`, `tdd` | Implementation against spec or tickets, test-first when wanted |
| Review | `agentic-review` | The agent reviews its own work on six axes (standards, readability, spec, security, risk, tests) in parallel sub-agents and fixes what they raise, using `security-and-hardening`, `observability-and-instrumentation`, `performance-optimization`, `browser-testing-with-devtools` and `test-smells` as checklists |
| Ship | `pr` | Pull/MR body written against the spec |
| Learn | `retro` | Retrospective that feeds durable learnings into memory |

When you ask for a review — an MR, a branch or a snippet — the agent uses `interactive-review`: it opens the MR in your browser, explains the change, runs the same six sub-agents, verifies their findings, and posts question-style comments and a verdict only once you agree. `code-review` is the entry point that picks between the two.

Supporting skills: `research` and `prototype` feed the front of the pipeline, `diagnosing-bugs` loops into implementation, `handoff` passes work between sessions, `wayfinder` plans work too big for one session. `setup-repo-workflow` configures a child repo once: its issue tracker, triage labels and domain docs.

`choosing-the-test-layer` decides where a behavior's test belongs (unit, integration, contract, e2e), `test-smells` audits existing tests for the smells the `tdd` discipline prevents, and `non-deterministic-testing` chooses assertion shapes for output that varies run-to-run; `docs/research/` holds their supporting research.

Each repo declares its own tracker in its `AGENTS.md` — GitHub, GitLab, local files or anything else — so the same skills work across a mixed estate.

Skills adapted, with thanks and under MIT licence, from [mattpocock/skills](https://github.com/mattpocock/skills), [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) and [humanlayer/skills](https://github.com/humanlayer/skills). Their copyright and licence notices are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

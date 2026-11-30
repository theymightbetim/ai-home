---
name: setup-home-repo
description: "Use to set up or refresh a Home Repo: inventory local repos, skills, agent docs, memory and MCP servers, agree a plan, then write AGENTS.md pointers, move shared material in, seed memory and install the chosen MCP servers."
---

# Set up a Home Repo

A Home Repo is one git repo that holds shared skills, `AGENTS.md` and shared docs, and points at the user's other repos. Agent sessions run from it. Source: <https://www.aihero.dev/the-home-repo-pattern>.

Run it inside the Home Repo itself — the repo this skill lives in. The Home Repo always already exists: the user has it because they forked the template repo or cloned it. Never create it. Nothing else in this skill depends on a particular machine or harness: discover every fact rather than assuming it. Re-running is safe: treat what is already in the repo as the current state and plan only the difference.

## How to work

- Look up every fact yourself (filesystem, `git`, and the forge CLI matching each remote: `gh` for GitHub, `glab` for GitLab), using subagents for wide searches. Bring the user only decisions.
- Put decisions to the user in rounds. Number each question, give your recommended answer, and word it so "yes" accepts it. A question that depends on one still open waits for a later round.
- Until the plan is approved in Step 5, only read.
- Secrets stay where they are: leave `.env` and other secret files unread. When a config file holds a credential, record that one is present, never its value.

## Step 1: Inventory the repos

Find every git repo beside the Home Repo: under its parent folder, plus any other folder the user names. Skip the Home Repo itself and dependency folders (`node_modules`, `vendor`, `.venv`, `target`, build output). For each, record its path, remote, visibility (public or private) and last commit date.

In the first round, ask:

1. Which repos the Home Repo points at (recommend those with recent commits).
2. Whether the Home Repo is personal or shared with a team.
3. Which file the harness loads at session start: `AGENTS.md`, `CLAUDE.md` or both (recommend what the setup shows).
4. If both `AGENTS.md` and `CLAUDE.md` are in play: how to keep them in sync. Recommend `AGENTS.md` as the single source of truth with `CLAUDE.md` as a symlink to it; the fallback is a one-line `CLAUDE.md` that points at `AGENTS.md`. One example of this pattern: a Home Repo whose `.claude/skills` is a symlink to its `.agents/skills`, so every harness reads one copy.

Done when every repo found is marked in or out, and the other questions are answered.

## Step 2: Inventory the shared material

Across the chosen repos, the Home Repo's own `.agents/skills/`, and the user-level skill folders (such as `~/.claude/skills`, `~/.agents/skills`), list every skill (a folder with a `SKILL.md`), every `AGENTS.md` and `CLAUDE.md`, and every doc written for agents: coding standards, glossaries, ADRs.

Sort each item into exactly one bucket:

- **shared**: true across repos
- **duplicate**: the same item, or a skill with the same name, in several places; diff the copies and mark the newest. A same-named skill shadows the other even when the contents differ.
- **repo-specific**: about one repo's code, commands or domain
- **installed**: from a published skills repo or marketplace

Done when every item sits in exactly one bucket.

## Step 3: Set up memory

The Home Repo keeps memory as Markdown files, maintained by the `remember` skill:

- `memory/` is tracked: knowledge that is true for anyone using this Home Repo and fine to publish at the repo's visibility.
- `memory/local/` is gitignored: anything about the person or the machine, and anything not for publishing.
- Each folder has a `MEMORY.md` index with one line per memory file.

Look up whether the Home Repo's remote is public or private. Then find the memory the harnesses in use already keep on this machine: per-project and user-level memory stores, and "remember this" style notes accumulated in user-level `AGENTS.md` or `CLAUDE.md` files. Confirm the locations from each harness's docs rather than guessing.

Sort each memory into exactly one bucket:

- **shared**: true across repos and fine to publish at the Home Repo's visibility; goes to `memory/`
- **personal**: about the person or the machine, or not for publishing; goes to `memory/local/`
- **repo-specific**: about one repo; belongs in that repo's own `AGENTS.md` or docs
- **stale**: wrong, superseded or about finished work; dropped

Anything that looks like a credential is never copied, whatever its bucket. If the remote is public, put a memory in **shared** only when it is plainly safe to publish; otherwise treat it as **personal**.

Ask:

1. Whether to seed the Home Repo from the memories found (recommend yes for shared and personal; list the repo-specific and stale ones you would leave out).
2. Whether any memory you marked personal should be shared, or the reverse. Say whether the remote is public when you ask.

Done when every memory found sits in exactly one bucket and both questions are answered.

## Step 4: Choose MCP servers

### Inventory what is configured

Find where each harness in use keeps its MCP configuration, at user level and in each chosen repo. Confirm the locations from the harness's own docs or CLI rather than guessing; common examples are `.mcp.json`, `~/.claude.json`, `.cursor/mcp.json`, `.vscode/mcp.json` and `~/.codex/config.toml`. For each configured server, record its name, where it is configured, its scope (user or repo) and whether it currently connects.

Also check for a secrets manager that could supply MCP credentials: a password manager CLI (such as 1Password's `op`, Bitwarden's `bw`, `pass` or `gopass`), the OS keychain, or a team secrets service. Record which are installed, whether each is signed in, and whether any existing MCP config already resolves a secret through one. Check presence and sign-in state only; do not list or read vault contents.

### Suggest servers

Suggest a server only where the inventory shows evidence the user would use it:

- the forge behind the repos' remotes
- the issue tracker referenced in commits, branch names, docs or CI
- cloud platforms, databases and frameworks named in manifests and config
- browser automation, where a chosen repo has a web frontend or end-to-end tests
- documentation lookup, where the repos lean on fast-moving libraries

For each candidate:

- Prefer the server published by the vendor itself. Confirm it exists and read its current install instructions from the vendor's docs; do not rely on memory.
- Where an authenticated CLI already on the machine covers the same ground (a forge CLI, a cloud CLI), say so and recommend against a redundant server.
- A server already configured in several repos or at user level is a candidate to move into the Home Repo, like a duplicate skill.

### Ask

Show a table: server, what it gives the agent, the evidence for it, whether it is already installed, and your recommendation. Then ask:

1. Which servers to install (recommend the ones with the strongest evidence, and name the ones you would skip).
2. Where each one is configured: in the Home Repo's project-level MCP config, so it is versioned and travels with the repo, or at user level. Recommend the Home Repo for servers used across repos, and user level for anything personal to this machine.
3. Where token-based servers get their credentials. Recommend a secrets manager found in the inventory, signed in or not; if none is installed, recommend plain environment variables and mention that a password manager CLI is the upgrade. Skip this question when every chosen server signs in with OAuth.

Done when every candidate is marked install or skip, every install has a scope, and the credential source is settled.

## Step 5: Agree the plan

Show a table of every item, where it is now, and its destination:

- shared and duplicate: move to the Home Repo, one copy, newest version
  - skills go to `.agents/skills/<name>/`
  - docs go to `docs/`
- repo-specific: stays in its repo
- installed: stays installed
- memory: `memory/`, `memory/local/`, left where it is, or dropped

Under it, show the Home Repo's `AGENTS.md`: a short intro, then an "Other Repos" section with one pointer per repo:

```md
<name> (<what it is>): <local path>. Clone from <remote> if missing.
```

Add a hint where a repo needs one, such as its default branch. Past about 20 repos, group the pointers into one file per area under `repos/` and point at those files instead.

The `AGENTS.md` also says how to work in a child repo:

```md
## Working in another repo

Before running a skill against a repo, work from that repo's directory and read its `AGENTS.md`. Its issue tracker and domain docs live in its own `docs/agents/`; if they are missing, run `setup-repo-workflow` there first.
```

The `AGENTS.md` also carries a "Memory" section:

```md
## Memory

Read `memory/MEMORY.md` at the start of every session, and `memory/local/MEMORY.md` if it exists. Open a memory file when its index line is relevant to the task. Use the `remember` skill to add, update or remove memory.
```

Under that, show the MCP servers to install: for each, its scope, the config file it will be written to, how it authenticates, and which steps the user must do themselves.

Settle open items in further rounds. Done when the user approves the table, the `AGENTS.md` and the MCP list.

## Step 6: Apply the plan

1. Write `AGENTS.md` in the Home Repo. Apply the decision from question 4 of Step 1: symlink `CLAUDE.md` to `AGENTS.md`, write `CLAUDE.md` as a one-line pointer to it, or write nothing extra if the harness loads `AGENTS.md` itself.
2. Copy each shared item in, keeping skill folders whole.
3. In each child repo, on a new local branch, remove the copies that moved. Repo-specific material stays.
4. Seed memory following the `remember` skill's format: one file per memory, plus its line in the `MEMORY.md` index of the same folder. Check that `memory/local/` is gitignored before writing to it. Leave the harnesses' own memory stores as they are.
5. Install each approved MCP server, one at a time:
   - Use the harness's own mechanism: its CLI command where it has one, otherwise its config file.
   - Keep credentials out of tracked files. Prefer OAuth. For a token, use the credential source chosen in Step 4:
     - Secrets manager: the config holds a reference to the secret, never its value, and the secret is resolved when the server starts. Use the manager's own way of doing that (for example launching the server through its run command, or a secret reference in an environment variable). The user stores the token in the manager themselves; never ask them to paste it into the session.
     - Environment variable: reference it by name and tell the user where to set it.
     - If the harness or the server cannot resolve a reference at start-up, fall back to an environment variable the user fills from their manager, and say so.
     - If a server's config cannot avoid an inline secret, configure it at user level instead and say why.
   - Steps only the user can do (signing in through a browser, creating a token, approving an app in an admin console): walk them through one step at a time. Give the exact URL or command, say what to choose, wait for them to confirm, then carry on.
   - Verify it: the server connects and lists its tools. If the harness only loads new servers in a new session, say so and tell the user how to check.
6. Commit in the Home Repo. Pushing is the user's call.

Done when every row of the table is applied. Report each row's outcome, the branches created in each repo, each MCP server's state (verified, waiting on the user, or skipped), and anything skipped, with the reason.

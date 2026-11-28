---
name: setup-home-repo
description: Use to set up or refresh a Home Repo: inventory local repos, skills and agent docs, agree a plan, then write AGENTS.md pointers and move shared material in.
---

# Set up a Home Repo

A Home Repo is one git repo that holds shared skills, `AGENTS.md` and shared docs, and points at the user's other repos. Agent sessions run from it. This skill creates or populates one. Source: <https://www.aihero.dev/the-home-repo-pattern>.

Run it in the folder that holds the user's repos. Nothing in this skill depends on a particular machine or harness: discover every fact rather than assuming it. Re-running inside an existing Home Repo is safe: treat what is already there as the current state and plan only the difference.

## How to work

- Look up every fact yourself (filesystem, `git`, and the forge CLI matching each remote: `gh` for GitHub, `glab` for GitLab), using subagents for wide searches. Bring the user only decisions.
- Put decisions to the user in rounds. Number each question, give your recommended answer, and word it so "yes" accepts it. A question that depends on one still open waits for a later round.
- Until the plan is approved in Step 3, only read.
- Secrets stay where they are: leave `.env` and other secret files unread.

## Step 1: Inventory the repos

Find every git repo under the folder the session started in, skipping dependency folders (`node_modules`, `vendor`, `.venv`, `target`, build output). For each, record its path, remote, visibility (public or private) and last commit date.

In the first round, ask:

1. Which repos the Home Repo points at (recommend those with recent commits).
2. Where the Home Repo lives, and whether it is new or an existing repo (recommend a new private repo beside the others, unless the session already runs inside one).
3. Whether the Home Repo is personal or shared with a team.
4. Which file the harness loads at session start: `AGENTS.md`, `CLAUDE.md` or both (recommend what the setup shows).
5. If both `AGENTS.md` and `CLAUDE.md` are in play: how to keep them in sync. Recommend `AGENTS.md` as the single source of truth with `CLAUDE.md` as a symlink to it; the fallback is a one-line `CLAUDE.md` that points at `AGENTS.md`. One example of this pattern: a Home Repo whose `.claude/skills` is a symlink to its `.agents/skills`, so every harness reads one copy.

Done when every repo found is marked in or out, and the other questions are answered.

## Step 2: Inventory the shared material

Across the chosen repos and the user-level skill folders (such as `~/.claude/skills`, `~/.agents/skills`), list every skill (a folder with a `SKILL.md`), every `AGENTS.md` and `CLAUDE.md`, and every doc written for agents: coding standards, glossaries, ADRs.

Sort each item into exactly one bucket:

- **shared**: true across repos
- **duplicate**: the same item in several places; diff the copies and mark the newest
- **repo-specific**: about one repo's code, commands or domain
- **installed**: from a published skills repo or marketplace

Done when every item sits in exactly one bucket.

## Step 3: Agree the plan

Show a table of every item, where it is now, and its destination:

- shared and duplicate: move to the Home Repo, one copy, newest version
  - skills go to `.agents/skills/<name>/`
  - docs go to `docs/`
- repo-specific: stays in its repo
- installed: stays installed

Under it, show the Home Repo's `AGENTS.md`: a short intro, then an "Other Repos" section with one pointer per repo:

```md
<name> (<what it is>): <local path>. Clone from <remote> if missing.
```

Add a hint where a repo needs one, such as "read its AGENTS.md first". Past about 20 repos, group the pointers into one file per area under `repos/` and point at those files instead.

Settle open items in further rounds. Done when the user approves the table and the `AGENTS.md`.

## Step 4: Apply the plan

1. Create the Home Repo if it does not exist yet: `git init`, initial commit, private remote if the user wants one.
2. Write `AGENTS.md` in the Home Repo. Apply the decision from question 5 of Step 1: symlink `CLAUDE.md` to `AGENTS.md`, write `CLAUDE.md` as a one-line pointer to it, or write nothing extra if the harness loads `AGENTS.md` itself.
3. Copy each shared item in, keeping skill folders whole.
4. In each child repo, on a new local branch, remove the copies that moved. Repo-specific material stays.
5. Commit in the Home Repo. Pushing is the user's call.

Done when every row of the table is applied. Report each row's outcome, the branches created in each repo, and anything skipped, with the reason.

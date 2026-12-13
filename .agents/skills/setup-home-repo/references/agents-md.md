# Home Repo AGENTS.md templates

Open in Step 5 when drafting the Home Repo's `AGENTS.md`. It holds a short intro, then the sections below.

## Other Repos

One pointer per repo:

```md
<name> (<what it is>): <local path>. Clone from <remote> if missing.
```

Add a hint where a repo needs one, such as its default branch. Past about 20 repos, group the pointers into one file per area under `repos/` and point at those files instead.

## Working in another repo

```md
## Working in another repo

Before running a skill against a repo, work from that repo's directory and read its `AGENTS.md`. Its issue tracker and domain docs live in its own `docs/agents/`; if they are missing, run `setup-repo-workflow` there first.
```

## Memory

```md
## Memory

Read `memory/MEMORY.md` at the start of every session, and `memory/local/MEMORY.md` if it exists. Open a memory file when its index line is relevant to the task. Use the `remember` skill to add, update or remove memory.
```

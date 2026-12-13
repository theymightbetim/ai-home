---
name: setup-repo-workflow
description: "Configures a repo for the engineering skills: its issue tracker, triage label vocabulary and domain doc layout, written to docs/agents/ and an Agent skills block in AGENTS.md or CLAUDE.md. Use once per repo before first use of the other engineering skills, or to switch trackers."
disable-model-invocation: true
---

# Setup Repo Workflow

Scaffold the per-repo configuration that the engineering skills assume:

- **Issue tracker**: where issues live (GitHub, GitLab, Linear, Jira or local markdown out of the box; any other tracker described in prose)
- **Triage labels**: the strings used for the five canonical triage roles
- **Domain docs**: where `GLOSSARY.md` and ADRs live, and the consumer rules for reading them

This is a prompt-driven skill, not a deterministic script. Explore, present what you found, confirm with the user, then write.

## Process

### 1. Explore

Run `.agents/skills/setup-repo-workflow/scripts/detect` from the repo root (it takes an optional repo path). It prints the remote hosts, whether `AGENTS.md`/`CLAUDE.md` exist and whether `CLAUDE.md` is a symlink or one-line pointer to `AGENTS.md`, any existing `## Agent skills` block, `docs/adr/` and `src/*/docs/adr/` dirs, `docs/agents/` contents (this skill's prior output), `.scratch/` (a sign the local-markdown tracker is in use) and monorepo signals. No monorepo signals means single-context, which is almost every repo. Read any existing files it reports before proposing changes.

### 2. Present findings and ask

Summarise what's present and what's missing. Then take the sections in order. One section, one answer, then the next.

Lead each section with the recommended answer so the user can accept it in a word. Give a one-line explainer only when the choice genuinely branches; skip the section entirely when exploration already settled it (Section C when there's no monorepo).

**Section A: Issue tracker.**

> Explainer: The "issue tracker" is where issues live for this repo. Skills like `to-tickets`, `triage`, and `to-spec` read from and write to it. They need to know whether to call `gh issue create`, write a markdown file under `.scratch/`, or follow some other workflow you describe. Pick the place you actually track work for this repo.

Default posture: propose the tracker matching the `git remote` host (GitHub or GitLab), unless `detect` reports tracker keys (`ABC-123`) in branch names or commits, which point at Linear or Jira. Either way, ask: the tracker and the forge are separate choices. Offer:

- **GitHub**: issues live in the repo's GitHub Issues (uses the `gh` CLI)
- **GitLab**: issues live in the repo's GitLab Issues (uses the [`glab`](https://gitlab.com/gitlab-org/cli) CLI)
- **Linear**: issues live in a Linear team (Linear MCP server, or the `linear` CLI); ask for the team and its key
- **Jira**: issues live in a Jira project (Atlassian MCP server, or `acli`); ask for the site and project key
- **Local markdown**: issues live as files under `.scratch/<feature>/` in this repo (good for solo projects or repos without a remote)
- **Other**: ask how work is tracked, then write the tracker doc so it covers every operation the skills use, under the same headings as the GitHub template: create, read, list, comment, label (including creating a missing label), close, sub-issue, native blocking, and a "Wayfinding operations" section. Add the forge's pull/merge request commands (`gh pr` / `glab mr`), since the tracker doc is the only place they are recorded.

For Linear and Jira, fill every `<placeholder>` in the template, check that the MCP server or CLI is authenticated (read one issue), and record whether the forge integration closes tickets on merge.

Record the choice in `docs/agents/issue-tracker.md`. The GitHub and GitLab templates carry a "PRs as a request surface" flag, defaulted **off**. Leave it off and don't raise it: a user who wants external PRs in the triage queue can flip the flag in the file later.

A GitHub or GitLab tracker needs a reachable repo. When the user picks one and no `git remote` points at that host, get the repo URL from them and wire it up (`git init` if needed, `git remote add origin <url>`) before going further. Done when `gh repo view` / `glab repo view` prints the project from inside this directory; if it can't, stop and tell the user what's missing.

**Section B: Triage label vocabulary.** `to-spec` and `to-tickets` apply the `ready-for-agent` label, and a `triage` skill, if installed, uses all five, so this section always runs.

Ask exactly one question:

> Do you want to keep the default triage labels? (recommended: **yes**)

The defaults are the five canonical roles, each label string equal to its name: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. On **yes**, write them as-is. Only if the user says no, usually because their tracker already uses other names (e.g. `bug:triage` for `needs-triage`) or models triage as workflow state (Linear's Triage stage, Jira statuses), collect the overrides, marking each as a label or a state, so `triage` applies existing labels instead of creating duplicates.

**Section C: Domain docs.** Default to **single-context** (one `GLOSSARY.md` + `docs/adr/` at the repo root). This fits almost every repo; write it without asking.

Offer **multi-context** (a root `GLOSSARY-MAP.md` pointing to per-context `GLOSSARY.md` files) only when exploration found monorepo signals. Then confirm which layout they want.

### 3. Confirm and edit

Show the user a draft of:

- The `## Agent skills` block to add to whichever of `CLAUDE.md` / `AGENTS.md` is being edited (selection rules below)
- The contents of `docs/agents/issue-tracker.md`, `docs/agents/domain.md`, and `docs/agents/triage-labels.md`

Let them edit before writing.

### 4. Write

**Pick the file to edit:**

- If `CLAUDE.md` exists and is not a symlink to, or a one-line pointer at, `AGENTS.md`, edit it.
- Otherwise, if `AGENTS.md` exists, edit it.
- If neither exists, ask the user which one to create; don't pick for them.

Never create `AGENTS.md` when `CLAUDE.md` already exists (or vice versa); always edit the one that's already there.

If an `## Agent skills` block already exists in the chosen file, update its contents in-place rather than appending a duplicate. Don't overwrite user edits to the surrounding sections.

The block:

```markdown
## Agent skills

### Issue tracker

[one-line summary of where issues are tracked]. See `docs/agents/issue-tracker.md`.

### Triage labels

[one-line summary of the label vocabulary]. See `docs/agents/triage-labels.md`.

### Domain docs

[one-line summary of layout: "single-context" or "multi-context"]. See `docs/agents/domain.md`.
```

On GitHub or GitLab, create each configured label the tracker lacks (`gh label create` / `glab label create`); on another tracker, use the label operation from its tracker doc. Roles mapped to a state need no label.

Then write the docs files using these seed templates as a starting point; open the one matching each choice:

- [references/issue-tracker-github.md](references/issue-tracker-github.md): GitHub issue tracker
- [references/issue-tracker-gitlab.md](references/issue-tracker-gitlab.md): GitLab issue tracker
- [references/issue-tracker-local.md](references/issue-tracker-local.md): local-markdown issue tracker
- [references/issue-tracker-linear.md](references/issue-tracker-linear.md): Linear issue tracker
- [references/issue-tracker-jira.md](references/issue-tracker-jira.md): Jira issue tracker
- [references/triage-labels.md](references/triage-labels.md): label mapping
- [references/domain.md](references/domain.md): domain doc consumer rules + layout

For "other" issue trackers, write `docs/agents/issue-tracker.md` from scratch using the user's description.

### 5. Done

Tell the user the setup is complete and which engineering skills will now read from these files. Mention they can edit `docs/agents/*.md` directly later; re-running this skill is only necessary if they want to switch issue trackers or restart from scratch.

---
Adapted from `setup-matt-pocock-skills` in [mattpocock/skills](https://github.com/mattpocock/skills) (MIT).

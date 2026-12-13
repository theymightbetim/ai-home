# Issue tracker: Linear

Issues and specs for this repo live in Linear, team `<TEAM>` (key `<KEY>`, so issues read `<KEY>-123`). Code and pull/merge requests live on `<forge>`. Use the Linear MCP server when it is connected; otherwise the `linear` CLI (`linear auth login` once). Tools accept identifiers like `<KEY>-123`, team names and `me`, so no ID lookups are needed first.

## Conventions

- **Create an issue**: MCP `save_issue` with `team: <TEAM>`, `title`, `description` (Markdown with real newlines). CLI: `linear issue create --team <KEY> --title "..." --description-file <path> --no-interactive`. Before creating, check for a duplicate with `list_issues` (query) or `linear issue query --search "..."`.
- **Read an issue**: MCP `get_issue <KEY>-123`, then `list_comments` for the discussion (`get_issue` omits it). CLI: `linear issue view <KEY>-123 --json`.
- **List issues**: MCP `list_issues` with `team`, `state`, `label`, `assignee` filters; follow `cursor` while `hasNextPage`. CLI: `linear issue query --team <KEY> --label <label> --state <state> --json`.
- **Make an issue a sub-issue of a parent**: native. MCP `save_issue` with `parentId: <KEY>-<parent>`; CLI `--parent <KEY>-<parent>` on create or update.
- **Blocking**: Linear's **native "blocked by" relation**, shown in the issue sidebar. MCP `save_issue` with `blockedBy: ["<KEY>-<blocker>"]` (append-only); CLI `linear issue relation add <KEY>-<child> blocked-by <KEY>-<blocker>`. A ticket is unblocked when every blocker is in a completed or canceled state.
- **Count open blockers**: MCP `get_issue` lists relations; CLI `linear issue relation list <KEY>-<n>`. Count blockers whose state type is not `completed` or `canceled`.
- **Comment on an issue**: MCP `save_comment` with `issueId`; CLI `linear issue comment add <KEY>-123 --body-file <path>`.
- **Apply / remove labels**: MCP `save_issue` with `addLabels` / `removeLabels` (never `labels`, which replaces the whole set). Labels are team- or workspace-scoped: check with `list_issue_labels`, create a missing one with `save_issue_label` or `linear label create --name "<name>" --team <KEY>`.
- **Close**: comment the explanation, then move the issue to the team's completed state (`save_issue` with `state: "Done"`, or `linear issue update <KEY>-123 --state completed`). Use the canceled state for won't-do. State names differ per team: `list_issue_statuses` shows them.
- **Pull/merge requests**: `<gh pr … | glab mr …>`. Put the Linear identifier in the branch name (`linear issue id` prints it for the current branch) and in the PR/MR body as `Fixes <KEY>-123`. With Linear's `<forge>` integration on, opening the PR moves the issue to started and merging moves it to done, so don't close it by hand as well.

## When a skill says "publish to the issue tracker"

Create a Linear issue in team `<TEAM>`.

## When a skill says "fetch the relevant ticket"

Read it as in **Read an issue** above, comments included.

## Wayfinding operations

Used by `/wayfinder`. The **map** is a Linear issue; tickets are its **sub-issues**.

- **Labels**: before charting the first map, create a single-select label group `wayfinder` (`save_issue_label` with `isGroup: true`) and its children `wayfinder:map`, `wayfinder:research`, `wayfinder:prototype`, `wayfinder:grilling` and `wayfinder:task` (`parent: wayfinder`), skipping any that exist. Single-select means an issue carries exactly one type. Flat labels with the same names work where groups aren't wanted.
- **Map**: an issue labelled `wayfinder:map`, holding the map body (Destination, Notes, Decisions so far, Not yet specified, Out of scope).
- **Child ticket**: a sub-issue of the map, labelled with its `wayfinder` type. Once claimed, assigned to the driving dev.
- **Blocking**: see **Blocking** under Conventions.
- **Frontier query**: `list_issues` with `parentId: <map>` (or `linear issue query` filtered to the map's sub-issues), keep open, unassigned ones with no open blocker; first in the map's manual order wins.
- **Claim**: `save_issue` with `assignee: "me"` (CLI `linear issue update <KEY>-<n> --assignee self`), the session's first write.
- **Resolve**: comment the answer, move the issue to completed, then append a context pointer (gist + link) to the map's Decisions-so-far with `save_issue` `patch`.

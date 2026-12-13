# Issue tracker: Jira

Issues and specs for this repo live in Jira project `<KEY>` on `<site>.atlassian.net`. Code and pull/merge requests live on `<forge>`. Use the Atlassian MCP server when it is connected (pass the site host as `cloudId`); otherwise the Atlassian CLI (`acli jira workitem …`) or the REST API. Workflows, issue types and link types are configured per site: confirm each name below against this project before relying on it.

## Conventions

- **Create an issue**: MCP `createJiraIssue` with `projectKey: <KEY>`, `issueTypeName: <Story|Task|Bug>`, `summary`, `description` (Markdown).
- **Read an issue**: MCP `getJiraIssue <KEY>-123`; for more than 20 comments, page with `listJiraIssueComments`.
- **List issues**: MCP `searchJiraIssuesUsingJql`, e.g. `project = <KEY> AND statusCategory != Done AND labels = ready-for-agent`; page with `nextPageToken` until `isLast`.
- **Make an issue a child of a parent**: set the **parent** field to the map or spec issue (an Epic in company-managed projects; any higher-level type in team-managed ones). Don't use Sub-task: it is a separate issue type that can't carry its own children or most board behaviour.
- **Blocking**: Jira's native **issue link** of type `Blocks` ("blocks" / "is blocked by"), shown on both issues. Create it through `discover` → the issue-link operation, or REST `POST /rest/api/3/issueLink` with `type.name: "Blocks"`, `inwardIssue: <blocked>`, `outwardIssue: <blocker>`. A ticket is unblocked when every blocker's status category is Done.
- **Count open blockers**: read the issue's `issuelinks` and count `Blocks` inward links whose issue is not in status category Done.
- **Comment on an issue**: MCP `addOrEditJiraIssueComment`.
- **Apply / remove labels**: MCP `editJiraIssue` with the full `labels` list (it sets, not appends: read first, then send the merged list). Labels need no creation step and cannot contain spaces.
- **Close**: comment the explanation, then `transitionJiraIssue` to the project's done transition. Transition IDs and names differ per workflow: list them for the issue first. Use the won't-do resolution or status the project defines.
- **Pull/merge requests**: `<gh pr … | glab mr …>`. Put the key in the branch name and in the PR/MR title or body (`<KEY>-123`). Jira links the PR through its `<forge>` integration but does not transition the issue unless the project has automation or smart commits set up (`<KEY>-123 #done`); record which here.

## When a skill says "publish to the issue tracker"

Create a Jira issue in project `<KEY>`.

## When a skill says "fetch the relevant ticket"

Read it as in **Read an issue** above, comments included.

## Wayfinding operations

Used by `/wayfinder`. The **map** is a Jira issue; tickets are its children through the parent field.

- **Labels**: `wayfinder:map`, `wayfinder:research`, `wayfinder:prototype`, `wayfinder:grilling`, `wayfinder:task` (no creation step needed).
- **Map**: an Epic (or the project's top-level type) labelled `wayfinder:map`, holding the map body.
- **Child ticket**: a Task whose parent is the map, labelled with its `wayfinder:` type. Once claimed, assigned to the driving dev.
- **Blocking**: see **Blocking** under Conventions.
- **Frontier query**: JQL `parent = <map> AND statusCategory != Done AND assignee IS EMPTY ORDER BY rank`, then drop any with an open blocker; first by rank wins.
- **Claim**: `editJiraIssue` setting `assignee` to the driving dev's accountId (`atlassianUserInfo`), the session's first write.
- **Resolve**: comment the answer, transition to done, then append a context pointer (gist + link) to the map's Decisions-so-far.

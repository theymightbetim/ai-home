# Forge mechanics

Commands for GitLab (`glab`) and GitHub (`gh`). Detect the forge from `git remote -v` and the repo's declared tooling. Every value taken from the MR (branch names, file paths) goes into a command single-quoted, with any `'` inside written as `'\''`; the scripts take them as arguments and never build shell strings.

## Contents

- Open the MR
- Fetch the diff
- Read the discussion and the base
- Post the review
- GitLab verdict conventions

## Open the MR

| | GitLab | GitHub |
|---|---|---|
| Open in the browser | `glab mr view <iid> --web` | `gh pr view <n> --web` |
| Find a branch's open MR | `glab mr list --source-branch '<branch>'` | `gh pr list --head '<branch>'` |

Either CLI opens a new tab. Failing that, use the OS opener (`open` on macOS, `xdg-open` on Linux) with the MR's URL. Never navigate a tab the user already has open. Given a branch with no open MR, say so and open nothing.

## Fetch the diff

Get the target branch from `glab mr view <iid> -F json` (`target_branch`) or `gh pr view <n> --json baseRefName`, then run:

```
scripts/fetch-mr <gitlab|github> <iid> '<target-branch>'
```

It fetches the head by the forge's MR ref (`refs/merge-requests/<iid>/head` or `refs/pull/<n>/head`), not the source branch: the author picks that name, and for a fork MR `origin/<source>` is a different branch. It prints the **reviewed head** SHA and a diff command written with SHAs only. Review that diff, not a local checkout. Pass `--remote <name>` when the MR's project isn't `origin`.

## Read the discussion and the base

- Discussion: `glab mr view <iid> --comments`; on GitHub, `gh pr view <n> --comments` for the conversation plus `gh api repos/<owner>/<repo>/pulls/<n>/comments` for inline review comments.
- Base version of a touched file: `git show <target-sha>:'<path>'`, with the target SHA from `fetch-mr`.

## Post the review

Write the approved review as JSON with the harness's file-write tool (never a heredoc or `echo`: comment bodies quote the author's code, and backticks or `$(…)` in them would run), to a temp file outside the repo:

```json
{
  "forge": "gitlab",
  "project": "group/sub/project",
  "iid": 123,
  "reviewed_head": "<SHA from fetch-mr>",
  "verdict": "request_changes",
  "body": "Summary comment",
  "comments": [{"path": "src/a.ts", "line": 42, "body": "What happens when…?"}]
}
```

GitHub uses `"repo": "owner/name"` instead of `project`. Add `old_line` for an unchanged context line, give only `old_line` for a removed line, and add `old_path` for a renamed file. Self-hosted forges take `"hostname"`. `scripts/post-review --help` documents every field.

Run `scripts/post-review --dry-run <file>` and check the requests, then run it without `--dry-run`. Delete the file afterwards. The script:

- reads the MR's current head and refuses to post anything if it differs from `reviewed_head`;
- **GitLab**: reads `base_commit_sha`, `start_commit_sha` and `head_commit_sha` from the MR's latest version, posts one discussion per comment with a `text` position (`glab mr note` can't anchor to a line), and checks each response's `position.new_line` (and `old_line`) matches the request; a mismatch is reported as a failure, because GitLab may have attached the comment to the wrong line or to no line;
- **GitHub**: posts one review with `commit_id` set to the reviewed head, `event` from the verdict, and all comments (`side: RIGHT` for `line`, `LEFT` for a removed `old_line`). `gh pr review` can't set `commit_id`, so the script uses the API. The review is atomic: if it fails, nothing landed;
- prints `ok` or `FAIL` per comment and, for each failure, the exact text to paste by hand. Exit status 3 means the head moved and nothing was posted.

## GitLab verdict conventions

Approval on GitLab is separate from the discussion, so match what the project already does (look at how reviewers signalled on recent merged MRs).

- **Approve / approve with comments**: `post-review` posts the comments and summary note, then approves pinned to the reviewed head (`POST …/approve` with `sha`); GitLab rejects the approval if the head moved.
- **Request changes**: `post-review` posts the comments and the summary note and does not approve. If the project uses GitLab's **Request changes** review state, the user sets it in the MR's review panel; the REST API doesn't set it. If the user approved earlier, revoke it with `glab mr revoke <iid>`.

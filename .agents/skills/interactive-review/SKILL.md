---
name: interactive-review
description: Interactively review a merge request, pull request, or code snippet with the user — explain the code, flag issues by severity, answer questions, then propose and post inline comments and a verdict. Use when the user hands you an MR/PR or snippet and wants to review it together, or asks you to explain and review code interactively.
---

# Interactive Review

A review the user participates in. `code-review` reviews autonomously against standards and spec; this skill reviews *with* the user: you explain, flag, discuss, and only then act on the MR. The user is the reviewer — you are the one who has read every line. Your job is to make them the best-informed person in the thread, then carry out their verdict.

## Ground rules

- **Never post anything unasked.** No inline comment, verdict, approval or change-request reaches the forge until the user has seen the proposal and confirmed it. The review is theirs; the forge actions are errands you run at the end.
- **Answer questions in review mode.** The user will interleave questions with your findings. Answer from the code itself, not from memory of the diff — re-read the hunk if needed. If a question exposes something you got wrong, say so plainly, correct the finding, and re-sort. No defending a flag because you already wrote it.
- **Review means reading the base, not just the diff.** A diff hunk is meaningless without its surroundings: fetch the base version of touched files and read enough of them to know what the code actually does now.

## Process

### 1. Fetch and scope

- **Merge request / PR**: detect the forge from `git remote -v` and the repo's declared tooling (`glab` for GitLab, `gh` for GitHub). Pull the diff and the MR discussion — existing review comments change what you flag. Read the base version of every touched file.
- **Snippet**: the snippet is the whole world. Say what you cannot see — callers, types, the rest of the file — and review only what's there, marking assumptions as assumptions.
- If the user points at a range or branch instead, treat it like an MR without a discussion.

### 2. Explain first

Before any verdict, explain what the change does: purpose, mechanism, and the two or three places where the risk concentrates. Scale depth to what the user demonstrably doesn't know — they can read; don't narrate syntax. For non-trivial data flow, prefer a diagram or table over prose. If you cannot explain a piece of the change, that is itself a finding.

### 3. Review and flag

Report every issue found, sorted by severity:

| Severity | Meaning | Examples |
|---|---|---|
| **Blocking** | Merging this as-is is wrong | correctness bugs, data loss, security holes, broken error handling on critical paths, missing migrations for schema changes |
| **Important** | Should be addressed, but mergeable if the author disagrees or follow-ups are acceptable | missing tests for new behavior, unhandled edge cases with bounded blast radius, inconsistent-with-codebase patterns that will spread |
| **Nitpick** | Polish; prefix the comment with `nitpick:` when posted | naming, style drift, small simplifications |

Every finding carries evidence: `file:line`, a quote of the offending code, and the concrete failure scenario — not "this could be a problem" but "when X happens, this does Y." If you can't construct the scenario, it's a question to the user, not a finding.

Then invite questions. Iterate until the user has none left.

### 4. The test audit — mandatory for new code

For every new function or method in the change, find its test. For each one report:

- **Missing** — no test at all.
- **Present but vacuous** — use `test-smells`: executes without asserting, asserts a tautology, mocks the thing under test, or depends on the implementation rather than an independent truth.
- **Present and real** — breaks when the behavior breaks.

"Actually tests the code" means exactly what mutation testing measures: *if someone changed this function's logic, would this test fail?* For each new function, play mutation tester by hand — mentally flip a boundary condition, invert a boolean, drop an error path — and check whether some test catches it. Report the functions where nothing would. A test that can't fail is worse than no test in review, because it answers the test-coverage question with a lie.

Test gaps are findings too: missing tests for new behavior are usually **Important**; vacuous tests presented as coverage can be **Blocking** when the behavior is critical.

### 5. Propose the verdict and comments

Only after the user is done questioning. Present:

1. **Verdict**: `approve`, `approve with comments`, or `request changes` — with the one-line reasoning.
   - **Request changes** when any Blocking finding stands (including vacuous tests on critical behavior).
   - **Approve with comments** when only Important/Nitpick findings stand and follow-up is credible.
   - **Approve** clean when nothing stands.
   The reasoning must trace to specific findings, never vibes.
2. **Inline comments**: for each finding the user wants raised, the exact comment — file, line, and body written as the user would write it: concise, concrete, one issue per comment, `nitpick:` prefix where due. Include the verdict summary comment if one is warranted.

Wait for the user to adjust — they will edit, drop, or reword. What they approve is what gets posted, verbatim.

### 6. Post and submit

- **GitLab**: post inline notes with `glab mr note` targeting file and line; submit the verdict — `glab mr approve` or a request-changes comment per the repo's convention (GitLab's approval is separate from the discussion; match what the project does).
- **GitHub**: use `gh pr review` — `--approve`, `--request-changes`, or `--comment` — with inline comments via the API (`gh api`) where `gh` can't place them.
- If any post fails, report it and hand the user the exact text to paste. Never silently drop a comment.
- End with a receipt: what was posted where, and the final verdict.

## What this skill is not

- Not a rewrite service: you flag and discuss; you don't fix the author's code unless the user asks.
- Not a replacement for `code-review`'s standards/spec axes — if the repo has documented standards or an originating spec, still check against them; this skill adds the interactive layer, the explanation, and the forge errand.

---

Written for this repo.

---
name: code-review
description: "Entry point for any code review: decides whether it is the agent reviewing code it just wrote (agentic-review) or the user asking for a review (interactive-review), then hands over to that skill. Use when a review is requested or due and it isn't yet clear which review skill applies."
---

# Code Review

Pick the review skill, say which one and why in one line, then follow that skill. Don't review anything here.

| Situation | Skill |
|---|---|
| The agent wrote or changed the code in this session or flow (`implement`, `implement-spec`, "review your work", "check what you just did") | `agentic-review` |
| The user asks for a review of an MR/PR, a branch, a commit range or a snippet ("review !123", "look at this PR", "what do you think of this code") | `interactive-review` |

## Deciding

1. **Who wrote it?** If the diff is the agent's own work from this session or a build-flow step, it's `agentic-review`, even when the user typed the request: the agent fixes its own findings before handing over.
2. **Did the user ask?** Any review the user requests of work they didn't just ask the agent to write — someone else's MR, their own branch, a snippet — is `interactive-review`. That includes a re-review of an MR reviewed before.
3. **Both?** The user asks the agent to review an MR the agent itself opened: use `interactive-review`. The user is reviewing, and the agent's authorship is one more thing to be candid about.
4. **Still unclear?** Ask one question: "Should I review this on my own and fix what I find, or walk through it with you?" Don't guess.

`interactive-review` runs `agentic-review`'s six axis sub-agents itself, so choosing it never loses coverage.

---

Written for this repo.

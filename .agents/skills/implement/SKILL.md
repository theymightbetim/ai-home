---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

Use the `tdd` skill where possible, at the seams the spec or tickets agreed.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Commit your work to the current branch.

Then use the `agentic-review` skill with the branch's base as the fixed point (`git merge-base HEAD <default-branch>`). It fixes the in-scope findings, commits, and hands the user what it left.

---
Adapted from `implement` in [mattpocock/skills](https://github.com/mattpocock/skills) (MIT).

---
name: code-review
description: "Review the changes since a fixed point (commit, branch, tag, or merge-base), or a merge request, along six axes: Standards (does the code follow this repo's documented coding standards?), Readability (is it DRY, clear and free of code smells?), Spec (does it match what the originating issue/spec asked for?), Security (does it open a vulnerability?), Risk (what else could this change break, and how far would it reach?) and Tests (are the tests useful, non-redundant and complete enough to catch a regression?). Opens the merge request in the user's browser so they can review alongside, runs each review in its own parallel sub-agent and reports them side by side. Use when the user wants to review a branch, a PR or MR, work-in-progress changes, or asks to \"review since X\"."
---

Six-axis review of the diff between `HEAD` and a fixed point the user supplies:

- **Standards**: does the code conform to this repo's documented coding standards?
- **Readability**: is the code DRY, clearly named and simple enough to change safely?
- **Spec**: does the code faithfully implement the originating issue / spec?
- **Security**: does the change introduce a vulnerability someone could reach?
- **Risk**: what outside the diff depends on what changed, and what breaks if the change is wrong?
- **Tests**: would the tests catch this change breaking, and is every test in the diff worth keeping?

Every axis runs as a **parallel sub-agent** so they don't pollute each other's context, then this skill aggregates their findings. Start every sub-agent with a fresh context window. Meanwhile the user reads the merge request in their own browser (step 1b).

The issue tracker should have been provided to you. If not, tell the user to run `/setup-repo-workflow`.

## Process

### 1. Pin the fixed point

Whatever the user said is the fixed point (a commit SHA, branch name, tag, `main`, `HEAD~5`, etc.). If they didn't specify one, ask for it.

When the user gives a merge request (a URL or `!123`), its target branch is the fixed point and its source branch is `HEAD`: fetch both (`git fetch origin <source> <target>`) and diff `origin/<target>...origin/<source>`. Review the MR's latest head, not a stale local checkout.

Capture the diff command once: `git diff <fixed-point>...HEAD` (three-dot, so the comparison is against the merge-base). Also note the list of commits via `git log <fixed-point>..HEAD --oneline`.

Before going further, confirm the fixed point resolves (`git rev-parse <fixed-point>`) and the diff is non-empty. A bad ref or empty diff should fail here, not inside six parallel sub-agents.

### 1b. Open the merge request for the user

The user reviews alongside the sub-agents, so open the merge request in their browser now, before the sub-agents start: `glab mr view <iid> --web`, or the OS opener (`open` on macOS, `xdg-open` on Linux) with its URL. When the user gave a branch rather than an MR, look up its open MR (`glab mr list --source-branch <branch>`) and open that. If there is none, say so and carry on; don't open anything else in its place. Open a new tab; never navigate a tab the user already has open.

### 2. Identify the spec source

Look for the originating spec, in this order:

1. Issue references in the commit messages or branch name (`#123`, `Closes #45`, tracker keys such as `ABC-123`), fetched via the workflow in the tracker doc.
2. A path the user passed as an argument.
3. A spec file under `docs/`, `specs/`, or `.scratch/` matching the branch name or feature.
4. If nothing is found, ask the user where the spec is. If they say there isn't one, the **Spec** sub-agent will skip and report "no spec available".

### 3. Gather each axis's sources

**Standards:** search the repo for every file that documents how code should be written. When `CODING_STANDARDS.md` or `CONTRIBUTING.md` exists, it must be on the list.

**Readability:** always carries the **smell baseline** below: a fixed set of Fowler code smells (_Refactoring_, ch.3) that applies even when a repo documents nothing. Two rules bind it:

- **The repo overrides.** A documented repo standard always wins; where it endorses something the baseline would flag, suppress the smell. Pass the Standards source list to this sub-agent too, so it can check.
- **Always a judgement call.** Each smell is a labelled heuristic ("possible Feature Envy"), never a hard violation. Skip anything tooling already enforces.

Each smell reads *what it is* → *how to fix*; match it against the diff:

- **Mysterious Name**: a function, variable, or type whose name doesn't reveal what it does or holds. → rename it; if no honest name comes, the design's murky.
- **Duplicated Code**: the same logic shape appears in more than one hunk or file in the change, or the change re-implements a helper the repo already has. → extract the shared shape, or call the existing helper.
- **Feature Envy**: a method that reaches into another object's data more than its own. → move the method onto the data it envies.
- **Data Clumps**: the same few fields or params keep travelling together (a type wanting to be born). → bundle them into one type, pass that.
- **Primitive Obsession**: a primitive or string standing in for a domain concept that deserves its own type. → give the concept its own small type.
- **Repeated Switches**: the same `switch`/`if`-cascade on the same type recurs across the change. → replace with polymorphism, or one map both sites share.
- **Shotgun Surgery**: one logical change forces scattered edits across many files in the diff. → gather what changes together into one module.
- **Divergent Change**: one file or module is edited for several unrelated reasons. → split so each module changes for one reason.
- **Speculative Generality**: abstraction, parameters, or hooks added for needs the spec doesn't have. → delete it; inline back until a real need shows.
- **Message Chains**: long `a.b().c().d()` navigation the caller shouldn't depend on. → hide the walk behind one method on the first object.
- **Middle Man**: a class or function that mostly just delegates onward. → cut it, call the real target direct.
- **Refused Bequest**: a subclass or implementer that ignores or overrides most of what it inherits. → drop the inheritance, use composition.

**Security:** `security-and-hardening/references/shared/security-checklist.md` (sibling skill folder).

**Risk:** the lens checklists the diff calls for, from the sibling skill folders:

- I/O, retries, queues, cross-service calls or new endpoints → `observability-and-instrumentation/references/shared/observability-checklist.md`
- queries, caching, hot paths, bundle or asset changes → `performance-optimization/references/shared/performance-checklist.md`
- UI that renders in a browser → the Verification list in `browser-testing-with-devtools/SKILL.md`

Lens items are judgement calls, unless the repo documents them as standards.

**Tests:** `test-smells/SKILL.md` (sibling skill folder), plus the repo's documented testing conventions from the Standards source list.

### 4. Spawn all six sub-agents in parallel

Issue every sub-agent call together, in the foreground, and aggregate the reports they return. Each prompt includes the full diff command and commit list, plus the sources below. Each brief names what belongs to another axis, so findings aren't reported twice.

**Standards sub-agent prompt:**

- The standards-source files from step 3.
- The brief: "Report, per file/hunk where relevant, every place the diff violates a documented standard: cite the standard (file + the rule) and quote the hunk. Mark each as a hard violation or a judgement call. Skip anything tooling enforces. Leave general readability, security and risk to other reviewers. Under 400 words."

**Readability sub-agent prompt:**

- The smell baseline from step 3, pasted in full (the sub-agent has no other access to it), and the standards-source file list.
- The brief: "Report where the diff is harder to read or change than it needs to be: (a) duplication, including logic the repo already has a helper for (search for it and name the helper); (b) names that hide what something does or holds; (c) needless complexity, dead code, or comments that restate the code; (d) any baseline smell, named and with the hunk quoted. Every finding is a judgement call; a documented repo standard overrides the baseline. Leave documented-standard breaches, security and risk to other reviewers. Under 400 words."

**Spec sub-agent prompt:**

- The path or fetched contents of the spec.
- The brief: "Report: (a) requirements the spec asked for that are missing or partial; (b) behaviour in the diff that wasn't asked for (scope creep); (c) requirements that look implemented but where the implementation looks wrong. Quote the spec line for each finding. Under 400 words."

If the spec is missing, skip the Spec sub-agent and note this in the final report.

**Security sub-agent prompt** (use the harness's security-specialist agent type when it has one):

- The security checklist from step 3.
- The brief: "Find vulnerabilities this diff introduces or leaves reachable: injection, broken authentication or authorisation, unsafe handling of untrusted input or output, secrets in code or logs, unsafe deserialisation, SSRF, path traversal, risky new dependencies, and prompt injection where LLM output is acted on. For each finding give the file and line, who can reach it and how, what they gain, and the fix. Trace each path from its entry point; report only paths you traced, and label anything you couldn't confirm as unverified. Say 'no findings' when there are none rather than padding. Leave non-security bugs to other reviewers. Under 400 words."

**Risk sub-agent prompt:**

- The lens checklists from step 3.
- The brief: "Research what outside this diff depends on what it changes, and what breaks if the change is wrong. Look beyond the diff: (a) callers and consumers of every changed exported function, type, API response, event, schema or config key (use the language server or search, and name them); (b) data already stored or work already in progress that the new code reads differently (legacy rows, queued jobs, older clients, approvals or retries recorded before deploy); (c) shared code whose change reaches unrelated features; (d) deploy, rollout and rollback: feature flags, migrations, ordering between services, whether a revert is clean. For each risk give what changes, who or what is affected (with file references), how likely and how bad, and the mitigation or check that would catch it. End with an overall blast radius: contained, moderate or wide. Leave code style, spec fit, security and test quality to other reviewers. Under 400 words."

**Tests sub-agent prompt:**

- The `test-smells` skill and the repo's testing conventions from step 3.
- The brief: "Judge the tests in and around this diff. Report: (a) useless tests: ones that pass whether or not the code works (asserting a mock, an echo of the input, a tautology, only 'does not throw', or nothing at all); (b) bad tests: flaky timing, order dependence, over-mocking that hides the real behaviour, assertions on wording or implementation details rather than outcomes, tests that would break on a harmless refactor; (c) redundant tests: ones that duplicate another test's coverage at the same layer, or check the same thing at several layers for no reason; (d) incomplete testing: changed behaviour with no test, edge cases and error paths the change introduces but nothing exercises, and paths outside the diff that the change reaches with no test (name each and the case to add). For a test the diff added, say whether it would fail if the change were reverted; if you can run it cheaply, do, and say so. Quote the test name and file for each finding. Leave production-code style, security and spec fit to other reviewers. Under 400 words."

### 5. Aggregate

Present the reports under `## Standards`, `## Readability`, `## Spec`, `## Security`, `## Risk` and `## Tests` headings, verbatim or lightly cleaned. Do **not** merge or rerank findings, because the axes are deliberately separate (see _Why separate axes_). Where two axes report the same issue, keep it under the axis it belongs to most and drop the copy.

End with a one-line summary: total findings per axis, the worst issue _within each axis_ (if any), and Risk's blast radius rating. Don't pick a single winner across axes: that's the reranking the separation exists to prevent.

### 6. Leaving comments on the merge request

Post comments only when the user asks, and only for the findings they pick. Write each one as a question rather than a verdict: the author knows context the review doesn't, and a question invites that context instead of a defence.

- Ask about the outcome, then show the evidence: "What happens to a policy approved before this deploys? `labels` is `undefined` here, so…" rather than "This publishes an empty list."
- Suggest a fix as an option: "Could we…?" or "Would it work to…?", not "Change this to…".
- Keep the evidence concrete (file, line, the case you traced), so the question has a clear answer.
- Leave severity labels (Blocking, Should fix, Nitpick) out of the comment unless the user wants them.
- State a fact plainly only when it is verified and not open to interpretation, such as a failing test or a reproduced error.

## Why separate axes

A change can pass one axis and fail another:

- Code that follows every standard but implements the wrong thing → **Standards pass, Spec fail.**
- Code that does exactly what the issue asked but breaks the project's conventions → **Spec pass, Standards fail.**
- Clean, correct code that lets an unauthenticated caller reach another tenant's data → **Readability pass, Security fail.**
- A correct, well-written fix to one endpoint that changes a shared helper's output for every other caller → **Spec pass, Risk fail.**
- A correct change whose new test only asserts that a mock was called, so it still passes with the change reverted → **Spec pass, Tests fail.**

Reporting them separately stops one axis from masking another.

---
Adapted from `code-review` in [mattpocock/skills](https://github.com/mattpocock/skills) (MIT).

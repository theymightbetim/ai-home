# Skills

Each folder here is a skill: a `SKILL.md` that tells the coding agent how to do one kind of job. You don't need to read them to use them. Name the skill (`/to-spec`, "use the grilling skill") or just describe the job ("review this MR with me", "this test is flaky"), and the agent picks the matching skill from its description.

This file is for you, the human operator: what each skill is for and what you get back.

## How the main skills fit together

```mermaid
flowchart LR
  idea[Idea or problem] --> grilling
  grilling --> to-spec
  idea --> wayfinder
  wayfinder --> to-spec
  to-spec --> to-tickets
  to-tickets --> implement-spec
  to-spec --> implement
  implement-spec --> agentic-review
  implement --> agentic-review
  agentic-review --> pr
  pr --> mr[Merge request]
  mr --> interactive-review
  ask[You ask for a review] --> code-review
  code-review -->|agent's own work| agentic-review
  code-review -->|your request| interactive-review
```

## One-time setup

| Skill | Use it when | What you get |
|---|---|---|
| `setup-home-repo` | Setting up or refreshing this Home Repo | An inventory of your local repos, skills, agent docs, memory and MCP servers, an agreed plan, then `AGENTS.md` pointers, shared material moved in, seeded memory and the MCP servers you chose installed |
| `setup-repo-workflow` | Before first using the engineering skills in a repo | The repo's issue tracker, triage labels and domain-doc layout configured. Other skills ask you to run this if it's missing |

## Thinking and planning

| Skill | Use it when | What you get |
|---|---|---|
| `grilling` | You want a plan, decision or idea stress-tested ("grill me") | A relentless interview, one question at a time, until the weak spots are found |
| `grill-with-docs` | The same, and you want the outcome written down | `grilling` plus `domain-modeling`: terms land in `GLOSSARY.md` and decisions in ADRs as they settle |
| `domain-modeling` | Discussing what things are called, or recording a decision | An updated `GLOSSARY.md` or a new or edited ADR |
| `prototype` | You want to see whether a state model, logic or UI feels right before building it | A throwaway prototype that answers one design question |
| `research` | You want a question answered from primary sources, or reading handed to a background agent | A Markdown file of findings in the repo, citing high-trust sources |
| `wayfinder` | The work is too big for one agent session and the way there isn't clear yet | A map of decision tickets on your tracker, resolved one at a time until nothing is left to decide |

## Specs and tickets

| Skill | Use it when | What you get |
|---|---|---|
| `to-spec` | The conversation has settled what to build | A spec published to the issue tracker, synthesised from what you discussed, with no further interview |
| `to-tickets` | You have a plan or spec to break down | Tracer-bullet tickets, each naming what blocks it, published to your tracker |

## Building

| Skill | Use it when | What you get |
|---|---|---|
| `implement` | You hand over a spec or a ticket to build | The work done test-first where possible, committed to the current branch, then reviewed with `agentic-review` and the findings fixed |
| `implement-spec` | A spec has a set of tickets with blocking links | Helper agents working through the tickets as they become unblocked, all on one integration branch, each ticket closed the way your tracker closes work |
| `diagnosing-bugs` | A bug, failure or slowdown survived the first obvious fix ("debug this") | A disciplined diagnosis loop: reproduce, narrow down, prove the cause, then fix |

## Testing

| Skill | Use it when | What you get |
|---|---|---|
| `tdd` | Building a feature or fixing a bug test-first ("red-green-refactor") | Tests written before the code, at the right seams, without mocking your own database |
| `choosing-the-test-layer` | You're unsure whether something needs a unit, integration, contract, component or end-to-end test, or the suite is top-heavy or breaks on every refactor | A decision on where each test belongs, with the reasoning |
| `non-deterministic-testing` | Output varies run to run: randomness, time, concurrency, LLM output, or a test only passes on retry | Assertion shapes that hold for varying output, and when a retry is and isn't a valid answer |
| `test-smells` | Auditing test quality, reviewing a test-heavy change, or before trusting a suite to back a refactor | A list of bad tests: vacuous, flaky, chained, over-mocked and so on, with how to fix each |
| `browser-testing-with-devtools` | Checking or debugging behaviour in a real browser | Evidence from the live page: DOM, console errors, network requests, performance traces, screenshots. Needs the `chrome-devtools` MCP server |

## Reviewing and shipping

| Skill | Use it when | What you get |
|---|---|---|
| `code-review` | A review is requested or due and you haven't said which kind | It decides which review skill fits and hands over: `agentic-review` for code the agent just wrote, `interactive-review` when you ask for a review. If it can't tell, it asks you one question |
| `agentic-review` | Runs on its own at the end of `implement` and `implement-spec`, on code the agent just wrote. `tdd` defers refactoring to it without starting it | Six parallel reviewers (Standards, Readability, Spec, Security, Risk, Tests) reported side by side, never merged into one ranking. The agent fixes what's in scope and tells you what it left and why |
| `interactive-review` | You ask for a review of an MR, PR, branch or snippet | The MR opened in your browser, the change explained, the same six reviewers run and their findings checked against the code, findings sorted by severity with evidence, your questions answered, and only on your say-so: inline comments worded as questions and a verdict posted to the MR |
| `pr` | Writing a PR or MR description | A description with a closing ticket reference, a small diagram of the change, required proof it works (screenshots or video of the happy path for UI), a test plan, and how risky the merge is |

## Quality checklists

These are used by other skills (`agentic-review` reads their checklists) and on their own.

| Skill | Use it when | What you get |
|---|---|---|
| `security-and-hardening` | Handling untrusted input, logins, sessions, stored data, third-party services, dependency audits or personal data | Hardening against the OWASP Top Ten and supply-chain risk, with a security checklist |
| `performance-optimization` | There are performance requirements or a suspected regression: slow pages, N+1 queries, profiling hot spots | Measured bottlenecks and fixes, with a performance checklist |
| `observability-and-instrumentation` | Adding logging, metrics, tracing or alerts, or a production issue can't be explained from current telemetry | Instrumentation that makes production behaviour visible, with an observability checklist |

## Memory and sessions

| Skill | Use it when | What you get |
|---|---|---|
| `remember` | "Remember that…" / "forget that…", or a session produced a correction, preference or decision worth keeping | Memory files in this Home Repo added, updated or removed |
| `handoff` | Another agent (or a fresh session) needs to carry on | A handoff document in your temp directory with suggested skills, pointing at specs, tickets and commits rather than copying them |
| `retro` | After a session, to make the next one go better | Suggested improvements to the agent's environment: navigation pointers, docs, skills, tooling |

## Adding or changing a skill

Each skill is a folder with a `SKILL.md`. Its front matter `description` is what the agent matches your request against, so say in it, in the third person, what the skill does and when to use it. Update this README when you add, rename or remove a skill.

Keep `SKILL.md` lean: the workflow and the rules, each stated once. Depth the agent needs only sometimes goes in `references/` (one level deep, linked from `SKILL.md` with when to open it; files other skills read go in `references/shared/`), and fixed, fragile step sequences go in `scripts/`, which the agent runs rather than reads. Point at another skill by name or by a file under its `references/`, never at a step or section of its `SKILL.md`.

`scripts/lint-skills` checks these rules. Enable it as a pre-commit hook once per clone with `git config core.hooksPath .githooks`.

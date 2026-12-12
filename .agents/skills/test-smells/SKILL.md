---
name: test-smells
description: Sniff out bad tests in a suite or a diff. Use when auditing test quality, reviewing test-heavy changes, hunting vacuous or flaky tests, or before trusting a suite to back a refactor.
---

# Test Smells

A bad test is worse than no test: it costs maintenance and lends false confidence. This skill is the detection discipline — auditing tests that already exist. For writing tests, use the `tdd` skill.

Detection runs mechanical-first, judgement-last: cheap detectors clear the structural smells so the expensive human reading lands only on what tools can't catch. Evidence for every technique and smell: `docs/research/identifying-bad-tests.md` in this repo.

## Scope before you start

- **Reviewing a diff**: audit only the new and changed tests.
- **Auditing a suite**: prioritise by criticality — the paths a regression would hurt most. A full-suite judgement pass on a large suite is waste; let the mechanical layer triage it.

## Order of operations

### 1. Mechanical detectors

Cheap, CI-able, catch structural smells. Run what the project's ecosystem has; install nothing the project wouldn't keep.

- **Lint rules.** eslint-plugin-jest: `no-conditional-in-test`, `no-focused-tests`, `no-identical-title`, `valid-expect`. SonarSource: `java:S2699` "tests should include assertions" and equivalents per language. A project with no test linting at all is itself a finding.
- **Coverage × assertions.** Coverage finds only the *untested* — it cannot tell a strong test from an assertion-free execution of the same line, and as a target it is gameable. Use it to find untested code, and flag tests that execute code without asserting anything.
- **Flaky detection.** A test that passes on retry is flaky, not fixed. Rerun failures; quarantine repeat offenders, then fix or delete them. A flaky suite trains everyone to ignore red, which is worse than the flake itself.

### 2. Mutation testing

The only technique that measures assertion *strength*: small faults are seeded into the production code, and mutants the suite fails to kill localise weak or missing assertions. Tools: PIT (JVM), Stryker (JS/TS, C#, Scala), mutmut (Python).

- Scope it to the diff, or run periodically on critical modules. Full-suite runs cost minutes to hours.
- Survivors need human triage: some are equivalent mutants that can never be killed.
- Use it to find weak spots, never as a score to maximise. A targeted mutation score is as gameable as coverage.

### 3. Judgement review

No tool catches the semantic smells. Read the surviving suspect tests against these questions:

1. Does the test fail when the behaviour breaks? (the mutation mindset, applied by eye)
2. Where does the expected value come from — an independent truth, or a re-derivation of the implementation?
3. Can you tell which assertion failed, and why, from the failure output alone?
4. Does the test depend on anything it doesn't set up itself?
5. Would it survive a behaviour-preserving refactor?
6. Does it assert what the spec asked — or just what the code happens to do?

## The smell catalog

Match these against tests as you read. Each reads *what it is* → *how to fix*. Detection column: **M**echanical, **μ** mutation, **J** judgement.

- **Assertion-free test** (M): executes code but asserts nothing; passes by construction. → assert the observable outcome, or delete it.
- **Tautological test** (J): the expected value is recomputed the way the implementation computes it, so the test can never disagree. → expected values come from an independent truth: a known literal, a worked example, the spec.
- **Spec mismatch** (J): a correct, strong test asserting the wrong behaviour. → re-read the spec or ticket; the fix is in the test, not the code — verify before assuming otherwise.
- **Fragile test** (J, partially M): mocks internal collaborators, tests private methods, or verifies through a side channel; breaks when you refactor without any behaviour change. → test at public seams, through the interface callers use.
- **Assertion Roulette** (M-adjacent, J): several unexplained assertions; a failure doesn't say which one or why. → one logical assertion per test; split or add messages.
- **Mystery Guest** (M-adjacent): the test depends on something invisible — a fixture file, shared database rows, another test's leftovers. → make everything the test needs visible in its own setup.
- **Resource Optimism** (M-adjacent): assumes files, ports or services exist without arranging them. → arrange in setup, or skip explicitly with a reason.
- **Test Run War** (J, flaky signal): tests share mutable state; pass alone, fail together. → isolate state per test.
- **Chained Test** (J): a test consumes another test's leftovers — ordering does the arranging. The tells: passes in the full suite but fails alone (a **brittle**, depending on a state-setter), or passes alone but fails after another test (a **victim** of a polluter). → chain inside one test, never across tests; each test manufactures its own precondition state.
- **Sensitive Equality** (M-adjacent, J): exact comparison of things that legitimately vary — floats, timestamps, full-object snapshots, serialised HTML. → compare only the load-bearing part.
- **Conditional test logic** (M): `if`/`else` or loops in the test body; a test with branches has paths that can't all fail. → parameterise or split until the body is straight-line.
- **Eager Test** (J): one test verifies several unrelated behaviours. → split per behaviour; each test names one.
- **Test Code Duplication** (M): the same setup repeated across tests, so one change forces many edits. → hoist shared arrange into fixtures — but keep enough visible that the test still reads as a specification.
- **Flaky test** (flaky detection): passes and fails with no code change. Diagnose before fixing: passes locally but fails on loaded CI → timing; impossible to reproduce under a debugger → concurrency; order-dependent → the Chained Test tells above; failures near midnight or timezone edges → clock. Repair with evidence behind it: condition polling beats sleep-tuning absolutely (55% of polling fixes fully deflake vs 0% for adjusted sleeps), and a quarter of flaky fixes patch real bugs in the code under test — treat the flake as signal first. → pin time, seed randomness, isolate state, poll conditions; quarantine while unfixed.

## Reporting

Report per test file, one finding per line: the smell name, `file:line`, a quote of the tell, and whether it's mechanical-confirmed or a judgement call. Group mechanical findings (fix wholesale) separately from judgement findings (discuss). Don't fix as you go: the point of the audit is the map, and several smells share one fix — a fragile test that's also eager and duplicated gets rewritten once, not patched three times.

---

Written for this repo from primary-source research; see `docs/research/identifying-bad-tests.md` and `docs/research/reducing-test-flakiness.md` for citations.

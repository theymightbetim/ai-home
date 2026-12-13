---
name: tdd
description: Test-driven development. Use when the user wants to build features or fix bugs test-first, mentions "red-green-refactor", or wants integration tests.
---

# Test-Driven Development

TDD is the red → green loop. This skill is the reference that makes that loop produce tests worth keeping: what a good test is, where tests go, the anti-patterns, and the rules of the loop. Every section applies on every cycle: consult them before and during the loop, not after.

When exploring the codebase, read `GLOSSARY.md` (if it exists) so test names and interface vocabulary match the project's domain language, and respect ADRs in the area you're touching.

## What a good test is

Tests verify behavior through public interfaces, not implementation details. Code can change entirely; tests shouldn't. A good test reads like a specification: "user can checkout with valid cart" tells you exactly what capability exists, and it survives refactors because it doesn't care about internal structure.

Open [references/tests.md](references/tests.md) for good and bad test examples, and [references/mocking.md](references/mocking.md) when deciding what to mock.

## Seams: where tests go

A **seam** is the public boundary you test at: the interface where you observe behavior without reaching inside. Tests live at seams, never against internals.

**Test only at agreed seams.** Seams recorded in the spec or ticket count as agreed. Otherwise, before writing any test, write down the seams under test and confirm them with the user. No test is written at an unconfirmed seam; with no user to ask (a background agent), stop and report the seams you propose instead of guessing. You can't test everything, so agreeing the seams up front is how testing effort lands on the critical paths and complex logic instead of every edge case.

Ask: "What's the public interface, and which seams should we test?" Give each proposed seam a one-line note on what it catches and what it misses.

When the shape of that interface is itself in question (how deep the module is, where the seam belongs, what the interface should expose), prefer a deep module: a small interface hiding a lot of behaviour, tested at the single highest seam that exercises it.

Seams also decide layer: the seam you choose is a unit, integration, contract, or end-to-end boundary, and the choice is a cost trade — use the `choosing-the-test-layer` skill when it isn't obvious. The short version: push down to the lowest layer that exercises the behavior, test behaviors not methods, and never mock what you can't verify — especially your own database.

For behaviors that chain across API calls, chain inside one test, never across tests — each test manufactures its own precondition state rather than inheriting another test's leftovers.

## Anti-patterns

- **Implementation-coupled**: mocks internal collaborators, tests private methods, or verifies through a side channel (querying the database instead of using the interface). The tell: the test breaks when you refactor but behavior hasn't changed.
- **Tautological**: the assertion recomputes the expected value the way the code does (`expect(add(a, b)).toBe(a + b)`, a snapshot derived by hand the same way, a constant asserted equal to itself), so it passes by construction and can never disagree with the code. Expected values must come from an independent source of truth: a known-good literal, a worked example, the spec.
- **Horizontal slicing**: writing all tests first, then all implementation. Bulk tests verify _imagined_ behavior: you test the _shape_ of things rather than user-facing behavior, the tests go insensitive to real changes, and you commit to test structure before understanding the implementation. Work in **vertical slices** instead: one test → one implementation → repeat, each test a **tracer bullet** that responds to what the last cycle taught you.

## Rules of the loop

- **Red before green.** Write the failing test first, then only enough code to pass it. Don't anticipate future tests or add speculative features.
- **One slice at a time.** One seam, one test, one minimal implementation per cycle.
- **Refactoring is not part of the loop.** It belongs to a later review (`agentic-review`, which `implement` runs at the end), not the red → green implementation cycle. `tdd` doesn't start that review itself.

---
Adapted from `tdd` in [mattpocock/skills](https://github.com/mattpocock/skills) (MIT).

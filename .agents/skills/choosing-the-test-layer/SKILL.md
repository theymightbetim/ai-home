---
name: choosing-the-test-layer
description: Choose which test layer a behavior belongs at — unit, integration, contract, component, or end-to-end. Use when writing tests and unsure where they belong, when a suite is top-heavy or mock-heavy, when tests break on every refactor, or when the user asks whether something needs an integration test.
---

# Choosing the Test Layer

The layers are cost tiers: the higher the test, the slower it runs, the worse it localizes failure, and the more behavior changes break it — in exchange for more confidence that the assembled system works. Every test-shape model (pyramid, trophy, honeycomb) is this same cost model applied to a different context; they are not moral positions. The selection discipline below is what they agree on. Evidence: `docs/research/choosing-the-test-layer.md` in this repo.

This skill decides *where* a test goes. Writing it is `tdd`; the shape of its assertions is `non-deterministic-testing` when output varies; auditing what exists is `test-smells`.

## The rules with real pedigrees

- **Push down.** Test at the lowest layer that exercises the behavior; a test should be no larger than what it needs to express. When a high-level test catches a bug, reproduce it in a lower-level test and thin the high-level one to wiring proof. This is the strongest rule in the literature — three independent primary sources.
- **Test behaviors, not methods.** The unit under test is a behavior ("given/when/then"), not a class or function. This is what decides whether the test fits in one unit or genuinely needs a collaborator — not the shape of the code.
- **Mock what you don't own.** A test that mocks something it can't verify is the signal the behavior belongs one layer up, against the real thing. In particular: **never mock a database you control end-to-end** — mocks can't verify SQL correctness, constraints, or transaction behavior; use a real (containerized) database.

## Where behavior lives determines layer

Ask these in order; the first yes is your answer:

1. **Does the behavior exist below the framework/IO boundary?** Pure domain logic, calculations, branching → **unit test**, smallest size. If yes here, stop — most behaviors end at this question.
2. **Is it correct serialization, persistence, or translation across one integration point?** → **narrow integration test** against the real dependency: real database, real HTTP server, one integration point at a time. Not a mocked version of it.
3. **Does it live in the interaction between your service and another service?** → **contract test** plus narrow integration on each side. Not end-to-end — system-wide e2e tests are slow, flaky, and organizationally unownable, so they verify almost nothing per dollar.
4. **Is it only observable in the assembled system?** Critical user journeys, cross-cutting wiring → **one end-to-end test per behavior, happy path only**. This is the thin top of the suite, not the place edge cases live.

Then the cross-checks:

5. **Can a lower layer already express this?** Test there; don't duplicate upward except a single wiring-proof instance.
6. **Would the test mock something it can't verify?** Move one layer up and use the real dependency.
7. **Does the failure need to identify the broken unit?** A failure that must point at its cause requires a small test; accept e2e only when diagnosis cost is tolerable.
8. **Edge-case budget:** enumerate edge cases at the lowest layer; carry exactly one representative case to each higher layer for wiring confidence.

## Contested zones — the answers are settled

- **UI components:** test rendered output and user interaction, not component internals. First-party guidance pushes *up* to mounted-DOM tests because the behavior users care about exists only after rendering; reserve logic-unit tests for framework-agnostic logic.
- **Database access:** integration tests against the real engine, ideally containerized. In-memory fakes diverge from real behavior in exactly the ways that hide bugs — query translation, constraints, transactions.
- **API endpoints:** per-endpoint contract tests at the lowest level; few chained scenarios (see `docs/research/testing-apis.md`).
- **Orchestration logic you own** (saga coordinators, BFF branching): unit-test the branching logic with service calls stubbed, and let contract tests verify the stubs' fidelity. The logic is ordinary domain logic; the wiring is the contract's problem.

## Wrong-layer symptoms

Recognize a misplaced test by what it costs:

- **Too high:** slow suite, poor failure localization, flakes proportional to environment surface, suites nobody trusts. The fix is push-down, not retry configuration.
- **Too low:** tests break on behavior-preserving refactors; mocks of internal collaborators proliferate; coverage is high but confidence is low. The fix is moving behavior verification up to seams — see `tdd`'s seam doctrine.

## Migration

Tests move as the suite teaches you:

- **Down** when a high-level test found a bug reproducible in isolation — write the low-level test, thin the high one.
- **Up** when unit tests keep missing integration bugs — the mocks were unfaithful, which is the signal the behavior never belonged behind a mock.

---

Written for this repo from primary-source research; see `docs/research/choosing-the-test-layer.md` for citations.

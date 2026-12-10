# Choosing the test layer

Research date: 2026-12-10

Given a behavior, which layer should its test live at? The layer *definitions* are covered in [integration-test-best-practices.md](integration-test-best-practices.md); this doc covers the *selection discipline*. Finding: the primary sources converge on one core rule — test each behavior at the lowest layer that can exercise it, because each step upward trades speed, determinism, and failure localization for fidelity — but they diverge on what "lowest layer" means, because "unit" and "integration" have no agreed definition. The pyramid/trophy/honeycomb debate is largely a vocabulary dispute, as Fowler himself argues [4]. Claims not traceable to a primary source are marked **[synthesis]** or **[folklore]**.

## The cost model

Google's framing is the only one with a formal articulation. *Software Engineering at Google* separates **size** (what resources a test may use: small = single process, no I/O, no blocking; medium = multiple processes or localhost network; large = multi-machine) from **scope** (how much code the test exercises) [1][3]. Size determines speed and determinism; scope determines what the test can catch. Google explicitly recommends writing tests in the smallest size that can exercise the behavior and notes its small/medium/large distribution target is roughly 80/15/5 [1][2].

What each step upward costs, per the sources:

| Dimension | Cost of going higher | Source |
|---|---|---|
| Execution speed | Small tests run in milliseconds; each process/network/machine boundary adds orders of magnitude | [1][2] |
| Failure localization | Google: small tests point at the failing unit; large tests tell you "something in the system broke" and require manual bisection | [1][5] |
| Flake rate | Google's 2016 data: larger tests correlate with higher flakiness; nondeterminism grows with the number of systems involved | [6] |
| Maintenance | Each behavioral change breaks all tests covering that path; the same behavior covered at N layers costs N updates | [1][7] |
| Fidelity/confidence | The one thing higher layers *buy*: only larger tests exercise real wiring, real infrastructure, real rendering | [1][5][8] |

Wacker's Google Testing Blog post ("Just Say No to More End-to-End Tests") is the strongest evidence-backed statement of the wrong-layer-too-high cost: a good feedback loop must be fast, reliable, and isolating, and end-to-end tests fail all three; his worked example has a team losing days to partner-build and lab-hardware failures in their e2e environment [5]. Google's flake data quantifies it: even a 1% flake rate per test compounds across a large suite and trains engineers to ignore failures [6].

The wrong-layer-too-low cost: unit tests written against implementation details become what Google calls "change detectors" — they fail on harmless refactors and train engineers to delete or weaken tests [1]. Khorikov's version: the value of a unit test is confidence in behavior times protection against regression, minus maintenance cost; implementation-coupled tests have near-zero regression value but full maintenance cost [9]. (Detailed fragile-test evidence: [identifying-bad-tests.md](identifying-bad-tests.md).)

## The competing shapes

**Pyramid.** Origin: Mike Cohn coined it in *Succeeding with Agile* (2009) **[secondary — Fowler attributes it to Cohn; the book itself is not freely readable]** [3][10]. Fowler's bliki (2012) states its actual claim: the pyramid is about *cost per test*, not a coverage prescription — lower-level tests are cheaper to build, run, and maintain, so you should have more of them, and push as much coverage as possible downward [10]. Fowler's own caveat, widely misread away: if your higher-level tests are fast and reliable, you need fewer low-level ones — the shape follows the costs, not vice versa [10]. Common misreadings Fowler corrects: the pyramid does not say "unit tests are better", does not mandate 70/20/10, and "unit" in it means whatever your smallest fast test is [3][10].

**Trophy.** Origin: Guillermo Rauch's 2016 tweet — "Write tests. Not too many. Mostly integration." [11] — which Kent C. Dodds expanded into the testing trophy (static > unit > integration > e2e, with integration thickest) in his 2019 post and 2021 taxonomy post [12][8]. Its argument is explicitly ROI-based: integration tests give the best confidence-per-cost ratio because they exercise real collaboration while mocking only outermost boundaries (HTTP, not internal modules) [12]. Dodds is explicit that it applies to a single deployable (frontend app, monolith), not microservices [8]. Reconciliation: Fowler argues most trophy "integration tests" are *sociable unit tests* or *narrow integration tests* in his vocabulary — the shapes disagree less than the words suggest [4].

**Honeycomb.** Origin: Spotify engineering blog, January 2018 (Andreas Schaffer, André Bllström), "Testing of Microservices" [13]. Claim: in a microservices system, the behavior that matters lives in the integration between your service and its dependencies, so the shape inverts the pyramid — many integration tests (service + real/recorded dependencies), few unit tests, very few end-to-end tests across the whole system. Rationale given: unit tests of individual microservice internals cover little of value, and system-wide e2e tests are slow, flaky, and owned by no one [13].

All three shapes are cost models, not moral judgments — **[synthesis]** they agree that the test count per layer should be inversely proportional to per-test cost, and disagree only about where the cost inflection sits *for their context* (library/monolith vs. frontend SPA vs. microservice fleet).

## Selection rules

1. **Test at the lowest level that exercises the behavior.** Fowler's Practical Test Pyramid (Vocke): "write tests with different granularity; the more high-level you get, the fewer tests you should have," and push tests down — when a high-level test finds a bug, reproduce it in a lower-level test and delete or thin the high-level one [7]. Google SWE book ch. 12: prefer smaller tests for every behavior they can express; a test should be no larger than needed [1]. Wacker: same push-down rule, with the feedback-loop argument [5]. This rule has the strongest pedigree — three independent primary sources.
2. **Test behaviors, not methods/units.** Google SWE book ch. 12: the unit under test is a *behavior* ("given/when/then"), not a class or function; this is what decides whether one behavior's test is small or needs a collaborator [1]. Khorikov: a unit test targets a unit of *behavior*, ideally a single public method of a domain class, which is what keeps tests refactor-proof [9].
3. **Behavior-placement determines layer — [folklore, but source-derivable].** No primary source states the mapping "domain logic → unit, wiring/queries → integration, cross-service interaction → contract, whole-system-only logic → e2e" as a single rule. It can be assembled: Vocke's pyramid layers are defined by where behavior lives (domain logic in units; persistence/HTTP/queue serialization in integration tests, one integration point at a time) [7]; Fowler's microservice-testing article places cross-service verification in consumer-driven contract tests [14]; Spotify places inter-service behavior in integration tests [13]; Google reserves large tests for what cannot be tested smaller [1][5]. **[synthesis]** The composed mapping is faithful to the sources even if no one wrote it down as a table.
4. **Migration triggers.** Explicit primary guidance is thin — **[folklore]**. What exists: push *down* when a high-level test finds a reproducible-in-isolation bug [5][7]; Google says err toward narrower scope when a broad test's extra fidelity is not buying catch-rate [1]. Guidance for moving tests *up* (unit tests repeatedly missing integration bugs) is only implicit in Khorikov: overuse of mocks on things you don't control signals the behavior belongs to an integration test against the real dependency [9].
5. **Deliberate duplication.** Vocke: it's fine to test the same behavior at multiple levels when the levels check different things — edge cases and error handling at low levels where they're cheap, one happy-path version high up to prove the wiring [7]. Fowler: when a broad test fails, write the narrow test that reproduces it first; the broad test is then redundant and can go [5][10]. The "pyramid within a feature" phrasing has no primary source — **[folklore]**, but the practice matches [7].

## Contested zones

**UI components.** First-party guidance: Vue's official testing guide recommends component tests that mount the component and assert on rendered output/user interaction — i.e. the browser-ish layer, not logic-unit tests of component internals — and reserves pure unit tests for framework-agnostic logic [15]. Testing Library's guiding principle (the dominant React/JS recommendation): tests should resemble how software is used — query the DOM as a user would, don't reach into component state or internals [16]. React's own docs no longer prescribe a unit-testing tool **[inference from react.dev absence of testing guidance]**. Net: for UI, first-party sources push *up* toward rendered-DOM tests, because the behavior users care about exists only after rendering — consistent with the trophy, and with the placement rule: rendering behavior doesn't exist below the framework boundary.

**Database access.** Khorikov's argument: the database is an out-of-process dependency, but for an *internal* database you control end-to-end it is *not* a mock target — mocks can't verify SQL correctness or transaction behavior, so repository/ORM code must be tested against the real database as integration tests; mocks are reserved for externally-managed dependencies and (sparingly) for verifying interactions that truly must not happen [9][17]. Microsoft EF Core's official testing doc agrees: testing against a fake/in-memory provider diverges from real database behavior in ways that hide bugs (query translation, constraints, transactions), and recommends testing against the real database engine, ideally with containers [18]. Critics of the mock-heavy alternative: Fowler's narrow-integration definition itself implies mock-DB unit tests verify nothing about actual persistence [19]. The mock-DB position persists mostly as team folklore; no first-rate primary source defends mocking the database as a default — **[synthesis]**.

**API boundaries.** Covered in [testing-apis.md](testing-apis.md) — per-endpoint contract checks at the lowest level, few scenario tests; not repeated here.

**Cross-service orchestration logic.** Fowler's microservice-testing article: interaction correctness between services belongs in consumer-driven contract tests (Pact), run in isolation on both sides — not in end-to-end tests [14]. Spotify agrees and adds the practical reason: end-to-end tests spanning many services are slow, flaky, and organizationally unownable, so they should be few and cover only the highest-value paths [13]. Where the orchestration logic itself is *code you own* (a saga coordinator, a BFF), **[synthesis]** its branching logic is ordinary domain logic — unit-test it with the service calls stubbed, and let contract tests verify the stubs' fidelity; that composition follows directly from [7] plus [14].

## The decision procedure

Ordered questions. **[S]** marks direct source backing; **[syn]** marks synthesis from multiple sources; steps 5–7 are largely synthesis because the sources don't offer a procedure, only scattered rules.

1. **Does this behavior exist below the framework/IO boundary at all?** If yes — pure domain logic, calculations, branching — unit test, smallest size [S: 1, 7, 9].
2. **Does the behavior consist of correct serialization/persistence/translation across one integration point?** Then a narrow integration test against the real dependency (real DB, real HTTP server), one point at a time [S: 7, 18, 19].
3. **Does the behavior live in the *interaction* between your service and another service you don't control in-process?** Contract test, plus narrow integration on each side — not e2e [S: 14, 13].
4. **Is the behavior only observable in the assembled system** (critical user journey, cross-cutting wiring)? One e2e test per such behavior, happy path only [S: 5, 7].
5. **Can a lower layer already express this behavior?** If yes, test it there and do not duplicate upward except for wiring proof [S: 1, 5, 7 — push-down rule].
6. **What failure-localization do you need?** If a failure here must identify the broken unit, the test must be small; accept the e2e test only when diagnosis cost is acceptable [syn: 1, 5, 6].
7. **Would the test mock something you don't control or can't verify?** That's the signal the behavior belongs one layer up against the real thing [syn: 9, 18].
8. **Edge-case budget:** enumerate edge cases at the lowest layer; carry exactly one representative case to each higher layer for wiring confidence [syn: 7].

## Sources

1. *Software Engineering at Google*, ch. 11–12 (testing overview; unit testing) — https://abseil.io/resources/swe-book/html/ch11.html and https://abseil.io/resources/swe-book/html/ch12.html
2. Google Testing Blog, "Test Sizes" (Brahma/Po-Sheng, 2010) — https://testing.googleblog.com/2010/12/test-sizes.html
3. Fowler, "On the Diverse And Fantastical Shapes of Testing" (2021) — https://martinfowler.com/articles/2021-test-shapes.html
4. Same as [3] — vocabulary reconciliation argument.
5. Wacker, "Just Say No to More End-to-End Tests", Google Testing Blog (2015) — https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html
6. "Flaky Tests at Google and How We Mitigate Them" (Micco, 2016) — https://testing.googleblog.com/2016/05/flaky-tests-at-google-and-how-we.html
7. Vocke, "The Practical Test Pyramid" (on martinfowler.com, 2018) — https://martinfowler.com/articles/practical-test-pyramid.html
8. Dodds, "The Testing Trophy and Testing Classifications" (2021) — https://kentcdodds.com/blog/the-testing-trophy-and-testing-classifications
9. Khorikov, *Unit Testing: Principles, Practices, and Patterns* (Manning, 2020) — book; public summaries at https://enterprisecraftsmanship.com/posts/when-to-mock/ (book text itself paywalled, marked accordingly)
10. Fowler, "TestPyramid" bliki (2012) — https://martinfowler.com/bliki/TestPyramid.html
11. Rauch, tweet (2016) — https://twitter.com/rauchg/status/807626710350839808
12. Dodds, "Write tests. Not too many. Mostly integration." (2019) — https://kentcdodds.com/blog/write-tests
13. Schaffer & Bllström, "Testing of Microservices", Spotify Engineering (2018) — https://engineering.atspotify.com/2018/01/testing-of-microservices
14. Fowler, "Testing Strategies in a Microservice Architecture" — https://martinfowler.com/articles/microservice-testing
15. Vue.js official docs, "Testing" guide — https://vuejs.org/guide/scaling-up/testing.html
16. Testing Library, "Guiding Principles" — https://testing-library.com/docs/guiding-principles/
17. Khorikov, "When to mock" — https://enterprisecraftsmanship.com/posts/when-to-mock/
18. Microsoft Learn, "EF Core Testing" — https://learn.microsoft.com/en-us/ef/core/testing/
19. Fowler, "IntegrationTest" bliki — https://martinfowler.com/bliki/IntegrationTest.html

## Relevance to the repo

- The tdd skill's "test only at agreed seams" guidance is compatible but layer-agnostic; this research adds the missing axis: *which layer a seam's test belongs at*. The seam concept maps cleanly onto the placement rule (§Selection rules 3) — a deep module's single highest seam is exactly "the lowest layer that exercises the behavior" when the behavior is internal.
- `integration-test-best-practices.md` already covers push-down and size-vs-scope; this doc should be cross-linked there rather than duplicated.
- The decision procedure's questions 1–4 are source-backed enough to cite in the tdd skill's seam notes; questions 5–8 are synthesis and should be presented as heuristics, not fact.
- The mock-the-database debate reinforces the skill's `mocking.md` boundary rule: Khorikov/Microsoft both say internal DBs get real-database integration tests.
- Notable gap the repo could still use: primary-source evidence on migration triggers (when to move a test up or down) is thin everywhere — treat any rule there as folklore.
- `nuxt-testing-best-practices.md` and `playwright-best-practices.md` sit at the high end of these layers; this doc's cost model is the justification for keeping them thin.

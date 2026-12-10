# Testing APIs

Research date: 2026-12-10

HTTP API test suites split along one axis: **single-endpoint contract tests** (one request, assert on one response — does this operation honor its published contract?) versus **scenario tests** (chained calls where state flows between steps — does the system carry a user journey to its outcome?). Contract tests are cheap, parallel, and localizable, but prove nothing about state transitions or cross-endpoint workflows; scenario tests are the only way to verify workflows, but inherit every large-test cost. The sources converge on: push everything pushable down to per-endpoint tests and generative contract checks, keep scenarios few, sequential-within-one-test, and independent of each other. Companion doc: [integration-test-best-practices.md](integration-test-best-practices.md) covers the pyramid, doubles vs. real dependencies, test data lifecycle, and flake economics — this note adds the API-specific layer and cross-references rather than repeats it. Bracketed numbers refer to Sources.

## Single-endpoint contract testing

**What belongs in a per-endpoint test.** Schemathesis's built-in check list is the clearest industry enumeration of "the contract" for one operation [1]:

- status code is one documented in the spec; `Content-Type` present, well-formed, documented; required response headers conform; body conforms to its JSON Schema; no 5xx on spec-valid input;
- negative direction: schema-violating requests must be rejected with an error status; missing `Authorization` must yield 401; undeclared methods must yield 405 with an `Allow` header per RFC 9110.

Two additions beyond mechanical schema conformance:

- **Error-shape consistency.** RFC 9457 defines `application/problem+json` (type/title/detail/instance) precisely so APIs stop inventing divergent error formats; a contract test should assert the error shape is uniform across endpoints, not just correct on the happy path [2].
- **The auth/permission matrix.** OWASP recommends formalizing authorization as a machine-readable matrix (roles × services × expected allow/deny status codes) and generating one test case per role "point of view" so failures identify the exact combination [3]. This matters because the top API security risks — Broken Object Level Authorization and Broken Authentication — are precisely what schema validation cannot see [4].

**Pact and consumer-driven contracts.** Mechanics, provider verification, `can-i-deploy`, and Fowler's double-keeping-honest rationale are already in [integration-test-best-practices.md](integration-test-best-practices.md) §6. What it doesn't cover: scope discipline and cost. Pact's own docs insist contract tests verify *message contents*, never provider side effects — functional testing belongs in the provider's own suite [5]. And Pact pays off only with organizational buy-in: you control both ends, both are actively developed, the provider can control test data, and consumer count is small; consumer contracts "are of very little value" without coordinated verification [6][int-27]. Public APIs, pass-through BFFs, and uncontrollable provider data are documented poor fits (see the integration note). Inference: for a single service with no independent consumers, plain schema assertions plus negative cases capture most of the contract value at a fraction of Pact's coordination cost.

**OpenAPI-spec-driven testing.** The OpenAPI spec itself positions the description as the machine-readable contract consumable by "testing tools" [7]. Current tooling landscape:

- **Prism** — mock server plus **validation proxy** that fronts a live API and validates both directions against the spec; actively maintained (releases through 2026) [8].
- **Schemathesis** — generative testing for OpenAPI/GraphQL/gRPC, actively maintained [1][9].
- **Dredd** — the original spec-vs-implementation validator; upstream `apiaryio/dredd` is **archived** (read-only since 2024, last release 2021) [10]. A small community fork continues it for OpenAPI 3.x only [11] — treat Dredd as effectively superseded.

**Property-based / fuzz testing.** Schemathesis generates hundreds of requests per operation, including deliberately invalid ones, catching input-validation gaps and 5xxs that hand-written happy paths miss [9]. Microsoft's RESTler is the stateful extreme: it infers producer/consumer dependencies from the spec and generates valid request *sequences*, finding 500s, invariant violations, resource leaks, and use-after-free-class bugs at scale inside Microsoft [12]. A peer-reviewed comparison of seven REST fuzzers on 18 APIs documents which bug classes each tool reaches — calibration for what generative testing can and cannot replace (note: the paper page is bot-protected but is the canonical academic source) [13].

## Scenario testing: chained API calls

**The core tension has a clear primary-source resolution.** Meszaros's pattern catalog names the anti-pattern directly: *Chained Tests* — tests consuming other tests' leftovers — produce Lonely Tests (can't run alone), Mystery Guests (invisible fixtures), and Fragile Fixtures; it is a refactoring stepping stone, never a target design [14]. Independence — each test sets up everything it needs — is a stated principle of test automation, and enables order-independence and parallelism [15]. Playwright's serial mode docs make the same trade concrete: chaining across tests is "not recommended"; one failure skips all downstream tests, destroying per-step failure localization [16].

The legitimate counterpoint: a real workflow is inherently sequential. The reconciliation, consistent across sources, is **chain inside one test, never across tests**:

- Postman's official end-to-end pattern passes response data forward within an ordered collection — chaining is sanctioned *within a scenario* [17].
- Google's canonical large-test structure is Obtain SUT → **Seed test data** → Perform actions → Verify: state is manufactured up front through seeding APIs, not inherited from prior tests [18].
- The OpenAPI Initiative's **Arazzo** specification (v1.1, May 2026) now standardizes exactly this: machine-readable sequences of calls with explicit data dependencies (`$steps.loginStep.outputs.sessionToken`), success criteria per step, and branching — evidence that intra-scenario chaining is a first-class, spec-worthy concept [19].

**Structuring the chained test.** Practical mechanics: Playwright recommends `test.step` (or equivalent named phases) so a failure names the step; per-test or per-worker unique identifiers (`testId`, `workerIndex`) so parallel scenarios never collide on shared backend data; full isolation of storage/state per test because isolation "improves reproducibility, makes debugging easier and prevents cascading test failures" [16][20]. Fixture systems with scoped setup/teardown (pytest's function/module/session-scoped yield fixtures) are the mechanism for manufacturing state without inter-test ordering [21]. For cleanup and shared-environment isolation techniques — rolled-back transactions, per-test databases, unique keys — see the integration note §5; nothing about those changes at the HTTP boundary. Failure output deserves care because stack traces don't cross process boundaries: Google prescribes contextual failure messages plus a correlation/trace ID spanning the request chain [18]. For POST-created resources, the emerging `Idempotency-Key` header standard (IETF draft, Nov 2026) makes retried creates safe — tests of provisioning flows should exercise duplicate-key behavior (same key + same payload → consistent response; reused key + different payload → 422; concurrent retry → 409) [22].

**Orchestrated test vs. manufactured state — when each.** A single orchestrated scenario test is correct when the workflow *is* the behavior under test (multi-step provisioning, order pipeline) and steps have no independent meaning. Separate tests with manufactured state are correct whenever a later step's behavior can be verified on its own: seed the precondition ("an order in state SHIPPED exists") through the API or fixture, and test the step in isolation — this preserves debuggability, parallelism, and failure localization at the cost of seeding infrastructure [14][16][18]. Meszaros's framing: chaining buys per-step reporting only by sacrificing the ability to run any step alone — the inverse of what you want.

**Async and long-running operations.** The primary-source rule is uniform: never sleep. SWE ch. 14: poll a state transition at high frequency against a generous timeout, or react to events; make production timeouts configurable and shrink them in tests [18]. Google Testing Blog 2008: "Sleeping != Synchronization" [23]. Modern toolkits embody this: Vitest's `expect.poll`/`vi.waitFor` with `{timeout, interval}` bounds (its docs call `setTimeout` "a flaky undershoot or a wasteful long sleep") [24]; Awaitility's `await().atMost(...).until(...)` DSL with named awaits and timeout messages for multi-wait localization [25]. The integration note §7 covers the flake economics behind this.

## Placement in the suite

Contract tests sit at the service boundary and belong in the fast tier; scenario tests are large/e2e tests and belong in the thin top of the pyramid. Specific guidance:

- **Ratio/placement:** Google's target is roughly 80/15/5 small/medium/large by test count; large tests default to 15-minute-plus timeouts [26][int-6]. The "test hourglass"/"ice cream cone" — too many e2e journeys relative to integration tests — is a named anti-pattern; push coverage down, keep few high-value journeys [27].
- **Who runs what in CI:** hermetic tests in presubmit; nonhermetic scenario suites in a separate post-submit continuous build or release gate, accepting the triage cost [18]. Microsoft's microservices guidance splits exactly along this axis: per-service functional tests isolated from other services vs. a small set of multi-service application tests that require the full composed environment (`docker compose up`) [28].
- **Environments:** Google's fidelity spectrum runs single-process → single-machine → multimachine → shared staging; hermeticity and fidelity conflict directly, and shared staging is cheap but conflict-prone with reservation schemes that don't scale [18]. Practical middle: ephemeral composed environments (compose/Testcontainers per run — integration note §4, §9) for CI scenarios, controlled staging with fixed data for the few tests that need real deployment topology [20][28]. Inference: preview/ephemeral environments per pull request are the cloud-era realization of Google's machine-hermetic ideal, but I found no first-party source making that claim directly.

## Decision table

| Subject under test | Primary test types | Proportion / placement | Anti-patterns to avoid |
|---|---|---|---|
| Single endpoint, CRUD, no downstream state | Schema-conformance assertions + hand-written semantic cases; generated negative cases | Many; fast tier, presubmit | Asserting framework behavior (routing, serialization) rather than the contract [28]; exact-response snapshots instead of format checks [int-4] |
| Endpoint with auth/permission rules | Data-driven authorization matrix, one case per role POV | Many; fast tier | Testing only the happy-path role; asserting only 200/403 without checking object-level access (BOLA) [3][4] |
| Endpoint with tricky input validation | Property-based/generative fuzzing (Schemathesis), plus targeted edge cases | Generative run per commit or nightly [9] | Hand-writing only happy paths; treating 5xx-on-valid-input as acceptable [1] |
| Endpoint consumed by other teams' services | Consumer-driven contract tests (Pact) with provider verification | Few, per consumer; provider pipeline + `can-i-deploy` | Using Pact for functional/business-logic testing; CDC for public or pass-through APIs [5][6] |
| Independent steps of a workflow (update requires existing resource) | Separate tests with manufactured state (seed via API/fixture) | Moderate; fast/medium tier | Chaining through unrelated endpoints to reach the precondition; depending on another test's leftovers (Chained Tests smell) [14][15] |
| Multi-step business workflow (create→pay→fulfil) | One orchestrated scenario test, steps chained in-test with named steps and per-step assertions | Few; post-submit or release gate [18] | Splitting steps across dependent tests [16]; vague failure output without correlation IDs [18] |
| Async/long-running operation (poll-until-done, webhook) | Scenario test with bounded polling/event wait; duplicate/idempotency-key cases | Few; post-submit | `sleep()` synchronization [18][23][24]; silent timeout masking that hides failure modes [18] |
| Full-system smoke after deploy | Minimal journey tests against staging/preview | Very few; release gate | Ice cream cone / hourglass — e2e as the main coverage vehicle [27] |
| Any endpoint | — | — | Asserting implementation details across the HTTP boundary (DB state checked directly, internal URLs); hitting real third-party APIs [18] |

## Sources

1. [Checks — Schemathesis](https://schemathesis.readthedocs.io/en/latest/reference/checks/)
2. [RFC 9457: Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html)
3. [Authorization Testing Automation — OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Testing_Automation_Cheat_Sheet.html)
4. [OWASP Top 10 API Security Risks – 2023](https://api-security.owasp.org/editions/2023/en/0x11-t10)
5. [Contract Tests vs Functional Tests — Pact Docs](https://docs.pact.io/consumer/contract_tests_not_functional_tests)
6. [Pact Nirvana, step 2: team alignment — Pact Docs](https://docs.pact.io/pact_nirvana/step_2)
7. [OpenAPI Specification v3.2.1](https://spec.openapis.org/oas/latest.html)
8. [Prism validation proxy — stoplightio/prism docs](https://github.com/stoplightio/prism/blob/main/docs/guides/03-validation-proxy.md)
9. [Understanding Data Generation — Schemathesis](https://schemathesis.readthedocs.io/en/latest/explanations/data-generation)
10. [apiaryio/dredd — GitHub (archived)](https://github.com/apiaryio/dredd)
11. [Dredd — HTTP API Testing Framework (community fork docs)](https://stacklych.github.io/dredd/)
12. [microsoft/restler-fuzzer — GitHub](https://github.com/microsoft/restler-fuzzer)
13. [Open Problems in Fuzzing RESTful APIs: A Comparison of Tools — ACM TOSEM 2023](https://dl.acm.org/doi/full/10.1145/3597205) (bot-protected page; canonical DOI)
14. [Chained Tests — xUnit Test Patterns (Meszaros)](http://xunitpatterns.com/Chained%20Tests.html)
15. [Principles of Test Automation — xUnit Test Patterns](http://xunitpatterns.com/Principles%20of%20Test%20Automation.html)
16. [Parallelism and sharding — Playwright](https://playwright.dev/docs/test-parallel)
17. [Test end-to-end API workflows in Postman](https://learning.postman.com/docs/tests-and-scripts/test-apis/end-to-end-testing)
18. [Larger Testing — Software Engineering at Google, ch. 14](https://abseil.io/resources/swe-book/html/ch14.html)
19. [The Arazzo Specification v1.1.0 — OpenAPI Initiative](https://spec.openapis.org/arazzo/latest.html)
20. [Best Practices — Playwright](https://playwright.dev/docs/best-practices)
21. [How to use fixtures — pytest documentation](https://docs.pytest.org/en/stable/how-to/fixtures.html)
22. [The Idempotency-Key HTTP Header Field — IETF Internet-Draft](https://datatracker.ietf.org/doc/html/draft-ietf-httpapi-idempotency-key-header)
23. [TotT: Sleeping != Synchronization — Google Testing Blog, 2008](https://testing.googleblog.com/2008/08/tott-sleeping-synchronization.html)
24. [Waiting for Async Conditions — Vitest](https://vitest.dev/guide/recipes/wait-for)
25. [Awaitility usage wiki](https://github.com/awaitility/awaitility/wiki/Usage)
26. [Testing Overview — Software Engineering at Google, ch. 11](https://abseil.io/resources/swe-book/html/ch11.html)
27. [Fixing a Test Hourglass — Google Testing Blog, 2020](https://testing.googleblog.com/2020/11/fixing-test-hourglass.html)
28. [Testing ASP.NET Core services and web apps — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/multi-container-microservice-net-applications/test-aspnet-core-services-web-apps)

`int-N` cross-references the numbered source list in [integration-test-best-practices.md](integration-test-best-practices.md).

## Relevance to the repo

- The `tdd` skill's seam discipline maps directly: the HTTP contract is the canonical agreed seam for API work, and "test at the highest seam that exercises the behavior" means preferring contract-level tests over framework internals — matching the anti-pattern of asserting implementation details across the HTTP boundary. The skill's seam-confirmation step should explicitly ask whether a behavior needs a contract test, a scenario test, or both.
- `test-smells` should absorb Meszaros's Chained Tests cluster (Lonely Test, Mystery Guest, Fragile Fixture at the API level), sleep-based async synchronization, and the authorization-matrix gap (testing only the happy-path role) as detectable smells; chained cross-test API dependencies are a mechanically detectable pattern when tests share resource IDs.
- This note complements `integration-test-best-practices.md` (which owns pyramid economics, doubles, test data lifecycle, flake mitigation) and `testing-non-deterministic-output.md` (async polling overlaps). The Arazzo material is new to the repo: if API workflows are ever specified declaratively, scenario tests can be generated rather than hand-written.
- Decision-table proportion guidance reinforces the existing research consensus: most API behavior belongs in fast contract tests, scenarios stay few.

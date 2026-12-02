# Integration Test Best Practices

Research date: 2026-12-01

Synthesis of primary sources: Fowler's bliki and the Practical Test Pyramid article, Software Engineering at Google (ch. 11, 13, 14), the Google Testing Blog, Kent C. Dodds, Microsoft's ASP.NET Core and EF Core testing docs, the Testcontainers docs, the Pact docs, and Khorikov's own blog. Khorikov's book chapters 8 and 10 were **not** readable (only the introductions and section headings are public), so his views below come from his blog posts, which he wrote himself but which predate or summarise the book. Points from general knowledge are marked. Numbers in brackets refer to the Sources list.

Companion doc: [unit-test-best-practices.md](unit-test-best-practices.md). Overlapping topics are cross-linked below.

## 1. What counts as an integration test

There is no single definition, and the sources say so.

- **Fowler: narrow vs. broad** [1]. A *narrow* integration test exercises only the code in your service that talks to another service, usually against a test double (in-process or over the wire). It is often no bigger than a unit test and uses the same framework. A *broad* integration test needs live versions of all services and a real test environment. Fowler prefers "end-to-end" or "system test" for the broad kind and recommends the narrow style as faster and more resilient.
- **Google: size vs. scope** [6]. Google separates *size* (resources: small = single process, no I/O; medium = multiple processes, network limited to localhost; large = multiple machines) from *scope* (how much code is exercised: narrow = unit, medium = integration, large = end-to-end). A medium-scope test can still be a small or medium-size test.
- **Google Testing Blog (Wacker)** [10]: an integration test takes a small group of units, "often two units", and checks that they work together. You only need to "think a little larger" than a unit test.
- **Practical Test Pyramid (Vocke, on Fowler's site)** [2]: tests of your app's integration with things outside it (databases, filesystem, other services), one integration point at a time. Write them wherever data is serialised or deserialised: REST calls, DB access, queues, files.
- **Khorikov** [17][18]: an integration test touches at least one out-of-process dependency; a unit test touches none. (Book ch. 8 makes this formal but was not readable [15].)
- **Kent C. Dodds** [5]: integration tests exercise several units together, mocking only at boundaries such as HTTP.
- **Microsoft ASP.NET Core** [7]: tests that exercise the app's infrastructure (database, file system, network, request pipeline) with the same components as production.

Practical upshot: when a team says "integration test", ask which of these they mean. Fowler notes the same disagreement explains much of the pyramid-vs-trophy debate [3].

## 2. Balance against unit and end-to-end tests

- **Pyramid** [3][2][10]: many fast unit tests, fewer integration/service tests, very few UI or end-to-end tests. Fowler's reasons against a top-heavy suite: broad tests are slow, brittle, non-deterministic and costly [3]. Google's first-guess split is 70/20/10 (unit/integration/e2e) on the blog [10] and about 80/15/5 in the SWE book [6]; both say the exact mix varies but the shape should hold.
- **Anti-patterns** [6][10]: the *ice cream cone* (mostly e2e) and the *hourglass* (many unit and e2e tests, few integration tests, which SWE book ch. 11 attributes to tight coupling) [6].
- **Why Google avoids e2e-heavy suites** [10]: a good feedback loop is fast, reliable and isolates failures; e2e tests do poorly on all three. Wacker's worked example shows a team losing a week to sign-in bugs, a partner's bad build and lab hardware failures in their e2e environment.
- **Testing Trophy** [5]: static, unit, integration, e2e, with integration as the biggest layer, based on the slogan "Write tests. Not too many. Mostly integration." Dodds frames it as return on investment (confidence per unit of time). He scopes it to a single codebase, mainly frontends and monoliths, and not microservices.
- **Reconciling them**: Fowler notes the pyramid assumes broad tests are slow and brittle; if your higher-level tests are fast and reliable, you need fewer low-level ones [3]. Many trophy "integration tests" (render a component with its real children, mock only HTTP) would count as sociable unit tests or narrow integration tests in Fowler's vocabulary [1].
- **Push tests down** [2]: write each test at the lowest level that can catch the bug; delete higher-level tests that duplicate lower-level coverage. When a high-level test fails, first reproduce the bug in a unit test [3].
- **How many integration tests**: Microsoft says that if a behaviour can be tested with either a unit or an integration test, choose the unit test, and a few read/write/update/delete tests usually cover a DB component [7]. Khorikov says to use them for "the most important code paths only" [18]: happy paths and hard edge cases, not 100% coverage.

See [unit-test-best-practices.md](unit-test-best-practices.md) §1 and §3 for what belongs at the unit level.

## 3. Managed vs. unmanaged dependencies: real or double?

- **Khorikov's rule** [17]. *Managed* dependencies are out-of-process dependencies only your app can reach (typically its own database). Other systems can't see how you talk to them, so the interaction is an implementation detail: **use the real thing**. *Unmanaged* dependencies (SMTP, a shared message bus, third-party APIs) are visible to other systems, so your interaction with them is observable behaviour that must stay backward compatible: **replace them with mocks** and assert on the messages sent. Mocking a managed dependency makes tests brittle (for example, a test breaks when you split a table) [17]. In an older post he recommends wrapping unmanaged dependencies in your own gateway and preferring spies over mocks [18].
- **Google** [8]: prefer real implementations (classical style) for fidelity. Use a double only when the real thing is too slow, non-deterministic, or too hard to construct. The preferred double is a **fake** written and maintained by the team that owns the real implementation, checked by contract tests that run against both fake and real [8].
- **Google ch. 14** [9]: don't call real third-party APIs in automated tests; split tests at third-party boundaries. Hand-written mocks of other teams' services go stale with no signal to update them ("unfaithful doubles").
- **Fowler** [1][4]: narrow integration tests against doubles are fine *if* contract tests keep the doubles honest (see §6).
- **Kent C. Dodds** [5]: mock at the network boundary (e.g. MSW for HTTP) and run everything else for real.

This sharpens the "mock at the system boundary" point in [unit-test-best-practices.md](unit-test-best-practices.md) (general-knowledge section): Khorikov's managed/unmanaged split says *which* boundaries.

## 4. Real databases and services: containers vs. in-memory fakes

- **The case against in-memory DB substitutes.**
  - Vocke [2]: tests against H2 while production runs PostgreSQL is risky, because you're testing a different database type; run the real one locally where possible.
  - Testcontainers [11]: in-memory substitutes lack production features (H2 vs. Postgres/Oracle) and push feedback late, as a query can pass on H2 and fail after deployment.
  - EF Core docs [14]: SQLite and the EF in-memory provider behave differently from SQL Server (case sensitivity, unsupported queries, provider-specific functions, raw SQL). The in-memory provider is "highly discouraged": no transactions, no raw SQL, and slower than SQLite. Mocking `DbSet` for queries should be avoided.
  - Khorikov's book has a section titled "Avoid in-memory databases" (10.3.3) per secondary reports [19]; I could not read it.
- **"Real DB is slow" is mostly a myth** [14]: Microsoft says local DB tests with modest data are very fast. EF Core runs over 30,000 tests against SQL Server in a few minutes on every commit. They say turning to an in-memory fake for speed is "almost never actually the case" needed.
- **Microsoft's two pages differ.** The ASP.NET Core integration-test page [7] still shows SQLite in-memory as its recommended *sample* and calls the EF in-memory provider fine only for limited testing; the EF Core testing-strategy page [14] recommends the real database first, then a repository-layer double, with SQLite only as a fallback. Treat the EF Core page as the more specific guidance.
- **Containers.** Testcontainers starts real dependencies in Docker per test run, needs no pre-provisioned infrastructure, keeps container definitions in the test code, runs from the IDE, gives parallel CI pipelines isolated services, and always removes containers afterwards [11]. It maps each exposed port to a **random free host port** to avoid collisions; read it back with `getMappedPort()` and `getHost()` rather than hard-coding `localhost:5432` [12]. Wait strategies (port listening, HTTP status, log line, Docker healthcheck) make sure the container is actually ready; the default port wait is 60 seconds [13].
- **Hermetic servers** [21]: Google's "server in a box". Inject every connection (flags, DI), bundle static files, make the datastore fakeable, fake the connections the test doesn't exercise, and provide helpers to seed data and log the request path. The trade-offs are slower startup, resource limits, and much smaller datasets than production.
- **When doubles are still right** [14]: simulating failures (e.g. the DB going down) and services you can't run locally because of rate limits or no test environment. Vocke suggests a dedicated test instance or WireMock for those [2].

## 5. Test data setup, isolation and cleanup

- **Hermetic tests** [6]: each test holds its own setup and teardown, assumes little about the environment or run order, and shares no state such as a shared database.
- **Rebuild state, don't inherit it** [20]: Fowler prefers building the starting state from scratch for each test; alternatives are cleaning up after each test or wrapping it in a rolled-back transaction. Use a shared fixture only when rebuilding is too slow, and make tear-down failures loud.
- **The EF Core playbook** [16], which generalises beyond .NET:
  - Create and seed a shared test DB **once** per run (behind a lock if several test classes share it).
  - **Read-only tests** can share the DB and run in parallel freely.
  - **Write tests**: begin a transaction and let it roll back at the end. Consider starting the transaction inside the fixture so nobody forgets.
  - **Tests whose production code manages its own transactions** can't use the rollback trick, since databases rarely support nested transactions. Give them a separate DB, reset it after each test, and disable parallelism for that group.
  - Put these three categories in separate classes.
  - **Use multiple databases** to parallelise write tests; "creating and using many test databases isn't problematic".
  - Fast cleanup: raw `DELETE` or a tool like Respawn instead of ORM deletes.
  - Think hard about seed data up front: changing it later breaks existing tests.
- **ASP.NET Core** [7]: tests that change data should reseed first, because another test may have deleted the rows they rely on. Replace services per test with `ConfigureTestServices`, and authenticate through a test auth handler.
- **Khorikov** [15]: ch. 10 covers transaction management in tests, the test data life cycle, and migration-based schema delivery (which he prefers), but the body was not readable.
- **Realistic data** [9]: SWE book ch. 14 contrasts handcrafted seed data (flexible but shaped by the author's biases), copied production data (realistic), and sampled data (coverage with less volume). Seeding can bypass the service's own validation.

From general knowledge (not confirmed in sources read): a common lighter-weight alternative to per-test databases is to give each test unique keys (random IDs or names) so tests can share a DB without colliding. This is also how singleton containers [22] are usually kept safe.

## 6. Contract testing

- **Purpose** [4]: a contract test checks that a test double still matches the real service. Your fast tests run against the double; the contract test catches drift. Run it on the *external service's* schedule (roughly daily is usually enough), outside the main pipeline. A failure should prompt updating the doubles and talking to the provider, not necessarily a red build. Check response *format*, not exact data.
- **Consumer-driven contracts (CDC)** [2][23][24]: the consumer's tests define what it needs. In Pact, the consumer test runs against a Pact mock provider that records each request/response pair into a pact file. The provider then replays those requests against the real provider and checks it returns at least the expected data, using *provider states* to set up preconditions (e.g. "user 42 exists"). Only what consumers actually use gets tested, so providers can change unused behaviour freely [23].
- **Gating deploys** [26]: the Pact Broker stores which consumer and provider versions have verified each other (the "Pact Matrix"). `can-i-deploy` checks whether a version is compatible with what is already in the target environment before deploy; `record-deployment` updates the record afterwards.
- **Why instead of broad e2e** [25]: fast local feedback, a clear pointer to what broke, less shared environment to maintain, and visibility of which consumers a change would break. Pact positions e2e as complementary, kept as a small smoke suite.
- **When Pact is a poor fit** [27]: public APIs with unknown consumers; functional testing of the provider (Pact checks message shape, not business logic); pass-through APIs (e.g. a BFF) whose important effect is downstream; performance testing; teams that don't talk to each other; providers that can't control their response data.
- **Google** [9] also endorses consumer-driven contracts for validating doubles, and **record/replay proxies** as an alternative: record real traffic post-submit, replay it in presubmit, and re-record when requests change.

## 7. Flakiness and determinism

- **Scale of the problem.** At Google, about 1.5% of test runs are flaky, almost 16% of tests have *some* flakiness, and 84% of observed pass-to-fail transitions in post-submit involved a flaky test [28]. Flakiness grows with test size: 0.5% of small, 1.6% of medium and 14% of large tests flaked in a week, and binary size and RAM correlate strongly with flakiness [29]. When a stable test became flaky and the change could be traced to a code change, the cause was a real production bug about one time in six (reported in the author's comment replies; secondhand) [29]. SWE book: at around 1% flakiness, tests start to lose their value [6].
- **Why it matters** [10][28][20]: flaky tests teach people to ignore failures, including real ones. Fowler says a test that passes only sometimes is useless and infects the suite [20].
- **Causes** [6][28][29]: clock time, thread scheduling, network latency, concurrency, non-deterministic or undefined behaviour, flaky third-party code, infrastructure, random numbers, and timeouts.
- **Async and timeouts:**
  - Never use bare sleeps. Prefer callbacks or events; otherwise poll at a short interval against a generous overall timeout, and fail with a clear timeout error [20][9].
  - Make production timeouts and delays configurable so tests can lower them, and make timeout failures obvious instead of silently handled [9].
  - Move logic into code you can test synchronously [20].
  - For containers, use explicit readiness waits rather than sleeping until the service "should" be up [13].
- **Time and randomness** [20]: wrap the system clock and substitute a fixed value in tests; seed or stub randomness.
- **Resource leaks** [20]: use small pools in tests (even size 1) so a leak fails fast and points at the leaking test.
- **Retries and quarantine:**
  - Google offers re-running failed tests, auto-retry, and a "flaky" mark that reports failure only after 3 failures in a row, but admits this encourages ignoring flakiness and delays real breakages (a 15-minute test can take 45 minutes to confirm) [28].
  - Auto-quarantine takes a too-flaky test off the critical path and files a bug, but "could easily mask a real race condition" [28].
  - Fowler: quarantine, but cap the quarantine's size or age and fix quickly [20].
  - SWE book: auto-reruns trade CPU for engineer time but delay root-cause fixes [6].
  - Net position: retries are a mitigation, never a fix.
- **Shrink the test** [29][9]: the strongest lever is reducing test size and scope, and splitting large tests.

See also [identifying-bad-tests.md](identifying-bad-tests.md) §"Flaky-test detection".

## 8. Speed and parallelism

- Integration tests are slower than unit tests because they start real components [2]; keep them focused (§2).
- **SWE book** [9]: reduce scope or split tests so they run in parallel; react to events instead of sleeping; use prebuilt binaries for peer dependencies; keep tests as small as fidelity allows. Ch. 13 adds that parallel runs and build caching offset the cost of real implementations [8].
- **Database parallelism** [16]: read-only tests parallelise freely; write tests parallelise if each is in a rolled-back transaction or each group has its own database; tests that manage their own transactions must run serially. In xUnit, collection fixtures disable parallelism between classes, so prefer class fixtures with a lock for shared setup.
- **Container startup cost**: Testcontainers' singleton-container pattern starts one container per suite in a static base class, and the Ryuk sidecar stops it at the end [22]. That docs page does not discuss the resulting shared-state risk; isolating data then becomes your job (general knowledge).
- **Random ports** let parallel runs and other local software coexist [12].
- **Khorikov (2016)** said integration tests "can't run in parallel" because they share the DB [18]; the EF Core per-database and transaction techniques [16] and per-pipeline containers [11] are the modern answers to that.
- Speeding up DB setup: reuse the DB across local runs temporarily, but not in CI, because the schema can go stale [16].

## 9. CI concerns

- **Stage by speed and scope, not test type** [2]: fast narrow integration tests can run with unit tests in the first stage; Fowler says narrow tests can run early in the pipeline, with broad e2e as a small final smoke test [1].
- **Same tests locally and in CI**: Testcontainers lets developers run integration tests from the IDE without waiting for CI, and gives each parallel pipeline its own isolated services [11]. Docker images make installing databases easy in CI [16]. `getHost()` exists because some CI environments don't expose containers on localhost [12].
- **Contract tests in CI** [4][26]: the provider verifies consumer pacts in its own pipeline; `can-i-deploy` gates deployment; Fowler's style of contract test against a real external service runs on a schedule outside the main build.
- **Presubmit vs. post-submit** [9][21]: Google runs record/replay tests in presubmit and records post-submit; some hermetic-server suites run on continuous builds, others on an interval with a binary search to find the breaking change (the latter from author replies in comments; secondhand).
- **Ownership** [9]: every larger test needs a documented owner, or it rots and failures take longer to fix.
- **Configuration** [9]: config causes many major outages and unit tests can't check it against the binary; keep config in version control and cover it with larger tests. Microsoft adds: keep integration tests in a separate project so CI can choose which suites run [7].
- **Flaky-test handling in CI**: see §7. Treat flaky mark, retry and quarantine as visible debt with a time limit.

## From general knowledge (not from the sources read)
- Run migrations (not `EnsureCreated`-style schema generation) against the test database so the schema under test matches what production will get. Khorikov's preference for migration-based delivery [15] points the same way, but his reasoning wasn't readable.
- Pin container image versions to the production version to keep fidelity and avoid surprise upgrades in CI.
- Tag or separate integration suites (e.g. by test category) so developers can run the fast tier on every save and the full tier before pushing.

## Gaps / not confirmed
- **Khorikov's book, ch. 8 and 10**: only the introductions and section headings were readable on Manning's livebook [15]; O'Reilly returned 403. His views here come from his own blog posts [17][18], and the 2016 post predates the book. The book's guidance on how many integration tests to write, cleanup strategy (rumoured "clean up at the start of the test") and "Avoid in-memory databases" (10.3.3, known only from a secondary GitHub discussion [19]) is **unconfirmed**.
- **Google Testing Blog**: WebFetch returned only comments for these posts. The full bodies of [10], [21], [28] and [29] were read by downloading the raw HTML. A few details are cited from author replies in comments and marked secondhand.
- **Testcontainers**: no official guidance found on data isolation within a shared (singleton) container, or on container reuse between runs (`withReuse`). These weren't read.
- **Microsoft ASP.NET Core page**: only the first ~100k characters of a 268k-character page were processed; any later guidance on parallelism was not read.
- **Kent C. Dodds**: only the trophy/classifications post was read, not his longer "Write tests. Not too many. Mostly integration." post.
- Message-queue and event-driven integration testing (Pact message pacts, async contracts) wasn't covered in depth.

## Possible follow-ups
- Read Khorikov ch. 8 and 10 in full (needs book access) to confirm the cleanup and in-memory-DB claims.
- Integration testing for async and messaging systems (Pact message contracts, outbox, eventual-consistency assertions).
- A concrete Testcontainers recipe for this repo's stack: singleton container, per-test isolation, CI runner Docker setup.
- Turn §5 and §7 into a checklist for the `tdd` and `test-smells` skills.

## Sources
1. [IntegrationTest (Martin Fowler, bliki)](https://martinfowler.com/bliki/IntegrationTest.html)
2. [The Practical Test Pyramid (Ham Vocke, martinfowler.com, 2018)](https://martinfowler.com/articles/practical-test-pyramid.html)
3. [TestPyramid (Martin Fowler, bliki)](https://martinfowler.com/bliki/TestPyramid.html)
4. [ContractTest (Martin Fowler, bliki)](https://martinfowler.com/bliki/ContractTest.html)
5. [The Testing Trophy and Testing Classifications (Kent C. Dodds)](https://kentcdodds.com/blog/the-testing-trophy-and-testing-classifications)
6. [Testing Overview (Software Engineering at Google, ch. 11)](https://abseil.io/resources/swe-book/html/ch11.html)
7. [Integration tests in ASP.NET Core (Microsoft Learn)](https://learn.microsoft.com/en-us/aspnet/core/test/integration-tests)
8. [Test Doubles (Software Engineering at Google, ch. 13)](https://abseil.io/resources/swe-book/html/ch13.html)
9. [Larger Testing (Software Engineering at Google, ch. 14)](https://abseil.io/resources/swe-book/html/ch14.html)
10. [Just Say No to More End-to-End Tests (Mike Wacker, Google Testing Blog, 2015)](https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html)
11. [Introducing Testcontainers (Testcontainers guide)](https://testcontainers.com/guides/introducing-testcontainers/)
12. [Networking and communicating with containers (Testcontainers for Java)](https://java.testcontainers.org/features/networking/)
13. [Waiting for containers to start or be ready (Testcontainers for Java)](https://java.testcontainers.org/features/startup_and_waits/)
14. [Choosing a testing strategy (EF Core, Microsoft Learn)](https://learn.microsoft.com/en-us/ef/core/testing/choosing-a-testing-strategy)
15. [Unit Testing Principles, Practices, and Patterns, ch. 8 and ch. 10 (Khorikov, Manning livebook; intros and headings only)](https://livebook.manning.com/book/unit-testing/chapter-8) / [ch. 10](https://livebook.manning.com/book/unit-testing/chapter-10)
16. [Testing against your production database system (EF Core, Microsoft Learn)](https://learn.microsoft.com/en-us/ef/core/testing/testing-with-the-database)
17. [When to mock (Vladimir Khorikov, Enterprise Craftsmanship, 2020)](https://enterprisecraftsmanship.com/posts/when-to-mock/)
18. [Pragmatic integration testing (Vladimir Khorikov, Enterprise Craftsmanship, 2016)](https://enterprisecraftsmanship.com/posts/pragmatic-integration-testing/)
19. [Unit Testing and what to do with the database? (GitHub discussion; secondary)](https://github.com/techexcellenceio/community/discussions/31)
20. [Eradicating Non-Determinism in Tests (Martin Fowler)](https://martinfowler.com/articles/nonDeterminism.html)
21. [Hermetic Servers (Narla and Salas, Google Testing Blog, 2012)](https://testing.googleblog.com/2012/10/hermetic-servers.html)
22. [Manual container lifecycle control / singleton containers (Testcontainers for Java)](https://java.testcontainers.org/test_framework_integration/manual_lifecycle_control/)
23. [Introduction (Pact docs)](https://docs.pact.io/)
24. [How Pact works (Pact docs)](https://docs.pact.io/getting_started/how_pact_works)
25. [Convince me (Pact docs FAQ)](https://docs.pact.io/faq/convinceme)
26. [Can I Deploy (Pact Broker docs)](https://docs.pact.io/pact_broker/can_i_deploy)
27. [What is Pact good for? (Pact docs)](https://docs.pact.io/getting_started/what_is_pact_good_for)
28. [Flaky Tests at Google and How We Mitigate Them (John Micco, Google Testing Blog, 2016)](https://testing.googleblog.com/2016/05/flaky-tests-at-google-and-how-we.html)
29. [Where do our flaky tests come from? (Jeff Listfield, Google Testing Blog, 2017)](https://testing.googleblog.com/2017/04/where-do-our-flaky-tests-come-from.html)

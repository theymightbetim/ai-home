# Unit Test Best Practices

Research date: 2026-12-01

Synthesis of web search results plus a few points from general knowledge (marked). Several primary sources (Google's blog posts, Khorikov's book) were only available as summaries or page headers, so some claims are secondary.

## Where the sources agree

### 1. Test behavior, not implementation
- Tests should assert on what a unit does for its callers. Tests that mirror internal structure break on harmless refactors.
- Google calls these "change-detector tests". Fuchsia's guide also says not to test details that don't matter to the client.
- Khorikov's anti-pattern list includes testing private methods and exposing private state just so tests can reach it.

### 2. Keep tests isolated and deterministic
- Don't depend on infrastructure such as the network, a database, the clock, or shared state (Microsoft .NET guidance).
- Flaky tests (they fail falsely, then pass on retry) cost more to maintain and slow down the suite (Fuchsia).

### 3. Be deliberate with test doubles
- The Google SWE book (Abseil ch. 13) frames this around fidelity: how closely a double behaves like the real thing.
- Hand-written mocks can drift from the real service without anyone noticing. Fakes maintained by the owner of the real thing reduce that risk.
- Over-mocking ("solitary tests everywhere") makes tests brittle and heavy on setup. Heavy setup is a smell in its own right.
- Doubles need to be backed by larger tests that exercise the real implementation.

### 4. Structure and naming
- Arrange-Act-Assert is the common structure (IBM, Educative).
- Give tests descriptive names that say what behavior they check.
- Keep assertions to what the use case needs. Parasoft notes one assertion per test can be too restrictive.

### 5. Coverage is not quality
- Microsoft explicitly warns that a high coverage percentage isn't an indicator of success.

### 6. Property-based testing
- State properties that should hold across many generated inputs, instead of checking fixed examples (Educative).

## From general knowledge (not from the searches)
- Khorikov's four pillars of a good test: protection against regressions, resistance to refactoring, fast feedback, maintainability. A useful lens for judging any test.
- Mock at the system boundary (external API, email sender), not between your own classes.
- Fix or delete flaky tests quickly; a suite people don't trust gets ignored.

## Gaps / not confirmed
- Full text of Google's "Test Behavior, Not Implementation" post was not read.
- Khorikov's own argument on when mocks are appropriate (chapters 9 and 11) was not read.
- Several anti-pattern hits were blogs and AI-tool "skill" pages; treat as secondary.

## Possible follow-ups
- Mocks vs. fakes in depth
- What to cover with unit tests vs. integration tests
- Concrete patterns for a specific language/framework

## Sources
- [11 unit testing best practices (IBM)](https://www.ibm.com/think/insights/unit-testing-best-practices)
- [Unit testing best practices (Microsoft .NET)](https://learn.microsoft.com/dotnet/core/testing/unit-testing-best-practices)
- [Best practices for unit testing (WooCommerce)](https://developer.woocommerce.com/testing-extensions-and-maintaining-quality-code/best-practices-for-unit-testing/)
- [Unit testing best practices (Parasoft)](https://parasoft.com/blog/unit-testing-best-practices/)
- [All about unit testing: 11 best practices (Educative)](https://www.educative.io/blog/unit-testing-best-practices-overview)
- [Testing on the Toilet: Test Behavior, Not Implementation (Google)](https://testing.googleblog.com/2013/08/testing-on-toilet-test-behavior-not.html)
- [Testing on the Toilet: Change-Detector Tests (Google)](https://testing.googleblog.com/2015/01/testing-on-toilet-change-detector-tests.html)
- [Test Doubles (Software Engineering at Google, ch. 13)](https://abseil.io/resources/swe-book/html/ch13)
- [Larger Testing (Software Engineering at Google, ch. 14)](https://abseil.io/resources/swe-book/html/ch14.html)
- [Fuchsia testing best practices](https://fuchsia.googlesource.com/fuchsia/+show/e669633b7e3f70baf97732fccdfa43f4de4ce64d/docs/contribute/testing/best-practices.md)
- [Unit Testing Principles, Practices, and Patterns (Khorikov, O'Reilly)](https://www.oreilly.com/library/view/unit-testing-principles/9781617296277/Text/kindle_split_024.html)
- [Top 10 Unit Testing Anti-Patterns in .NET](https://jopr.org/blog/detail/top-10-unit-testing-antipatterns-in-dotnet)

# Identifying bad tests

Bad tests are well-catalogued in the literature: the test-smell concept originates with van Deursen et al. (2001) and was expanded into a full taxonomy by Meszaros, then consolidated by systematic reviews (Garousi & Küçük). Detection techniques form a spectrum from fully mechanical (lint rules, static smell detectors) through semi-mechanical (coverage heuristics, mutation testing, flaky-test reruns) to judgement-only (tautologies, spec mismatch). No single technique suffices: mechanical detectors find structural smells but cannot tell a meaningful assertion from a vacuous one, and mutation testing — the strongest oracle for assertion quality — is too expensive to run continuously on large suites.

## Test-smell catalogs

Van Deursen et al. introduced 11 test smells — Mystery Guest, Resource Optimism, Test Run War, General Fixture, Eager Test, Lazy Test, Assertion Roulette, Indirect Testing, For Testers Only, Sensitive Equality, Test Code Duplication — each paired with a test-specific refactoring [1]. Meszaros's *xUnit Test Patterns* expanded this into a book-length catalog of test smells, test patterns and fixture strategies; the smell catalog is freely available on his site [2]. Garousi & Küçük's systematic literature review of test smells across industry and academia consolidates the catalogs and catalogs detection tools [3]; the EASE 2021 systematic mapping study of detection tools is the companion tool-focused review [4].

Recurring smells across catalogs:

| Smell | van Deursen 2001 [1] | Meszaros (xUnit) [2] | Garousi & Küçük SLR [3] |
|---|---|---|---|
| Assertion Roulette (unexplained assertions) | ✓ | ✓ | ✓ |
| Eager Test (tests several methods) | ✓ | ✓ | ✓ |
| Mystery Guest (hidden external resource) | ✓ | ✓ | ✓ |
| Test Code Duplication | ✓ | ✓ | ✓ |
| General/Obscure Fixture | ✓ | ✓ | ✓ |
| Sensitive Equality (fragile comparisons) | ✓ | ✓ | ✓ |
| Resource Optimism / Test Run War (environment coupling) | ✓ | ✓ | ✓ |
| Conditional test logic | — | ✓ | ✓ |
| Fragile/obscure test (implementation coupling) | partial (Indirect Testing) | ✓ | ✓ |
| Assertion-free / missing assertions | — | partial | ✓ |

## Detection techniques

### Static analysis and linting

The most mechanical layer. `eslint-plugin-jest` provides rules such as `no-conditional-in-test` (flags if/else and ternaries in tests, per Meszaros's conditional-logic smell), `no-focused-tests`, `no-identical-title` and `valid-expect` [5]. SonarSource ships test-quality rules across languages, e.g. java:S2699 "Tests should include assertions" (fires on assertion-free tests) and java:S2187 "no assertion in test" variants for common frameworks [6][7]. In the research world, the testsmells.org toolchain (tsDetect/TestSmellDetector) statically detects ~19 Meszaros-derived smells in JUnit test code and is the reference implementation used in most empirical studies [8]; the EASE 2021 mapping study enumerates the wider family of such detectors [4].

**Catches / misses / cost**: catches structural smells (conditionals, assertion absence, duplication patterns) at near-zero cost in CI; misses everything semantic — whether the assertion is meaningful, tautological, or matches the spec; high false-positive/negative rates for context-dependent smells.

### Mutation testing

Mutation testing seeds small faults (mutants) into production code and measures what fraction the test suite kills; surviving mutants localize weak or missing assertions. PIT is the standard JVM tool [9], Stryker covers JavaScript/TypeScript, C# and Scala [10], and mutmut covers Python [11]. The score is computed against *executed* mutants, so it directly exposes assertion-free tests and vacuous assertions that coverage counts as covered [12]. Practical limits: mutation testing multiplies test-suite runtime by the mutant count (thousands), produces equivalent mutants that can never be killed, and requires human triage of survivors — hence it is typically run on changed code or periodically rather than per-commit [12][9].

**Catches / misses / cost**: the only technique that measures assertion *strength*; catches assertion-free tests, weak assertions, missing boundary cases. Misses tautologies-by-construction in some cases (the tautology passes both before and after mutation but mutants elsewhere still survive) and says nothing about readability, coupling or spec mismatch. Cost: high — minutes to hours; use incremental/diff-scoped runs.

### Coverage-based heuristics

Line/branch coverage identifies only the *untested* — it cannot distinguish a strong test from an assertion-free execution of the same line. Google's own coverage guidance stresses that coverage is a necessary-but-insufficient signal and warns against treating a percentage as a quality target, since it incentives gaming [13]. Fowler's canonical essay argues the same: high coverage is a sign of a good suite only when you didn't aim for the number; coverage is useful for finding untested code, not for proving testedness [14]. Useful mechanical heuristics: flag tests that execute code but contain no assertions (cross-reference coverage with assertion presence), and flag coverage increases unaccompanied by new assertions.

**Catches / misses / cost**: catches missing coverage cheaply and is already in most CI; misses everything about assertion quality, is gameable (assertion-free smoke runs), and misleads when used as a target. Cost: negligible.

### Flaky-test detection

Flakiness is itself a bad-test signal: Google reports that almost 16% of its tests show some level of flakiness, and its presubmit mitigation includes re-running failing tests and auto-quarantining tests whose flakiness gets too high — quarantining is damage control, since a flaky test erodes trust in the suite [15]. Google's follow-up data post shows test size strongly predicts flakiness, with larger tests flakier [16]. Meta's published approach is probabilistic rather than binary: their Probabilistic Flakiness Score instruments tests to measure outcome variability under controlled concurrency perturbations, surfacing flaky tests — and the root causes inside them — without needing many blind reruns [17].

**Catches / misses / cost**: catches nondeterministic tests — resource optimism, test-run wars, timing assumptions. Misses deterministic badness entirely. Cost: rerun-based detection is expensive at scale and probabilistic in its verdicts; instrumentation-based detection needs infrastructure investment.

### LLM/code-review-era heuristics

No credible primary-source, peer-reviewed or first-party-vendor standard exists yet for LLM-based test-quality assessment; published academic work so far focuses on ML classification of known smell types rather than semantic judgement (e.g. machine-learning smell detection extending tsDetect features [18]). In practice, LLM review is best framed as automating the judgement questions in the next section — that framing is this document's analysis, not a sourced claim.

**Catches / misses / cost**: potentially catches semantic smells static tools cannot; misses nothing by design but hallucinates; cost per test is high relative to linting. Treat as experimental.

## What still needs judgement

The smells no current tool reliably detects are the semantic ones:

- **Tautological tests** — expected value recomputed the way the code computes it. Requires knowing the domain, not just the code; a tool cannot tell an oracle literal from a re-derivation in general.
- **Spec mismatch** — the test is correct and strong but asserts the wrong behavior. Requires reading the spec/ticket, which tools don't have.
- **Missing edge cases** — absence is invisible to static analysis; mutation testing approximates it but only for mutation-representable faults.
- **Wrong seam / over-mocked internals** — partially lintable, but whether a mock crosses an architectural boundary is a design judgement. Fowler's classical vs. mockist distinction is the canonical primary source for why this is a judgement call [19].
- **Test as documentation** — whether a test communicates intent is inherently a readability judgement.

Practitioner review questions distilled from the primary sources: Does the test fail if the behavior breaks? (mutation-testing mindset [12]) Where does the expected value come from — an independent truth or the implementation? [1][2] Can you tell which assertion failed and why from the failure message alone? (Assertion Roulette [1]) Does the test depend on anything not set up in the test itself? (Mystery Guest / Resource Optimism [1]) Would the test survive a behavior-preserving refactor? [19][2]

## Sources

1. van Deursen, Moonen, van den Bergh, Kok — *Refactoring Test Code* (CWI report SEN-R0119, 2001): https://ir.cwi.nl/pub/4324/04324D.pdf
2. Meszaros — *xUnit Test Patterns* smell catalog: http://xunitpatterns.com/Test%20Smells.html
3. Garousi & Küçük — *Smells in software test code: A survey of knowledge in industry and academia* (JSS 2018): https://www.sciencedirect.com/science/article/abs/pii/S0164121217303060
4. Aljedaani et al. — *Test Smell Detection Tools: A Systematic Mapping Study* (EASE 2021): https://testsmells.org/assets/publications/EASE2021_TechnicalPaper.pdf
5. eslint-plugin-jest — `no-conditional-in-test` rule docs: https://github.com/jest-community/eslint-plugin-jest/blob/main/docs/rules/no-conditional-in-test.md
6. SonarSource — java:S2699 "Tests should include assertions": https://rules.sonarsource.com/java/RSPEC-2699/
7. SonarSource — java:S2187: https://rules.sonarsource.com/java/RSPEC-2187/
8. testsmells.org — TestSmellDetector (tsDetect) tool: https://testsmells.org/ and https://github.com/TestSmells/TestSmellDetector
9. PIT mutation testing (official site): https://pitest.org/
10. Stryker mutator (official docs): https://stryker-mutator.io/
11. mutmut (official docs): https://mutmut.readthedocs.io/en/latest/
12. PIT — basic mutation-testing concepts: https://pitest.org/quickstart/basic_concepts/
13. Google Testing Blog — *Code Coverage Best Practices* (2020): https://testing.googleblog.com/2020/08/code-coverage-best-practices.html
14. Fowler — *TestCoverage* bliki: https://martinfowler.com/bliki/TestCoverage.html
15. Google Testing Blog — *Flaky Tests at Google and How We Mitigate Them* (2016): https://testing.googleblog.com/2016/05/flaky-tests-at-google-and-how-we.html
16. Google Testing Blog — *Where do our flaky tests come from?* (2017): https://testing.googleblog.com/2017/04/where-do-our-flaky-tests-come-from.html
17. Engineering at Meta — *Probabilistic flakiness: How do you test your tests?* (2020): https://engineering.fb.com/2020/12/10/developer-tools/probabilistic-flakiness/
18. Springer/EMSE — *Machine learning-based test smell detection* (2023): https://link.springer.com/article/10.1007/s10664-023-10436-2
19. Fowler — *Mocks Aren't Stubs*: https://martinfowler.com/articles/mocksArentStubs.html

## Relevance to the tdd skill

The skill's three anti-patterns map onto the catalogs but predate the detection framing. Implementation-coupled tests are Meszaros's Fragile/Obscure tests, and `no-conditional-in-test`-style linting plus the "survives a refactor" review question are cheap reinforcements worth adding to `tests.md`'s red-flag list. Tautological tests are confirmed as judgement-only by this research — no tool catches them — so the skill's "independent source of truth" rule is exactly right and could cite the Assertion Roulette / Sensitive Equality smells as adjacent mechanical warnings. Mutation testing is the biggest gap: it is the only oracle that verifies assertion strength, and a diff-scoped PIT/Stryker/mutmut run fits naturally into the skill's verification guidance — not as a per-cycle practice (too slow for red-green) but as a periodic or pre-merge audit, with explicit caveats about equivalent mutants and cost. Flakiness belongs in the skill too: Mystery Guest, Resource Optimism and Test Run War from van Deursen are the original names for what becomes flaky at scale, and "the test must be deterministic under rerun" is a natural seam-quality criterion. Finally, the review questions above could become a short pre-merge checklist in the skill, since the semantic smells are precisely the ones an agent reviewing its own tests is positioned to catch.

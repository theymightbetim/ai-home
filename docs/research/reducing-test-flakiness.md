# Reducing test flakiness

Flaky tests — tests that pass and fail on the same code — are the most-studied form of test-suite decay, and the evidence is now deep: root-cause taxonomies from Apache and Microsoft studies [1][4], order-dependence tooling and repair research from UIUC [2][3], rerun-validity statistics [9], and production flake-management systems at Google, Meta, Apple, Spotify and GitLab [11][12][13][14][15][16]. The picture is consistent: flakiness is dominated by timing/async and test-order dependencies, most flaky tests are born flaky, reruns are an expensive statistical crutch rather than a fix, and suites stay green only when measurement, new-test gating, and enforceable quarantine ownership exist together. Cross-references to existing notes: Google's 16% figure, Meta's Probabilistic Flakiness Score, and rerun/quarantine as detection are in [identifying-bad-tests.md](identifying-bad-tests.md); the no-sleep rule is in [testing-apis.md](testing-apis.md); this note adds causes, repairs, and suite-level economics.

## Why tests flake

The canonical taxonomy comes from Luo et al. (FSE 2014), who manually analyzed 201 flaky-test-fixing commits in Apache projects; the top three categories cover 77% of classifiable cases [1]. Percentages below are of those 161 classified commits; the Python row shows how the distribution shifts by ecosystem.

| Cause | Luo 2014 (Java/Apache) [1] | Python (22k PyPI projects) [9] | Recognition signature |
|---|---|---|---|
| Async wait (unenforced ordering; often `sleep`) | 45% | small; most async shows as network/timing | passes locally, fails on slow/loaded CI; failure rate varies with machine speed; contains sleeps or ad-hoc waits [1][12] |
| Concurrency in the CUT/test (races, atomicity, deadlock) | 20% | — | failure impossible to reproduce under debugger; intermittent exceptions like `ConcurrentModificationException` [1] |
| Test-order dependency (shared state pollution/assumption) | 12% | **59%** [9] | passes in full suite but fails alone (brittle), or passes alone but fails after another test (victim) [2][9] |
| Resource leak / IO / network / time / randomness / unordered collections / float | ~1–7% each | network+randomness most of remaining 13% | failures near midnight/timezone edges (Time), after GC pauses (unclosed files), on shared ports or connection pools [1] |
| Test infrastructure itself | not in the Apache taxonomy | **28%** | whole-suites fail together in time-correlated columns: dependency installation, disk space, memory pressure, CI worker contention [9][14] |
| Environment/platform dependence | only 4% of flakiness is platform-specific [1]; 96% reproduces cross-platform | — | test passes on dev OS, fails in CI container; locale/timezone/DPI/font rendering differences [5][17] |

Evidence details:

- **Async wait is the dominant single cause in Java.** 34% of async-wait flakes use a raw time delay to enforce ordering [1]. Fixes here dominate practice: 57% use `waitFor`-style condition polling (55% of which fully remove the flakiness), 27% merely adjust `sleep` (0% fully fix) [1].
- **Order dependence is larger than commit archaeology suggests.** iDFlakies (randomized test-order reruns) found 51% of 422 flaky tests in Java projects were victims of polluters [2][3]; in Python it is the majority cause [9]. Terminology: **polluter** dirties shared state a **victim** reads; a **brittle** depends on a **state-setter** running first [2].
- **Concurrency flakes reduce to simple cases:** failures simplify to at most two threads, and 97% involve only in-memory objects, not external resources [1].
- **Randomness/time:** unseeded or time-seeded RNGs collide (Microsoft RootFinder case: two `new Random().Next()` calls in the same clock tick produce identical values; `DateTime.UtcNow` granularity breaks equality assertions) [4]. Python adds a twist: hash randomization since 3.3 makes set/dict iteration order nondeterministic across processes [9].
- **78% of flaky tests are flaky from the first commit that adds them**; average time-to-fix in the Apache corpus was 388 days [1]. At Microsoft, 86% of flaky tests could not be reproduced locally even with 100 reruns — they flake only under CI conditions [4].
- **Flakiness is often a bug in the product, not the test:** 24% of fixes in Luo et al. modified the code under test, and 94% of those fixed a real bug [1]. Firefox builds with flaky failures shipped with significantly more crash reports than clean builds [7] — flakes are signal, not noise.

## Fixing a single flaky test

Cause → repair, per the sources:

| Cause | Repair (evidence) |
|---|---|
| Async wait | Replace sleep with **condition polling** against a generous timeout (`waitFor`, `expect.poll`, Awaitility). Luo: 55% of waitFor fixes fully remove flakiness vs 0% for sleep-tuning [1]. Google: make production timeouts configurable and shrink them in tests [17]. Spotify: poll application state to a known-good state before asserting — never "wait" statements [14] |
| Concurrency | No single dominant fix — 31% add locks, 25% make the code deterministic, 9% fix guard conditions [1]. Requires real root-causing; diffing passing/failing execution logs (RootFinder predicates) is Microsoft's industrial approach [4]. Treat as a product bug hunt, not a test patch [1][4] |
| Order dependency | 74% of fixes **clean shared state between runs** (setup/teardown restores statics, files, DB rows); rest remove the dependency or merge the tests [1]. iFixFlakies automates this: find a "cleaner" test or generate setup code so the victim passes in any order [3]. Design rule: each test arranges everything it needs (Spotify: "reset state entirely between tests") [14] |
| Randomness | Seed RNGs deterministically, or pass values as parameters instead of generating them (Microsoft's actual fix for the `Random()` collision) [4]. Account for the full range of generated values in assertions [1] |
| Time/timestamps | Inject a clock; never compare two live `UtcNow` reads for equality [4]. Control timezone in test env; Python unordered-collection flakes are fixed by sorting or order-insensitive assertions [9] |
| Network/IO/resources | Hermetic resource management: ephemeral ports, unique temp files/keys per test, close resources in teardown rather than relying on GC [1][17] |
| Environment | Pin locale/timezone/OS assumptions explicitly in the test or its config; don't rely on platform file-ordering [1][5] |
| Over-specific assertion | Redesign the assertion: comparing floats, timestamps, serialized blobs or rendered output exactly (Sensitive Equality) converts harmless nondeterminism into failures — assert on invariant properties instead [8] |

Repair difficulty: there is no silver bullet — fixing strategies vary by category, and Eck et al. found developers consider flaky tests a significant problem where the hardest causes to fix are the ones least studied (concurrency, order dependency) [5]. Average fix latency of ~388 days [1] shows diagnosis, not patching, is the bottleneck; Microsoft's lesson is that log-diffing passing vs failing runs is the most effective acceleration [4].

## Reducing suite-level flakiness

### Measurement

- **Flake rate per test** = outcome-flip frequency across runs of unchanged code; Google's TAP labels a test flaky if it ever passes on rerun of the same version, and reports ~16% of 4.2M tests show some flakiness while ~1.5% of test *runs* are flaky [4][11].
- **Rate-per-test is the wrong unit for impact**: Microsoft found no correlation between number of distinct flaky tests and number of builds broken by them — one project had the fewest flaky tests but 52% of builds failing [4]. Measure **build-impact** (builds blocked) alongside per-test rates.
- Apple ranks flaky tests with ML features (test history, source, authorship) rather than raw flip counts [13]; Meta's Probabilistic Flakiness Score perturbs concurrency/timing deliberately instead of blind reruns (covered in [identifying-bad-tests.md](identifying-bad-tests.md)) [12].
- Spotify's lesson: mere **visibility** — a per-team table of flaky tests, plus a heatmap distinguishing scattered failures (flakiness) from column-shaped failures (infrastructure) — cut org-wide flakiness from 6% to 4% in two months with no other intervention [14].

### Triage economics and rerun validity

- Reruns are the industry default but purely probabilistic: Google reruns failing presubmit tests up to 10x and spends 2–16% of its compute budget on reruns [1][4]. The statistical catch: Gruber et al. calculate that **~170 passing reruns are needed for 95% confidence that a test is non-flaky** — orders of magnitude beyond the 5–100 reruns used in practice, so "passes on retry" is weak evidence of either flakiness or correctness [9].
- Bayesian framing [inference]: a pass-on-retry only multiplies the odds of "flaky test or environment" vs "deterministic bug" by the likelihood ratio of the rerun outcome; it never reaches certainty, and the observation is equally consistent with a *real intermittent product bug*. Empirically this matters: 24% of flaky-test fixes patch real CUT bugs [1], and builds with ignored flaky failures ship more crashes [7]. Microsoft's paper states it directly: "ignoring flaky test failures is dangerous since a rerun test that passes might hide a real bug" [4].
- Cheaper detection than reruns exists: DeFlaker detects flakiness from coverage diffs without rerunning [10]; FlakeFlagger predicts flaky tests statically with precision/recall varying by project [6]; iDFlakies needs far fewer runs than brute-force reruns for order dependence [2]. Use reruns for *triaging individual failures*, detection methods for *measurement*.

### Order-dependence management at scale

- iDFlakies' methodology — rerun the suite in randomized orders and classify tests as order-dependent or not — is the reference detection approach, and NonDex does the equivalent inside a single JVM by randomizing underdetermined APIs (hash-map iteration order, etc.) [2][18]. Lam et al. recommend randomizing orders in CI to surface dependencies, at least periodically [2].
- Cost caveat: full random shuffling breaks brittle tests that were silently load-bearing, so run randomized-order jobs as a *separate non-blocking pipeline* or nightly job rather than the gating presubmit [inference from 2][9].

### Quarantine policy

- Google auto-quarantines tests above a flakiness threshold and removes them from the presubmit path; quarantine is damage control, since flakes erode trust in the whole suite [11].
- The failure mode is the graveyard: GitLab's handbook is the clearest public counter-design — flaky-test issues are auto-filed weekly, assigned to named Engineering Managers, ICs are expected to "drop what you're doing and fix the test today", issues unresolved after 24 hours escalate to Severity-3 production incidents, and issues auto-close only after 3 failure-free days [15]. Ownership (EM + IC), SLA (24h), expiry (auto-close/verification), and escalation are all explicit.
- Luo et al. warn against deletion-as-quarantine: flaky tests find real bugs (24% of fixes touch the CUT), so removing them reduces suite effectiveness [1].

### Prevention

- **Gate new tests, not the whole suite**: 78% of flaky tests are flaky when first written [1], so the highest-leverage control is running new/changed tests many times (and in randomized orders, under load) before merge — Google's own blog comments describe a "Reservoir" system looping new tests for a week off the critical path [11]; Spotify's Flakybot does exactly this per-PR: exercise the changed tests repeatedly and report flakiness pre-merge [14]. Datadog similarly recommends quality gates blocking commits that introduce flaky tests [16].
- **Static detection**: FlakeFlagger shows a large share of flakiness is predictable from test-code features alone (async-wait patterns, sleeps, network/file APIs) [6]; eslint/xunit-style linters can flag `sleep` in tests mechanically. NonDex-style randomization surfaces unordered-collection assumptions in Java [18].
- **Organizational**: the cultural cost is documented, not anecdotal — Microsoft developers ranked flaky tests the #2 blocker to deployment velocity [4]; Mozilla developers report losing trust in suite signals and ignoring failures [7][5]; Spotify frames it as "if you don't have confidence in your tests you are in no better position than a team with zero tests" [14]. Normalized red converts the suite into noise within weeks, which is why the quarantine SLA above exists.

## Diagnostic table

| Symptom | Likely cause | Fix |
|---|---|---|
| Fails only on loaded/slow CI; contains `sleep`/fixed delays | Async wait | Condition-poll with generous timeout [1] |
| Passes alone, fails in suite | Order dependency (polluter/victim) | Clean shared state in setup/teardown; find polluter via randomized-order runs [1][2] |
| Fails alone, passes in suite | Brittle depending on state-setter | Manufacture state in the test itself [2][14] |
| Intermittent only in CI, never reproducible locally | CI-environment-specific concurrency/timing (86% of Microsoft's flakes) [4] | Log-diff passing vs failing runs; stress/perturb under load [4][12] |
| Fails at midnight/date boundaries or after TZ changes | System-time dependence | Inject clock, freeze time [4] |
| Same "random" values collide sporadically | Time-seeded/unseeded RNG | Seed or parameterize [4] |
| Exception type varies (ConcurrentModification, deadlock) | Concurrency in CUT | Product bug: locks/determinism/guard fix [1] |
| Whole suite fails together in time-correlated bursts | Infrastructure (disk, memory, network of CI itself) | Not a test problem; fix CI workers, separate infra failures from test failures in dashboards [9][14] |
| Fails only on some OS/browser/screen | Platform/environment dependence (rare: 4%) | Pin environment assumptions in test config [1][5] |
| Passes on retry — is the code fine? | Unknown; rerun proves nothing (170 reruns for 95% confidence) [9] | Investigate; 24% of flakes are real product bugs [1][4] |

## Suite playbook

1. **Measure** — per-test flake rate *and* build-impact; visualize so flakiness vs infrastructure failures are distinguishable. Visibility alone measurably reduces flakiness [14][4].
2. **Stop the bleeding** — gate new/changed tests: repeated runs + randomized order pre-merge. Most flakes are born flaky; this is the cheapest intercept point [1][14].
3. **Triage the backlog** — quarantine with named owner, SLA, escalation, and auto-close after failure-free verification; fix in build-impact order, not flake-count order [15][4].
4. **Fix, don't delete** — prioritize async-wait and state-cleanup repairs (the dominant, mostly mechanical causes); treat concurrency flakes as product-bug hunts [1].
5. **Prevent** — lint against sleeps/network/randomness APIs in tests; periodic randomized-order and stress runs as non-blocking CI; replace blind reruns with cheaper detectors where possible [6][10][2].

## Sources

1. Luo, Hariri, Eloussi, Marinov — *An Empirical Analysis of Flaky Tests*, FSE 2014. https://mir.cs.illinois.edu/lamyaa/publications/fse14.pdf
2. Lam, Oei, Shi, Das, Marinov — *iDFlakies: A Framework for Detecting and Partially Classifying Flaky Tests*, ICST 2019. https://github.com/UT-SE-Research/iDFlakies (paper: http://mir.cs.illinois.edu/winglam/publications/2019/LamETAL19iDFlakies.pdf)
3. Shi, Lam, Oei, Xie, Marinov — *iFixFlakies: A Framework for Automatically Fixing Order-Dependent Flaky Tests*, ESEC/FSE 2019. https://mir.cs.illinois.edu/winglam/publications/2019/ShiETAL19iFixFlakies.pdf
4. Lam, Godefroid, Nath, Santhiar, Thummalapenta — *Root Causing Flaky Tests in a Large-Scale Industrial Setting*, ISSTA 2019. https://www.microsoft.com/en-us/research/uploads/prod/2019/11/LamETAL19RootFinder.pdf
5. Eck, Palomba, Castelluccio, Bacchelli — *Understanding Flaky Tests: The Developer's Perspective*, ESEC/FSE 2019. https://arxiv.org/abs/1907.01466
6. Alshammari, Morris, Hilton, Bell — *FlakeFlagger: Predicting Flakiness Without Rerunning Tests*, ICSE 2021. https://www.jonbell.net/preprint/icse21-flakeflagger.pdf
7. Castelluccio, Ocariza, Anvik, — *The impact of failing, flaky, and high failure tests on the number of crash reports associated with Firefox builds*, ESEC/FSE 2018. https://dl.acm.org/doi/10.1145/3236024.3275529
8. van Deursen et al. — see [identifying-bad-tests.md](identifying-bad-tests.md) for Sensitive Equality origins (Meszaros, xUnit Test Patterns).
9. Gruber, Lukasczyk, Kroiß, Fraser — *An Empirical Study of Flaky Tests in Python*, ICST 2021. https://arxiv.org/abs/2101.09077
10. Bell, Legunsen, Hilton, Eloussi, Yung, Marinov — *DeFlaker: Automatically Detecting Flaky Tests*, ICSE 2018. http://blog.ieeesoftware.org/2018/04/efficiently-and-automatically-detecting.html
11. Micco — *Flaky Tests at Google and How We Mitigate Them*, Google Testing Blog 2016. https://testing.googleblog.com/2016/05/flaky-tests-at-google-and-how-we.html
12. Meta Engineering — *Probabilistic flakiness: How do you test your tests?*, 2020. https://engineering.fb.com/2020/12/10/developer-tools/probabilistic-flakiness
13. Kowalczyk, Nair, Gao, Duckworth, Memmott, Mantu, Jena, Khan — *Modeling and Ranking Flaky Tests at Apple*, ICSE-SEIP 2020. https://dl.acm.org/doi/10.1145/3377813.3381370
14. Palmer — *Test Flakiness – Methods for identifying and dealing with flaky tests*, Spotify Engineering 2019. https://engineering.atspotify.com/2019/11/18/test-flakiness-methods-for-identifying-and-dealing-with-flaky-tests
15. GitLab Handbook — *Flaky tests*. https://handbook.gitlab.com/handbook/engineering/testing/flaky-tests/
16. Datadog — *Flaky tests: their hidden costs and how to address flaky behavior*. https://www.datadoghq.com/blog/datadog-flaky-tests/
17. Winters, Manshreck, Wright — *Software Engineering at Google*, ch. 14 (Larger Testing). https://abseil.io/resources/swe-book
18. NonDex — *A tool for detecting and debugging wrong assumptions on under-determined Java APIs*. https://github.com/TestingResearchIllinois/NonDex
19. Lam, Muşlu, Sajnani, Thummalapenta — *A Study on the Lifecycle of Flaky Tests*, ICSE 2020. https://www.microsoft.com/en-us/research/publication/a-study-on-the-lifecycle-of-flaky-tests
20. Parry, Kapfhammer, Hilton, McMinn — *A Survey of Flaky Tests*, ACM TOSEM 2021. https://dl.acm.org/doi/fullHtml/10.1145/3476105

## Relevance to the repo

The `test-smells` skill already names Mystery Guest, Resource Optimism and Test Run War — this note adds the prevalence ranking behind them (async wait ≫ order dependency in Java; order dependency ≫ everything in Python) so smell reviews can prioritize. `testing-non-deterministic-output.md` covers retry-until-pass as an anti-pattern; this note strengthens that with the quantitative rerun-validity result (170 reruns for 95% confidence [9]) and the evidence that pass-on-retry can mask real product bugs [1][4][7]. `identifying-bad-tests.md` covers Google/Meta detection; the additions here are Apple's ranking, Spotify's visibility effect, DeFlaker/FlakeFlagger as cheaper detectors, and GitLab's quarantine SLA as the strongest public ownership model. `testing-apis.md` already prescribes condition-polling over sleeps — consistent with the dominant repair in the literature (waitFor fixes fully remove flakiness in 55% of cases vs 0% for sleep tuning [1]). The new unique content is the diagnostic table, the suite playbook ordering (measure → gate new tests → triage → fix → prevent), and the order-dependence toolchain (iDFlakies/NonDex/iFixFlakies).

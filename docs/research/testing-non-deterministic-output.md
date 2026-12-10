# Testing non-deterministic output

Research date: 2026-12-09

When output varies run-to-run, the exact-value assertion (`expect(output).toBe("...")`) becomes either a flake generator or a fiction. The core move, common to every technique below, is shifting the assertion away from exact values onto one of three things: a *property* that all acceptable outputs satisfy, a *distribution* the outputs should follow, or a *judgement* applied to each output. Which shift is correct depends entirely on where the non-determinism comes from — a distinction most advice collapses.

## Know your non-determinism

Four classes, in order of how much control you have over them:

1. **Seeded randomness** — the program uses a pseudo-random number generator (shuffling, sampling, stochastic optimization, game logic). The randomness is fully controllable: fix the seed and behavior is deterministic. The open question is not whether you can control it but whether you *should* (see below).
2. **Environmental non-determinism** — time, concurrency, network ordering, filesystem, hardware. The program is deterministic in principle but its inputs are uncontrolled. This is a *test-infrastructure* problem, not a property of the system: Fowler's essay on non-deterministic tests treats it as the default case and prescribes controlling or isolating the environmental dependency before reaching for any other technique [1].
3. **Genuinely stochastic logic** — simulations, samplers, randomized algorithms where the randomness is the *point*: you cannot freeze it without destroying what you are testing. Assertions must be statistical or property-based by construction.
4. **Probabilistic models (ML/LLM output)** — the output distribution is learned, not designed; there is often no correct answer even in principle (the classical "oracle problem" [2]). Seeding is unavailable or incomplete (vendor models don't expose seeds, and GPU inference is non-deterministic even at fixed seed — this last point is general knowledge, not a sourced claim), so control is impossible and the judgement/statistical techniques dominate.

The technique-fit implication: classes 1–2 reward *control* techniques, classes 3–4 require *tolerance* techniques. Applying control techniques to class 3–4 (freezing the RNG inside a Monte Carlo simulation, exact-matching an LLM answer) tests a fiction.

## Determinism injection

The canonical classical technique: make the non-deterministic deterministic — seed the RNG, freeze the clock, isolate the network — then use ordinary exact assertions. Fowler frames the whole discipline of non-deterministic tests as a lack of control over non-deterministic inputs, and prescribes either controlling the input or isolating the test from it; uncontrolled asynchronous behavior is the most common culprit [1]. Microsoft's unit-testing guidance makes isolation itself a best practice: unit tests should not depend on the network, database, clock, or shared state [3].

Seeding has first-class support in the property-testing world, which is evidence that seeds are a debugging mechanism, not just a hiding mechanism: Hypothesis saves failing examples in a database and replays them on later runs, so tests remain deterministic in what they reproduce [4]; fast-check exposes `seed` and `path` in its run parameters precisely so a failing random run can be replayed exactly [5]. The pattern to copy: run random, but record the seed, and reproduce failures deterministically.

**When it's legitimate vs. testing a fiction.** Legitimate when the frozen input is incidental to the behavior under test (the exact timestamp doesn't matter, only the ordering). A fiction when the frozen input *is* the behavior: seeding the RNG inside a Monte Carlo pricer means you test one arbitrary path through the distribution and learn nothing about the distribution's correctness. Marked as analysis: no primary source states this boundary crisply; it follows from Google's flaky-test guidance, which warns against deleting or defusing flaky tests because they can signal real product bugs [6] — defusing non-determinism can hide the same bugs.

## Property-based and metamorphic testing

**Property-based testing.** Claessen and Hughes's original QuickCheck paper (ICFP 2000) introduced the core move: instead of asserting outputs for chosen inputs, the programmer states properties — universally quantified predicates — and the tool generates random inputs, reporting failures as *minimal* counterexamples via automatic shrinking [7]. The shrink-toward-minimal-counterexample mechanism matters for non-determinism in two ways: it tolerates arbitrary input generation, and the seed-replay features noted above make even the framework's internal randomness controllable. Modern tool docs: fast-check (JS/TS) — properties over generated inputs with integrated shrinking and replay [5]; Hypothesis (Python) — generates examples, simplifies failures, and replays them from its database [4]. For non-deterministic output specifically, the property is asserted over the output rather than the output matched literally: sortedness, invariants, round-trips, bounds — output need never be exact.

**Metamorphic testing.** Chen, Cheung and Yiu's 1998 technical report (republished on arXiv) introduced metamorphic testing for precisely the case where no oracle exists: even when you cannot say what the correct output is, you can say how outputs should *relate* across inputs — e.g. sorting a reversed input should yield the same multiset, or a physical computation should be invariant under coordinate transforms [8]. The follow-up empirical study in IEEE TSE defines the oracle problem directly — an oracle "does not exist, or exists but is too expensive to be used" — and reports that even inexperienced testers can identify effective metamorphic relations cheaply [2]. This is the classical ancestor of LLM-output testing: "output should be monotonic in input" and "answer should not change under paraphrase" are metamorphic relations.

## Statistical assertion

When the output *distribution* is the specification, test the distribution: goodness-of-fit tests against the expected distribution, bounds on mean/variance over many samples, tolerance bands. Ševčíková et al. (ISSTA 2006) formalized this as a statistically grounded framework for testing stochastic systems: run the system many times, apply hypothesis tests to the output sample, and control the error rates explicitly [9]. Arcuri and Briand's ICSE 2011 guide is the reference for doing the statistics correctly: report effect sizes, use appropriate (often non-parametric) tests, adjust for multiple comparisons, and choose sample sizes deliberately because small samples make results unreliable [10].

The cost is baked in: a hypothesis test at significance level α fails a fraction α of the time *when the code is correct*. Ševčíková et al. explicitly trade Type-I/Type-II error rates against number of runs [9]. So statistical assertions reintroduce flakiness by design — the mitigation is choosing sample size and α so the false-failure rate is acceptably low, never retrying silently. Guidance on cost vs. confidence is therefore quantitative in the primary sources: more runs buy confidence linearly in cost, and the tester must pick the point on that curve explicitly [9][10]. Exact acceptable-flake-rate numbers are not tabulated in the primary literature — treat any specific "1% is fine" figure as folklore.

## Testing LLM and model output

Vendor guidance frames the entire discipline around non-determinism: OpenAI's evaluation guide opens with the observation that models sometimes produce different output from the same input, which makes traditional software testing methods insufficient [11]. Anthropic's evals guidance prescribes defining measurable success criteria first, then building automated graders — and notably advises prioritizing volume of auto-graded cases over fewer human-graded ones [12].

### Assertion decomposition

Extract deterministic structure and assert it exactly; reserve judgement for what remains. Anthropic's exact-match guidance: even exact match should be applied *after normalization* (whitespace, case), and is appropriate only for tasks with clear-cut categorical answers [12]. For structured output, validate the schema, not the text: OpenAI's Structured Outputs feature makes the model output conform to a supplied JSON schema [13], and their evals cookbook demonstrates evaluating structured outputs as field-level assertions rather than string comparison [14]. Anthropic's agents-evals write-up recommends matching the grading logic to the output type — code-based graders for anything mechanically checkable, LLM graders only for genuinely subjective criteria [15].

### LLM-as-judge

The reference evidence is Zheng et al., *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena* (NeurIPS 2023): GPT-4-as-judge reaches over 80% agreement with human preferences, comparable to agreement between humans — but the same paper documents the systematic biases: **position bias** (favoring whichever answer is presented first), **verbosity bias** (favoring longer answers), **self-enhancement bias** (models favoring their own outputs), and weaker grading of math and reasoning — with mitigations including position-swapping, few-shot judging, and chain-of-thought grading [16]. Validity conditions worth enforcing in tests: swap positions, strip length signals where possible, don't grade a model with itself unmitigated, and spot-check judge agreement on a human-labeled subset before trusting it in CI. Anthropic's guidance is consistent: use LLM-based grading (e.g. Likert scales) for subjective dimensions such as tone, not for mechanically checkable correctness [12].

### Evals as test harnesses

The evals framework is the LLM-era test suite: datasets of input/expected-output pairs, exact-match or grader pipelines, run as regression suites across prompt or model versions. OpenAI documents evals as structured tests to ensure accuracy and reliability "despite the nondeterministic nature of AI systems" [11]; Anthropic prescribes testing prompts against eval cases iteratively and validating against *held-out* evals before shipping [12]. Embedding similarity is a midpoint between exact match and judgement — comparing output embeddings to a golden answer's embedding — but neither vendor's primary documentation endorses a numeric threshold for it; treat threshold values found in blogs as unvalidated folklore.

### Pass-rate and statistical assertions

For pass/fail outcomes over repeated runs, the primary methodology is pass@k from Chen et al.'s Codex paper: naive pass@k estimation is biased, so they generate n > k samples, apply an unbiased estimator, and evaluate functional correctness by execution rather than surface match [17]. The test-suite analog of "80% of 10 runs must pass" is a binomial hypothesis test — the statistics of Ševčíková et al. and Arcuri & Briand apply unchanged [9][10]. No primary vendor source prescribes specific run counts or thresholds; the honest guidance is the statistical one: pick the pass-rate floor and confidence level, and let the binomial distribution dictate the run count. This is analysis, not a sourced claim.

### Fuzzy golden/snapshot tests

Snapshot testing adapts badly to fuzzy output, and the tooling documentation shows why: Jest requires snapshot files to be committed and reviewed alongside code, and failing snapshots can be rewritten with `--updateSnapshot` — meaning an unexamined update silently re-blesses whatever the system now produces [18]. For non-deterministic output that failure mode is continuous: every run diffs, so updates become habitual and the test stops testing. Playwright takes the stricter line for visual comparison — screenshots must be regenerated per platform and configuration, because rendering differs across environments even when nothing is wrong [19]. The workable adaptation is golden-*invariant* rather than golden-*output*: freeze the properties (schema, key fields, metamorphic relations) and never snapshot raw prose.

## Decision table

| Non-determinism class | Recommended techniques | Anti-patterns |
|---|---|---|
| Seeded randomness | Seed and exact-assert for debugging; property-based tests over many seeds for correctness; record/replay failing seeds [4][5][7] | One fixed seed as the only test — tests one arbitrary path, nothing about the distribution |
| Environmental (time, concurrency, network) | Control or isolate the dependency, then exact assertions (freeze clock, fake timers, hermetic network) [1][3]; metamorphic/order-independence checks for concurrency [8] | `sleep()`-based synchronization; retry-until-pass as a green-making mechanism; quarantining flaky tests without fixing them [1][6] |
| Stochastic logic (simulations, sampling) | Statistical assertions with explicit α and sample size [9][10]; property assertions on distribution invariants (mean, support, conservation laws) [7] | Freezing the RNG and asserting one trajectory; exact-value assertions on sampled output |
| Probabilistic models / LLMs | Assertion decomposition + schema validation [12][13]; exact match after normalization for categorical tasks [12]; LLM-as-judge with bias mitigations [16]; evals harness with golden datasets + held-out sets [11][12]; pass-rate thresholds with binomial statistics [17][9] | Exact-string assertions on free prose; snapshotting raw output and habitually re-blessing [18]; unmitigated self-judging [16]; embedding-similarity thresholds with no validated calibration |

Cross-cutting anti-pattern: **retry-until-pass**. Playwright's retries documentation makes the intent plain — retries exist to *surface* flaky tests: retried passes are tracked as a separate "flaky" outcome category, and `failOnFlakyTests` exists so CI can reject them [20]. A test that passes on retry is a failed test whose report was suppressed.

## Sources

1. Martin Fowler — *Eradicating Non-Determinism in Tests*: https://martinfowler.com/articles/nonDeterminism.html
2. Liu, Kuo, Towey, Chen — *How Effectively Does Metamorphic Testing Alleviate the Oracle Problem?* (IEEE TSE 2014): https://ieeexplore.ieee.org/document/6613484
3. Microsoft — *Unit testing best practices (.NET)*: https://learn.microsoft.com/dotnet/core/testing/unit-testing-best-practices
4. Hypothesis documentation (official): https://hypothesis.readthedocs.io/en/latest/
5. fast-check documentation — properties, shrinking, seed replay: https://fast-check.dev/docs/introduction/getting-started/
6. Google Testing Blog — *Flaky Tests at Google and How We Mitigate Them* (2016): https://testing.googleblog.com/2016/05/flaky-tests-at-google-and-how-we.html
7. Claessen & Hughes — *QuickCheck: A Lightweight Tool for Random Testing of Haskell Programs* (ICFP 2000): https://dl.acm.org/doi/10.1145/351240.351266
8. Chen, Cheung, Yiu — *Metamorphic Testing: A New Approach for Generating Next Test Cases* (HKUST-CS98-01, 1998): https://arxiv.org/abs/2002.12543
9. Ševčíková, Borning, Socha, Blelloch — *Automated testing of stochastic systems: a statistically grounded approach* (ISSTA 2006): https://dl.acm.org/doi/10.1145/1146238.1146263
10. Arcuri & Briand — *A practical guide for using statistical tests to assess randomized algorithms in software engineering* (ICSE 2011): https://dl.acm.org/doi/10.1145/1985793.1985795
11. OpenAI — *Evaluation best practices*: https://developers.openai.com/api/docs/guides/evaluation-best-practices
12. Anthropic — *Define success criteria and build evaluations*: https://platform.claude.com/docs/en/test-and-evaluate/develop-tests
13. OpenAI — *Structured Outputs* guide: https://developers.openai.com/api/docs/guides/structured-outputs
14. OpenAI Cookbook — *Structured Outputs Evaluation*: https://cookbook.openai.com/examples/evaluation/use-cases/structured-outputs-evaluation
15. Anthropic Engineering — *Demystifying evals for AI agents*: https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents
16. Zheng et al. — *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena* (NeurIPS 2023): https://arxiv.org/abs/2306.05685
17. Chen et al. — *Evaluating Large Language Models Trained on Code* (2021): https://arxiv.org/abs/2107.03374
18. Jest — *Snapshot Testing* documentation: https://jestjs.io/docs/snapshot-testing
19. Playwright — *Visual comparisons* documentation: https://playwright.dev/docs/test-snapshots
20. Playwright — *Test retries* documentation: https://playwright.dev/docs/test-retries

## Relevance to the repo

The tdd skill's seam doctrine intersects directly: a seam is also where you decide *what kind* of assertion the output can support. The skill's anti-pattern list gains a natural fourth member — the fragile exact assertion on non-deterministic output, which is Sensitive Equality generalized. The tautological-test discussion in `identifying-bad-tests.md` has a non-determinism twin: the re-blessed snapshot, where the expected value derives from the implementation's own current output rather than an independent truth; Jest's `--updateSnapshot` hazard is the mechanical version of the same smell. The skill's "expected values must come from an independent source of truth" rule extends naturally: when no exact source of truth exists, the replacement is not a weaker truth but a different kind — a property, a distribution, or a documented judgement with known biases. For agents writing tests against LLM features, the practical consequence is that seam choice should prefer structured output (schema-validatable) over free text, and that "the test passes" should never mean "it passed after retries." The flaky-test material in `identifying-bad-tests.md` covers detection; this document supplies the complementary half — what to do instead of deletion or retry.

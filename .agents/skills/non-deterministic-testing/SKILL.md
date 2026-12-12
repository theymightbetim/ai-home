---
name: non-deterministic-testing
description: Test systems whose output varies run-to-run — randomness, time, concurrency, simulations, ML/LLM output. Use when exact assertions flake, when testing LLM or model output, when a test needs retry to pass, or when choosing assertion shapes for probabilistic behavior.
---

# Non-Deterministic Testing

When output varies run-to-run, the exact-value assertion becomes either a flake generator or a fiction. Every working technique shifts the assertion onto one of three things: a **property** all acceptable outputs satisfy, a **distribution** outputs should follow, or a **judgement** applied to each output. Which shift is correct depends entirely on where the non-determinism comes from. Evidence for everything here: `docs/research/testing-non-deterministic-output.md` in this repo.

For how tests are written in the first place use the `tdd` skill; for auditing existing suites use `test-smells`. This skill is the assertion-shape discipline — the red-green loop and everything else in `tdd` still applies unchanged.

## First: classify the non-determinism

Before writing any assertion, name the source:

1. **Seeded randomness** — the program uses a PRNG (shuffling, sampling, game logic). Fully controllable.
2. **Environmental** — time, concurrency, network ordering, filesystem. Deterministic in principle, uncontrolled in practice. This is a test-infrastructure problem, not a property of the system.
3. **Genuinely stochastic logic** — simulations, samplers, randomized algorithms. The randomness is the point; you cannot freeze it without destroying what you're testing.
4. **Probabilistic models** — ML/LLM output. The distribution is learned, not designed; often no correct answer exists even in principle.

Classes 1–2 reward **control** techniques; classes 3–4 require **tolerance** techniques. Applying control to class 3–4 — freezing the RNG inside a Monte Carlo simulation, exact-matching an LLM answer — tests a fiction.

## Control techniques (classes 1–2)

Make the non-deterministic deterministic, then assert exactly:

- **Freeze what is incidental.** Seed the RNG, freeze the clock, isolate the network — then ordinary exact assertions apply. Legitimate when the frozen input is incidental to the behavior (the exact timestamp doesn't matter, only the ordering).
- **Never freeze what you are testing.** If the randomness *is* the behavior, a frozen test covers one arbitrary path and proves nothing. That's a class 3 problem; go to tolerance.
- **Run random, record the seed.** Property-testing tools show the mature pattern: generate random inputs, and when one fails, record/replay that exact seed. Randomness explores; seeds reproduce. A fixed seed as the *only* test is the same fiction as freezing.

## Tolerance techniques (classes 3–4)

- **Property-based testing.** State properties — universally quantified predicates — and let the tool generate inputs (QuickCheck lineage; fast-check for JS/TS, Hypothesis for Python). Assert the invariant, never the instance.
- **Metamorphic testing.** When no oracle exists, test how outputs *relate* across inputs: monotonicity, invariance under transforms, conservation. Sorting a reversed input yields the same multiset regardless of sort order implementation.
- **Statistical assertion.** When the distribution is the specification, test the distribution: bounds on mean/variance, goodness-of-fit, explicit tolerance bands. Budget the false-failure rate: a statistical test at significance α fails α of the time *when the code is correct*. Pick sample size and α deliberately — never compensate with silent retries.
- **Pass-rate assertion.** The LLM-suite version: "at least X of N runs must pass" is a binomial hypothesis test. Pick the pass-rate floor and the confidence you need, and let the binomial distribution dictate N — don't pick N by what feels affordable.

## Testing LLM and model output

Layered, cheapest first:

1. **Decompose before you judge.** Extract deterministic structure and assert it exactly: validate JSON against the schema (use structured-output features so conformance is guaranteed), assert key fields, presence, format, length. Reserve judgement for what decomposition can't reach. Normalize before exact-matching — whitespace and case are not semantics.
2. **Code graders for anything mechanically checkable.** Match the grader to the output type; LLM grading is only for genuinely subjective criteria.
3. **LLM-as-judge for the subjective remainder.** Validity conditions, all evidence-backed: swap answer positions (position bias), strip length signals where possible (verbosity bias), never grade a model with itself unmitigated (self-enhancement bias), and spot-check judge agreement against human labels before trusting it at scale.
4. **Evals as the regression harness.** Golden datasets of input/expectation pairs run across prompt and model versions, with a held-out set validated before shipping. This is the LLM-era test suite, not an optional extra.
5. **Golden invariants, not golden output.** Snapshot the properties (schema, key fields, frozen invariants), never the raw prose. Embedding similarity is a midpoint but no vendor endorses any threshold — treat blog numbers as unvalidated folklore.

## Red flags

Stop and reshape the assertion when you see:

- An exact-string assertion on non-deterministic output — Sensitive Equality generalized, and the fourth member of `tdd`'s anti-pattern family.
- **Retry-until-pass used as a green-making mechanism.** Retries exist to *surface* flaky tests as a distinct outcome; a test that passes on retry is a failed test whose report was suppressed. And the retry proves almost nothing statistically: ~170 passing reruns are needed for 95% confidence a test is non-flaky — the 5–100 reruns used in practice are nowhere close. Configure CI to fail on flaky outcomes, then fix or delete the flake.
- **Habitual snapshot re-blessing.** An unexamined `--updateSnapshot` silently re-blesses whatever the system now produces — the tautological test's non-deterministic twin: the expected value derives from the implementation's own current output.
- `sleep()`-based synchronization — an environmental-control failure, and one with a measured repair record: adjusting sleep durations fixes the flakiness 0% of the time, where condition polling succeeds most of the time. Control the dependency, or poll a condition against a generous timeout; never wait and hope.
- One fixed seed as the only test of randomized behavior.
- Quarantining flaky tests without fixing them — the suite rots while looking green.

## The seam is the decision point


`tdd`'s seam doctrine gains a dimension here: a seam is also where you decide *what kind of assertion the output can support*. At a deterministic seam, exact values. At a stochastic seam, properties or distributions. At a model seam, decomposition plus judgement. Choose the assertion shape when you choose the seam, not after the first flake.

---

Written for this repo from primary-source research; see `docs/research/testing-non-deterministic-output.md` and `docs/research/reducing-test-flakiness.md` for citations.

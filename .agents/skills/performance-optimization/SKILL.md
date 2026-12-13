---
name: performance-optimization
description: Measures, fixes, and verifies performance across frontend, backend, queries, and databases with a measure-fix-remeasure loop and strict keep/revert rule. Use when performance requirements exist, a regression is suspected, Core Web Vitals or load times need improvement, N+1 queries appear, or profiling reveals a bottleneck. Not for optimizing without evidence of a problem.
---

# Performance Optimization

Measure before optimizing; optimize only what measurements prove matters.

## The Optimization Workflow

```
1. MEASURE  → Establish baseline with real data
2. IDENTIFY → Find the actual bottleneck (not assumed)
3. FIX      → Address the specific bottleneck
4. VERIFY   → Measure again; keep or revert
5. GUARD    → Add monitoring or tests to prevent regression
```

### Step 1: Measure

Use both synthetic measurement (Lighthouse, DevTools Performance trace: reproducible, good for isolating issues and CI) and RUM (`web-vitals`, CrUX: required to show real users improved). On the backend, use APM, query logging with timings, or request traces. Fix the measurement command and budget (wall-clock, sample count, request count) now; Step 4 reuses it.

Not sure where to start? Open [references/where-to-measure.md](references/where-to-measure.md) for the symptom-to-measurement tree. Open [references/shared/performance-checklist.md](references/shared/performance-checklist.md) for measurement commands, Core Web Vitals thresholds, TTFB diagnosis, and full frontend/backend checklists.

### Step 2: Identify the Bottleneck

Name the one bottleneck the measurement points at. The symptom-to-cause tables are in [references/where-to-measure.md](references/where-to-measure.md#symptom-to-likely-cause).

### Step 3: Fix the Bottleneck

Fix the one thing Step 2 identified, nothing else. Open the matching worked fix in [references/optimization-patterns.md](references/optimization-patterns.md) when you reach that code:

**Backend**

- [N+1 queries](references/optimization-patterns.md#n1-queries-backend): fetch the relation in the same query, not per row.
- [Unbounded data fetching](references/optimization-patterns.md#unbounded-data-fetching): every list endpoint paginates with a limit and a stable order.
- [Queries that ignore their index](references/optimization-patterns.md#queries-that-ignore-their-index): read `EXPLAIN ANALYZE` before and after; index the query's shape, and justify the write cost.
- [Connection pool exhaustion](references/optimization-patterns.md#connection-pool-exhaustion): one pool per process with `instances × max` under the DB ceiling; proxy for serverless, never just raise `max`.
- [Missing caching](references/optimization-patterns.md#missing-caching-backend): cache only expensive, read-mostly data; key on every input (tenant, viewer, locale); one invalidation strategy with a stated staleness window; guard hot keys against stampede.

**Frontend**

- [Missing image optimization](references/optimization-patterns.md#missing-image-optimization-frontend): dimensions on every image, prioritized LCP image, modern formats, lazy below the fold.
- [Unnecessary re-renders](references/optimization-patterns.md#unnecessary-re-renders-react): hoist constants; memoize only what the profile shows is expensive.
- [Large bundle size](references/optimization-patterns.md#large-bundle-size): route-level code splitting and lazy-loading heavy features; profile before changing import styles.

### Step 4: Verify (Keep or Revert)

A fix is a hypothesis until re-measured.

- **Re-measure the way you measured the baseline:** same command, same conditions, same budget. A cold-cache baseline against a warm-cache result measures the cache, not the change.
- **Change one thing at a time.** Three optimizations landed together produce one unattributable number; if they must ship together, measure each in isolation first.
- **Beat the noise, not just the mean.** Take at least three runs of each side and run:

  ```bash
  scripts/compare-runs --baseline 240,245,238 --candidate 92,95,90 --lower-is-better --threshold 5
  ```

  It prints n, mean, median, stdev, delta %, whether the delta clears run-to-run noise (Welch's t at 95% *and* non-overlapping run ranges), and a KEEP/REVERT verdict. `--help` documents the rule.

Then decide, strictly:

| Result vs. baseline | Action |
|---|---|
| Past the threshold, tests green | **Keep.** Commit with the before/after numbers in the message. |
| Within noise (no measurable change) | **Revert.** |
| Worse | **Revert.** |
| Improved, but a test went red | **Revert.** A regression wearing a win's clothing. |

**"Neutral" is a revert, not a keep.** The change is already written, so throwing it away feels wasteful, and the codebase accretes complexity that never bought anything. Code you keep, you maintain forever.

**Correctness gates the metric.** An "optimization" that wins by dropping needed work (skipping a validation, caching something that must be fresh, removing a load-bearing `await`) or by changing, skipping, or deleting a test is a regression.

#### Log every attempt, including the reverted ones

Reverted work leaves no trace in git history, so the same dead idea gets tried again next quarter. Keep a short ledger:

| Idea | Baseline → Result | Verdict | Why |
|---|---|---|---|
| Memoize the row component | INP 240ms → 235ms | reverted | Inside noise (±15ms). Rows weren't the bottleneck. |
| Virtualize the list | INP 240ms → 90ms | kept | Long tasks gone from the trace. |
| Preconnect to the API origin | LCP 2.8s → 2.8s | reverted | Already same-origin. |

A section in the PR description or a `PERF.md` in the repo both work. Read it before proposing an experiment.

### Step 5: Guard Against Regression

Guard the metric the user feels — the same LCP, INP, p95 latency, or other metric that justified the fix. For user-facing surfaces use both:

- **Synthetic CI gate:** a performance budget that compares a median or trend, so normal variance doesn't make it flaky. Budgets and CI commands: [performance-checklist.md#performance-budgets](references/shared/performance-checklist.md#performance-budgets).
- **Field monitoring:** alert on meaningful p75 movement in RUM; use attributed `web-vitals` data to locate the cause, and treat CrUX's rolling window as confirmation rather than an alert.

When either guard fires, return to Step 1 with a fresh baseline.

## Verification

After any performance-related change:

- [ ] The specific bottleneck was identified from profiling data before optimizing
- [ ] Before and after numbers exist, measured the same way, and `scripts/compare-runs` shows the delta beyond noise
- [ ] Changes that didn't beat the baseline were reverted; only one change is attributed per measurement
- [ ] Every attempt, kept or reverted, is in the ledger
- [ ] Core Web Vitals are within "Good" thresholds and bundle size hasn't grown without review
- [ ] No N+1 queries or unpaginated list endpoints in new data-fetching code
- [ ] Any new index is justified by a query plan before and after, and its write cost was considered
- [ ] Any new cache states what it keys on and how it goes stale; pool size wasn't raised without finding what holds connections
- [ ] The measured user-facing metric has a synthetic budget or field monitor
- [ ] Existing tests still pass, unchanged

---
Adapted from `performance-optimization` in [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) (MIT).

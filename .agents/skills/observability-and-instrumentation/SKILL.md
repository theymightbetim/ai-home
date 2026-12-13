---
name: observability-and-instrumentation
description: Instruments code so production behavior is visible and diagnosable. Use when adding logging, metrics, tracing, or alerting; when a change adds I/O, retries, queues, or cross-service calls; or when a production issue can't be explained from the available telemetry. Not for profiling measured slowness (use performance-optimization).
---

# Observability and Instrumentation

Instrumentation is written alongside the feature, the same way tests are. A feature that ships without telemetry turns its first bug report into archaeology instead of a query.

## Process

### 1. Define "working" before instrumenting

Telemetry without a question is noise. Before adding any, write down 2–4 questions an on-call engineer will ask about this feature:

```
FEATURE: checkout payment retry
QUESTIONS ON-CALL WILL ASK:
1. What fraction of payments succeed on first attempt vs after retry?
2. When a payment fails permanently, why? (provider error? timeout? validation?)
3. Is the payment provider slower than usual?
→ Every signal below must help answer one of these.
```

If you can't name the questions, you're not ready to instrument — you'll log everything and learn nothing.

### 2. Pick the right signal for each question

| Signal | Answers | Cost profile | Example |
|---|---|---|---|
| **Structured log** | "What happened in this specific case?" | Per-event; grows with traffic | `payment_failed` with provider error code |
| **Metric** | "How often / how fast, in aggregate?" | Fixed per series; cheap to query | p99 latency of provider calls |
| **Trace** | "Where did time go across services?" | Per-request; usually sampled | One slow checkout, broken down by hop |

Metrics tell you **that** something is wrong, traces tell you **where**, logs tell you **why**.

### 3. Logs

- **Log events, not prose.** One JSON object per event, with a stable `event` name and machine-readable fields; never string interpolation. Use levels consistently: `error` invariant broken, `warn` degraded but handled, `info` business event, `debug` off in production.
- **Correlation IDs are mandatory.** Generate (or accept) a request ID at the system boundary and attach it to every log line, span and outbound call.
- **Several entry points writing one log → name the entry point.** Stamp an `entryPoint` field where the run starts and propagate it with the correlation ID; open `references/entry-points.md` when a scheduler, endpoint, webhook or CLI share a job or log sink.
- **Never log secrets, tokens, passwords or full PII** (a hard rule from the security-and-hardening skill). Allowlist fields; don't log whole request bodies.

### 4. Metrics

- Instrument **RED** (Rate, Errors, Duration) on every endpoint and external dependency; **USE** (Utilization, Saturation, Errors) on resources such as queues, pools and hosts. Prefer the OpenTelemetry metrics API as the vendor-neutral path.
- **Cardinality is the failure mode.** Every label combination is a time series. Labels come from small fixed sets (route template, status class, provider); user IDs, raw URLs, request IDs and error text belong in logs and traces.
- **Percentiles, never averages.** Latency is a histogram; read p50/p95/p99.

### 5. Tracing

Use OpenTelemetry with auto-instrumentation, initialised before any other import. Add manual spans only around meaningful units of work (e.g. `chargeProvider`) with the attributes on-call will filter by. Propagate context across every async boundary — HTTP headers, queue metadata — or the trace dies at the gap. Sample head-based at a low rate; keep 100% of errors if tail sampling is available.

Open `references/examples.md` for logger, correlation-middleware, `prom-client` histogram and OpenTelemetry bootstrap snippets.

### 6. Alerting

Alert on **symptoms users feel**, not causes:

```
SYMPTOM (page-worthy):           CAUSE (dashboard, not a page):
error rate > 1% for 5 min        CPU at 85%
p99 latency > 2s                 one pod restarted
queue age > 10 min               disk at 70%
```

Every alert you create:

1. **Is actionable.** If the response is "ignore it, it self-heals", delete the alert.
2. **Links to a runbook** — open `references/runbooks.md` for the minimum template and upkeep rules.
3. **Has a threshold and duration** justified by the SLO or historical data, not a guess.
4. **Uses one of two severities:** **page** (user-facing, act now) or **ticket** (degradation, act this week). A third tier trains people to ignore everything.

### 7. Verify the telemetry itself

Instrumentation is code; it can be wrong. Trigger the paths and look at real output: force an error in staging and find it by `requestId`, send test traffic and check the metric series, follow one request across services, and test-fire each new alert by lowering its threshold.

## Verification

Work through `references/shared/observability-checklist.md` — the single checklist for this skill, including the pre-launch gate. Reviewers of other skills read it at that path.

---
Adapted from `observability-and-instrumentation` in [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) (MIT).

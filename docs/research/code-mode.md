# Code Mode: agents that write code against tools

Research date: 2026-12-16

"Code Mode" is Cloudflare's name for a tool-use pattern in which the model is not shown each tool as a separate tool. It gets one tool that runs code, and the other tools appear inside a sandbox as a typed API. The model writes a short program that calls them, loops, filters and prints only what it needs [1][4]. Finding: Cloudflare and Anthropic arrived at the pattern independently and describe the same two costs it removes. First, every tool definition loaded into context up front. Second, every intermediate result passed back through the model just to be copied into the next call [1][2][9]. The published savings are large when a task chains calls, fans out, or sits on a big API. Examples: 99.9% fewer input tokens for the whole Cloudflare API [2], 94% for a 52-tool portal [3] and 98.7% for Anthropic's worked example [9]. The savings vanish, and cost can rise slightly, when calls are strictly sequential and each one needs the model to reason over the last result [11]. The price is a real sandbox, plus new questions about secrets, approvals and auditability [5][9]. Claims not traceable to a primary source are marked **[synthesis]**.

## What Code Mode is

Cloudflare's launch post (September 2025) states the thesis directly: "LLMs are better at writing code to call MCP, than at calling MCP directly" [1]. Model Context Protocol (MCP) servers keep the parts that matter: a uniform way to connect, documentation delivered in the protocol, and authorization handled out of band. The agent consumes them through code rather than through tool-call tokens [1].

Cloudflare's current docs define it as a pattern where "the model receives one code-execution tool. Its code becomes a compact plan that calls tools, processes results, and returns the information needed for a response" [4]. In one execution, a plan can compose dependent calls, loop over collections, filter and transform data, branch on earlier results and shape the final value [4].

## How it works

**1. MCP schema becomes a TypeScript API.** When the Agents SDK connects to an MCP server in code mode, it fetches the server's schema and generates TypeScript declarations, with doc comments taken from the tool descriptions. Each tool becomes a method on a `codemode` object [1]. In the launch version, the whole generated API was loaded into context. The post named search-and-browse as future work [1].

**2. One tool: execute this code.** The agent no longer sees every tool of every connected server. It sees a single tool that executes TypeScript [1]. In the current SDK, that tool is named `codemode`, takes one `code` field (a JavaScript async arrow function), and returns `completed`, `paused` (waiting on approval) or `error`, with captured logs [5].

**3. An isolate sandbox, loaded on demand.** The code runs in a V8 isolate created through the Worker Loader API, now documented as Dynamic Workers; the old Worker Loader URL redirects there [1][7]. Cloudflare's argument is cost: an isolate "can start in a handful of milliseconds using only a few megabytes of memory". That makes it cheap enough to create one per snippet and throw it away, with no pooling or prewarming [1]. In the SDK, `DynamicWorkerExecutor` creates a fresh isolated Worker for each execution pass and keeps no state between passes [5].

**4. Bindings are the only way out.** Inside the sandbox, `fetch()` and `connect()` throw [1]. `DynamicWorkerExecutor` sets `globalOutbound: null` unless configured otherwise [5]. The sandbox reaches the outside world only through *bindings*: live objects in its environment that represent the connected MCP servers. Calls on them go over RPC back to the agent loop, which dispatches them to the right server [1]. Cloudflare's case for bindings over network filtering is that the boundary is well defined. The binding exposes an interface, and that interface is what's allowed. With proxy filtering, neither the supervisor nor the model can easily tell which traffic will pass [1]. Where outbound HTTP is unavoidable, a gateway entrypoint can intercept, allowlist, log or add credentials to every request [8].

**5. No keys in the sandbox.** The binding is an already-authorized client. The supervisor holds the tokens and adds them to requests on the way to the MCP server, so "the AI cannot possibly write code that leaks any keys" [1]. The current docs restate this: generated code never receives connector credentials or client objects, and the sandbox has no `process`, `require`, Node.js APIs or host credentials [5].

**6. Results come back through `console.log`.** When the script finishes, its log output goes back to the agent [1]. Intermediate data stays in the sandbox unless the code prints or returns it [9].

## Why it works

**The training-data argument.** Cloudflare's explanation is that models have seen a great deal of real-world code but only "a small set of contrived examples of tool calls", built as synthetic fine-tuning data. Presented as an API, more tools and more complex tools become usable [1]. The post hedges ("Perhaps this is because…") and gives no benchmark for it [1]. Anthropic's programmatic tool calling docs give the same reason: Claude "is trained on large amounts of code", so tools work better as functions [11]. **[synthesis]** Treat this as a plausible mechanism, not a measured one. The accuracy gains that Anthropic does publish are modest (below).

**The round-trip argument.** This one is measured, and it is the stronger case. With direct tool calls, each result "must feed into the LLM's neural network, just to be copied over to the inputs of the next call" [1]. Anthropic names the two costs separately [9]:

1. **Tool definitions fill the context.** An agent connected to thousands of tools "need[s] to process hundreds of thousands of tokens before reading a request" [9].
2. **Intermediate results pass through the model, sometimes twice.** In Anthropic's example, a meeting transcript is read and then written into a CRM record. The transcript passes through context twice, which for a two-hour meeting could mean about 50,000 extra tokens. Copying large data between calls also invites copy mistakes [9].

Code removes both: definitions load on demand, and data moves from one call to the next inside the sandbox. Control flow also moves into code. A polling loop or an if-tree runs without waiting for model inference between steps, which saves time-to-first-token latency [9]. Anthropic's advanced-tool-use post puts it as: orchestrating 20+ tool calls in one code block removes 19+ inference passes [10].

## How it evolved: search + execute

The launch post's open item, loading the whole API into context, became the main line of later work.

**Server-side Code Mode for the whole Cloudflare API (February 2026).** The Cloudflare API has over 2,500 endpoints. Cloudflare says exposing each as an MCP tool would take about 1.17 million tokens, "more than the entire context window of the most advanced foundation models". Its MCP server instead exposes two tools, `search()` and `execute()`, in about 1,000 tokens, a 99.9% cut, and the footprint stays fixed as endpoints are added [2]. `search` runs model-written JavaScript against a `spec` object, the full OpenAPI spec with `$ref`s resolved, so the agent can filter endpoints and drill into a schema without the spec entering context. `execute` runs code with an authenticated `cloudflare.request()` client that can paginate, check responses and chain calls [2]. In the worked example (protecting an origin from DDoS attacks), the agent goes from searching the spec to reading the live DDoS and WAF configuration in four tool calls [2]. The server is OAuth 2.1 compliant and narrows the token to the permissions the user approved [2]. The isolate has "no file system, no environment variables to leak through prompt injection and external fetches disabled by default" [2].

**Code Mode in MCP server portals (April 2026).** A portal combines several upstream MCP servers into two tools, `portal_codemode_search` and `portal_codemode_execute`. It is enabled with `?codemode=search_and_execute` on the portal URL [3]. Cloudflare's internal portal connected to four MCP servers exposes 52 tools costing about 9,400 tokens of definitions. With Code Mode they shrink to two tools at about 600 tokens, a 94% cut that stays fixed as servers are added [3]. Cloudflare's example (find a ticket in one system, update it from a document in another) takes two tool calls. Without Code Mode, it takes three tool invocations plus every schema loaded up front [3].

**The SDK today.** The `@cloudflare/codemode` package (marked experimental, "may introduce breaking changes") splits the pattern into an executor, connectors and a durable runtime [4][5]:

- **Discovery inside the sandbox.** `codemode.search()` returns ranked paths, not schemas. `codemode.describe()` returns focused TypeScript for one target [5]. The tool description lists only connector namespace names, so the catalog stays out of the first prompt [5].
- **Connectors.** A connector wraps an MCP server, an OpenAPI document, an AI SDK toolset or custom code, and becomes a sandbox global such as `github.list_pull_requests()` [5].
- **Approvals through abort and replay.** A connector method can require approval. When code reaches that method, the runtime records the call as pending and aborts the pass. After approval, it reruns the same code. Calls already applied return their recorded results instead of running again [5]. Replay requires calls to happen in the same order, so the docs warn against `Promise.all()` around calls that might pause. Nondeterministic values such as `Date.now()` must be wrapped in `codemode.step()` [5].
- **Rollback.** Rollback runs connector-defined `revert` functions in reverse order. The docs say plainly that it is "compensation, not database transaction isolation" [5].
- **Snippets.** Saved source from a completed execution can be found with `search`, inspected with `describe` and run with `codemode.run()`. "The model does not promote its own code": the application reviews an execution and saves it [5][6].

## The same idea elsewhere

| Approach | Who | What the model sees | Published numbers |
|---|---|---|---|
| Client-side Code Mode | Cloudflare Agents SDK [1][4] | One execute tool; typed API in the sandbox | Dynamic Workers docs: "up to 80%" fewer inference tokens [7] |
| Server-side search + execute | Cloudflare API MCP server [2]; MCP portals [3] | Two tools; spec or tool list queried by code | 1.17M → ~1,000 tokens (99.9%) [2]; 9,400 → 600 (94%) [3] |
| Tools as files on disk | Anthropic, "Code execution with MCP" [9] | A `servers/<server>/<tool>.ts` tree the agent lists and reads on demand | 150,000 → 2,000 tokens (98.7%) in their example [9] |
| Programmatic tool calling | Claude API [10][11] | Code execution tool; tools opted in with `allowed_callers` callable from code | See below |
| Tool search | Claude API [10] | A search tool that loads 3–5 relevant definitions | ~85% fewer tokens; MCP eval accuracy 49% → 74% (Opus 4) and 79.5% → 88.1% (Opus 4.5) [10] |
| MCP servers as CLIs | MCPorter, per Cloudflare's comparison [2] | A shell; self-documenting commands | None published; Cloudflare notes it needs a shell and widens the attack surface [2] |

**Anthropic's "Code execution with MCP" (November 2025)** cites Cloudflare and describes the same core idea [9]. Its version generates a file tree with one TypeScript file per tool. The agent finds servers by listing `./servers/` and reads only the tool files it needs, which is progressive disclosure through the filesystem [9]. It also suggests a `search_tools` tool with a detail-level parameter (name only, name and description, or full schema) [9]. Three benefits are not in Cloudflare's post:

- **Privacy.** The harness can tokenize personal data, so real values flow between tools without entering the model's context [9].
- **State.** Intermediate results can be written to files so work can resume [9].
- **Skills.** Working code saved as a reusable function, with a `SKILL.md` added, becomes a skill [9].

**Programmatic tool calling** is Anthropic's API feature for the same pattern [11]. Its docs publish the most careful numbers, including the negative ones:

- A 75-tool project-management benchmark: about 38% fewer billed input tokens, with no change in accuracy [11].
- τ²-bench, where each turn makes one or two sequential calls: scores unchanged, cost about 8% *higher*. "Sequential single-call workflows do not benefit" [11].
- Production traffic with 10–49 tool definitions: typically 20–40% token savings [11].
- Agentic search benchmarks (BrowseComp, DeepSearchQA): on average 11% better performance with 24% fewer input tokens [11].
- Complex research tasks: average usage fell from 43,588 to 27,297 tokens (37%). Internal knowledge retrieval improved from 25.6% to 28.5%, and GIA from 46.5% to 51.2% [10].

Cloudflare's February post names programmatic tool calling and the Goose agent as other implementations of Code Mode [2].

## Trade-offs and risks

**A sandbox is a hard requirement.** Anthropic: running agent-generated code "requires a secure execution environment with appropriate sandboxing, resource limits, and monitoring", which is operational overhead that direct tool calls avoid [9]. Cloudflare's comparison of approaches says the same of client-side Code Mode: the agent must "ship with secure sandbox access" [2]. Cloudflare's answer is isolates with no network and capability-only bindings [1][8]. **[synthesis]** A local harness that runs model code in a plain Python or JavaScript process has none of those properties. That code runs with the user's own shell, files and credentials.

**Secrets.** The bindings design keeps keys out of the sandbox entirely [1][5]. The egress gateway can add credentials to outbound requests without exposing them to the code [8]. **[synthesis]** Once code can read environment variables or call an authenticated CLI, the "cannot possibly leak keys" guarantee [1] no longer holds. It depends on the sandbox, not on the pattern.

**Prompt injection still applies.** Tool results return as strings that "can contain any content, including code snippets or executable commands". Anthropic advises validating external results before code acts on them [11]. Cloudflare's server-side design removes environment variables partly so that injected instructions have nothing to steal [2].

**Observability moves.** The model sees only what the code prints [9], and so does a human reading the transcript. **[synthesis]** A script can swallow a failed call and print a clean summary, and nothing in the context would show it. Cloudflare answers with infrastructure: the durable runtime logs every connector call with its arguments, state and result as an audit trail [5], and Dynamic Workers support Tail Workers and per-run log capture [7]. The runtime also returns sandbox errors to the agent loop as data, not as uncaught exceptions [5].

**Side effects need approval and replay.** Cloudflare's runtime gates writes per method and replays deterministically [5]. **[synthesis]** Without that machinery, a script that writes in a loop will run every write it reaches before the user sees anything. The approval step has to happen before the code runs, for example by reviewing a dry run.

**Output types are often weak.** The launch post's generated declarations type every output as `{ [key: string]: any }` [1], because MCP's `outputSchema` is optional [14]. Anthropic's guidance for programmatic calling is to document the output format and return structured data, because the model deserializes results in code [11]. **[synthesis]** When the shape is unknown, the first execution tends to be spent printing a sample, which costs one round trip.

**When direct tool calls are still better.** Cloudflare's docs: use direct calls "for simple tasks with a small, known tool set" [4]. Anthropic lists weak fits: strictly sequential workflows where each step needs the model to reason over the last result, a few calls with small responses (where container and script overhead can exceed the savings), tools that need immediate user feedback between calls [11], and tasks where the model "should see and reason about all intermediate results" [10]. The τ²-bench result shows this concretely [11].

**Limits and maturity.** Each durable replay value is capped at 1,000,000 serialized characters. Oversized results fail the execution rather than being truncated, and the docs recommend passing a reference such as a file path instead [5]. The Code Mode SDK is marked experimental throughout [4][5][6].

## Applying it to agent skills

Agent Skills already follow the same economics. Anthropic describes three loading levels [12]:

| Level | When it loads | Cost |
|---|---|---|
| Metadata (name and description) | Always | About 100 tokens per skill |
| `SKILL.md` body | When the skill is triggered | Under 5k tokens |
| Bundled files and scripts | On demand | Reference files load when read; scripts run through bash, and only their output enters context |

The authoring guide adds that pre-made scripts "are more reliable than generated code", save tokens and time, and keep uses consistent. It recommends plan, validate, execute for batch or destructive operations, and scripts that handle their own errors instead of leaving them to the model [13]. **[synthesis]** A skill's metadata, body and bundled files play the role of Code Mode's `search`, `describe` and `execute`. A bundled script is a reviewed snippet in Cloudflare's sense [6]: code someone checked once and the model then reuses. Principles that follow, with examples from this repo:

- **Turn a repeated multi-call recipe into a script that prints a compressed result.** [`post-review`](../../.agents/skills/interactive-review/scripts/post-review) already has this shape. It validates the review JSON, refuses to post if the MR head moved, posts every comment through the forge API, and prints `ok` or `FAIL` per item. A skill step that runs one CLI call per item is a candidate for the same treatment. An example is [setup-home-repo](../../.agents/skills/setup-home-repo/SKILL.md)'s Step 1, which looks up each remote's visibility with `gh repo view` or `glab repo view`.
- **Report failures loudly.** Print per-item status, exit non-zero, and hand back what could not be done, as `post-review` does with the exact text to paste by hand. A summary that hides a failed call is the main risk of moving work out of the model's view.
- **Make the approval step a dry run, not a promise.** `post-review --dry-run` prints every request before anything is sent. That is the local equivalent of Cloudflare's per-method approval [5].
- **Keep judgement with the model and the user.** Code Mode removes the round trips that only copy data. It does not replace the ones where the model reasons. [interactive-review](../../.agents/skills/interactive-review/SKILL.md)'s rule "never post anything unasked" and its verdict step, and [agentic-review](../../.agents/skills/agentic-review/SKILL.md)'s six separate review axes, are reasoning steps. Only their fetch and post ends belong in scripts.
- **Search before you read large references.** The repo's `scripts/lint-skills` requires a `## Contents` section in any reference over 100 lines, a cheap version of search then describe. Very large API references should get a query script rather than a longer file. **[synthesis]**
- **Stay portable.** Some harnesses expose a persistent code kernel in which code can call session and MCP tools as functions. That is client-side Code Mode without an isolate. **[synthesis]** A skill meant to work across harnesses should ship plain scripts over CLIs, which run anywhere with a shell. In a public repo, those scripts should take hosts and projects as arguments, as `post-review`'s `hostname` field does, never hard-code them.

## References

1. Varda & Pai, "Code Mode: the better way to use MCP", Cloudflare blog (2025-09-26) — https://blog.cloudflare.com/code-mode/
2. Carey, "Code Mode: give agents an entire API in 1,000 tokens", Cloudflare blog (2026-02-20) — https://blog.cloudflare.com/code-mode-mcp/
3. "Scaling MCP adoption: Our reference architecture for simpler, safer and cheaper enterprise deployments of MCP", Cloudflare blog (2026-04-14), section "Code Mode with MCP server portals reduces costs" — https://blog.cloudflare.com/enterprise-mcp/
4. Cloudflare docs, "Code Mode" — https://developers.cloudflare.com/agents/tools/codemode/
5. Cloudflare docs, "How Code Mode works" — https://developers.cloudflare.com/agents/tools/codemode/how-it-works/
6. Cloudflare docs, "Create a durable Code Mode runtime" — https://developers.cloudflare.com/agents/tools/codemode/durable-runtime/
7. Cloudflare docs, "Dynamic Workers" (the Worker Loader API page https://developers.cloudflare.com/workers/runtime-apis/bindings/worker-loader/ now redirects here) — https://developers.cloudflare.com/dynamic-workers/
8. Cloudflare docs, "Dynamic Workers: egress control" — https://developers.cloudflare.com/dynamic-workers/usage/egress-control/
9. Jones & Kelly, "Code execution with MCP: Building more efficient agents", Anthropic Engineering (2025-11-04) — https://www.anthropic.com/engineering/code-execution-with-mcp
10. "Introducing advanced tool use on the Claude Developer Platform", Anthropic Engineering (2025-11-24) — https://www.anthropic.com/engineering/advanced-tool-use
11. Claude docs, "Programmatic tool calling" — https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling
12. Claude docs, "Agent Skills" overview — https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview
13. Claude docs, "Skill authoring best practices" — https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices
14. Model Context Protocol specification (2025-11-25), "Tools" — https://modelcontextprotocol.io/specification/2025-11-25/server/tools

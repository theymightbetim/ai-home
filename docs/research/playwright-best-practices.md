# Playwright Best Practices

Research date: 2026-12-01

Best practices for end-to-end tests written with `@playwright/test`. Almost everything here comes from playwright.dev and the microsoft/playwright GitHub releases. No blogs were needed, so there are no secondary sources. Points from general knowledge are kept in their own section.

**Version cited:** Playwright **1.65.1** (released 2026-11-13; 1.65.0 on 2026-11-05) [24][31]. The docs pages were read on the research date and reflect 1.65, except the Docker page, whose image tags still showed `v1.64.1` [20].

Playwright docs pages were read through a fetch tool that returns a model-written summary, not the raw page. Version-specific claims were checked against the GitHub release notes, which were read in full [24]–[27].

For where e2e tests sit relative to unit and integration tests, and for flakiness in general, see [Integration Test Best Practices](./integration-test-best-practices.md) (§2 on balance with e2e, §5 on test data, §7 on flakiness). For spotting bad tests, see [Identifying bad tests](./identifying-bad-tests.md).

## Recent changes that affect the advice

These are the 2025–2026 features that change older guidance. Each is from the release notes.

| Version | Change | Why it matters |
|---|---|---|
| 1.49 / 1.60 | `toMatchAriaSnapshot()` on locators, then on pages [23] | Lets you assert the accessibility tree instead of pixels or many separate text checks |
| 1.50 | `test.step` `timeout` option and `test.step.skip()` [23][28] | Steps can have their own time limits |
| 1.50 / 1.64 | `updateSnapshots` modes `changed` and `missing`; `missing` now passes, and the old behavior is called `default` [25][29] | CI can create new baselines and check existing ones in one run |
| 1.51 | `filter({ visible: true })`; `indexedDB` in storage state [23] | Visibility filtering; auth reuse for apps such as Firebase |
| 1.52 | `toContainClass()`; `failOnFlakyTests` config [23][29] | CI can fail the run when a test only passed on retry |
| 1.53 | `locator.describe()` [23] | Gives locators readable names in traces and reports |
| 1.56 | Test Agents (planner, generator, healer) [23] | AI-generated tests. Not evaluated here |
| 1.62 | `retryStrategy: 'isolated'` [27] | Runs retries at the end, one at a time, away from the rest of the suite |
| 1.63 | Test locks; `locator.visible()` replaces the `:visible` pseudo-class; `test.step` `subtitle`/`params`; aria and screen snapshots in traces [26] | Locks give targeted serialization instead of serial mode |
| 1.64 | `locator.within()`; `--shuffle`; `testProject.default` [25] | Shuffle exposes tests that depend on run order |
| 1.65 | `-exclusive-` lock; `failures` reporter and `onlyFailures`; actions wait for elements to be not inert; TS class fields follow `useDefineForClassFields` [24] | The class-field change can break page objects (see §6) |

## 1. What to test

- **Test what users see and do**, not implementation details such as function names, data structures or CSS classes [1]. This is the same "behavior, not implementation" rule as in the unit and integration docs.
- **Don't test third-party sites or servers you don't control.** Their content, cookie banners and overlays can change and break your tests. Mock those responses with `page.route()` and `route.fulfill()` instead [1].
- **With a database, control the test data.** Run against an environment whose data doesn't change unexpectedly [1]. See §8.
- Keep the e2e layer small and focused on user journeys. That framing comes from the integration doc's sources ([Integration §2](./integration-test-best-practices.md#2-balance-against-unit-and-end-to-end-tests)), not from Playwright's docs.

## 2. Test isolation

- **Each test gets its own browser context.** The docs describe contexts as "equivalent to incognito-like profiles" [7]. Each context has its own cookies and local and session storage. Contexts are cheap to create, and many can run in one browser [7].
- **Start each test from a clean slate rather than cleaning up after it.** Cleanup is easy to forget, and some state, such as visited links, can't be fully cleared [7].
- **Benefits:** a failure points only at its own test, you can rerun one test on its own, and order doesn't matter under parallelism or sharding [7].
- **Repeated setup** (navigation, sign-in) can go in `test.beforeEach`. A little duplication is fine if it keeps tests clear [1]. For reuse across files, fixtures are the better tool (§6).
- **Multiple users in one test:** create a separate context per user, for example an admin and a regular user in a chat app [7][5].
- **Check for hidden order dependence.** `--shuffle` (1.64) runs tests in random order and prints a seed you can pass back to reproduce that order [25]. Serial mode is the opposite and isn't recommended (§9).

## 3. Locator strategy

- **Prefer user-facing locators.** The best-practices page uses `getByRole('button', { name: 'submit' })` over CSS or XPath as its example [1]. The locators guide recommends role locators first, as the closest match to how users and assistive technology see the page [2]. The full set is `getByRole`, `getByText`, `getByLabel`, `getByPlaceholder`, `getByAltText`, `getByTitle` and `getByTestId` [2].
- **Test ids are a fallback.** `getByTestId` is resilient to change, but users can't see test ids [2]. The attribute defaults to `data-testid`; change it with `use: { testIdAttribute }` or `selectors.setTestIdAttribute()` [2].
- **CSS and XPath are a last resort.** The guide calls long structural chains a bad practice because they break when the DOM changes. XPath also doesn't pierce shadow DOM, while other locators pierce open shadow roots [2].
- **Locators are strict.** Actions throw if a locator matches more than one element [2]. `first()`, `last()` and `nth()` turn strictness off, but the guide discourages them because the target can shift when the page changes [2].
- **Chain and filter** instead of writing a single complex selector [1][2]:
  - `filter()` accepts `hasText`, `hasNotText`, `has`, `hasNot` and `visible`. Locators inside `has` and `hasNot` are resolved relative to the outer element [2].
  - `and()` requires both locators to match. `or()` accepts either; add `first()` if both might appear [2].
  - `locator.within(container)` (1.64) scopes an existing locator to a container. `nth()` and `first()` inside it apply per container, which makes column-style queries possible [25].
  - `locator.visible()` (1.63) is the recommended replacement for `:visible` [26].
- **Generate rather than guess.** Codegen's "Pick Locator", UI mode and the VS Code extension all suggest locators, favoring role, text and test id [1][21][22].
- **Built-in auto-waiting.** Before acting, Playwright checks that the target is visible, stable, receives events, is enabled and (since 1.65) isn't inside an `inert` subtree. Different actions run different subsets of these checks [4][24]. `force: true` skips the non-essential checks [4]; the lint rule `no-force-option` flags it [30].

## 4. Web-first assertions, not manual waits

- **Use assertions that retry.** `await expect(locator).toBeVisible()` and similar assertions keep re-checking until they pass or time out [1][3]. `expect(await locator.isVisible()).toBe(true)` checks only once [1].
- **Always `await`** both `expect` and Playwright API calls [1].
- **Non-retrying matchers** (`toBe`, `toEqual` and so on) are fine for plain values. On values that depend on asynchronous page updates they cause flaky tests [3]. For retried checks on other values, use `expect.poll` (default 5 s timeout) or `expect(...).toPass()`. Note that `toPass` has no timeout by default and ignores the configured expect timeout [3].
- **Useful retrying assertions** include `toHaveText`, `toContainText`, `toHaveValue`, `toHaveCount`, `toHaveURL`, `toHaveAccessibleName`, `toHaveRole`, `toContainClass`, `toMatchAriaSnapshot` and `toBeOK` for API responses [3].
- **Don't sleep.** The actionability page says to use assertions for state and content rather than fixed waits [4]. The lint plugin's recommended set bans `waitForTimeout`, `waitForSelector`, `waitForNavigation` and `networkidle` [30].
- **Waiting on network events:** start `page.waitForResponse()` *before* the action that triggers it, then await the promise afterwards [14].
- **Soft assertions:** `expect.soft()` records a failure without stopping the test [1][3]. Custom messages (`expect(locator, 'should be logged in')`) appear in reports [3]. `expect.configure` creates an `expect` with preset timeouts or soft mode [3].
- **Timeouts:** 5 s per assertion and 30 s per test by default. The test timeout includes fixtures and `beforeEach` [3][16].

## 5. Auth reuse

- **Log in once in a setup project.** Save the state with `storageState`, point each browser project at the saved file, and declare `dependencies: ['setup']` [5][1]. Setup tests show up in reports and traces and can use fixtures. Project dependencies are the documented way to do global setup [17].
- **Keep the state out of git.** Save it under `playwright/.auth/` and add that folder to `.gitignore`, because it holds sensitive cookies and headers [5].
- **Pick the account model that matches what tests change on the server** [5]:
  - One shared account, when tests don't change server-side state that other tests depend on.
  - One account per worker, when tests change server state in parallel. A worker-scoped fixture keys the account on `parallelIndex` [5].
  - One saved state per role (for example `admin.json` and `user.json`), applied with `test.use({ storageState })` [5].
- **Log in through the API when you can.** `request.post(...)` followed by `request.storageState()` avoids clicking through the UI [5][19].
- **Caveats** [5]:
  - `sessionStorage` isn't saved; restore it yourself with `addInitScript`.
  - Apps that keep tokens in IndexedDB need `indexedDB: true` when saving.
  - UI mode doesn't run setup projects by default, so run them yourself [5][21].
- **Signed-out tests:** `test.use({ storageState: { cookies: [], origins: [] } })` [5].

## 6. Fixtures vs. page objects

- **Fixtures replace most hooks.** Setup and teardown sit together, fixtures are reusable across files, they run only when a test asks for them, and they can depend on each other [6].
- **Fixture features** [6]:
  - `test.extend()`, with cleanup after `await use(value)`.
  - Worker scope (`{ scope: 'worker' }`), for example one database user per worker.
  - `{ auto: true }` for global hooks such as capturing logs on failure.
  - `{ option: true }` for values that projects can configure.
  - `{ box: true }` hides noisy fixtures in reports.
  - `mergeTests()` combines fixture modules.
- **Page objects** keep locators in one place and give tests a higher-level API [15]. The POM page creates objects with `new` inside each test [15]. The fixtures guide shows the better pattern: expose the page object as a fixture that navigates and seeds data before the test and cleans up after it [6]. In practice they combine: page objects hold locators and actions, and fixtures handle their lifecycle and data.
- **1.65 change to watch for:** class fields now follow `useDefineForClassFields`. A field initializer such as `readonly submit = this.page.getByRole(...)` that reads a constructor parameter property now throws. Move the initialization into the constructor, or set the flag to false [24].
- **`test.step`** groups actions into named steps in reports and traces. Options: `box` (report errors at the step's call site), `timeout`, `subtitle`, `params` and `location`. `test.step.skip()` also exists [28][26]. Steps are a good fit inside page-object methods.

## 7. Network mocking and real backends

- **Mock what you don't control** (third-party APIs) so responses are predictable [1][13]. Use `page.route()` or `context.route()` with `route.fulfill()` [13]. Routes on the context also cover popups [14].
- **Patch real responses** with `route.fetch()`, then fulfill with an edited body. This keeps real data but forces one field [13][14]. `route.continue()` changes the outgoing request; `route.abort()` blocks it [14].
- **Replay with HAR files:** record with `routeFromHAR(..., { update: true })`, commit the file and replay it. Matching is strict on URL, method and POST body [13].
- **WebSockets:** `routeWebSocket()` (1.48) mocks a socket fully or sits in front of the real server [13][23].
- **Service workers hide traffic** from `route()`. That includes Mock Service Worker. Set `serviceWorkers: 'block'` if requests seem to be missing [14].
- **URL patterns:** a glob must match the whole URL. Prefer a RegExp for complex matching. Since 1.52, `?` and `[]` aren't glob syntax [14][23].
- **When to hit real backends:** the docs give no explicit criteria [13]. The best-practices page implies the split: mock third parties, and run your own stack against a staging environment with controlled data [1]. `webServer` in the config starts your app before the tests [16][29]. Use `reuseExistingServer: !process.env.CI` so local runs reuse a running dev server [16].
- Mocking your own backend in e2e tests brings the drift risk covered in [Integration §6 (contract testing)](./integration-test-best-practices.md#6-contract-testing).

## 8. Test data management

- **Create data through the API, not the UI.** The `request` fixture can set up server state before a UI test and check server state after a UI action [19]. `page.request` shares cookies with the browser context; `request.newContext()` is isolated [19].
- **Make data unique per test or per worker.** Use `testInfo.testId` for record ids and `testInfo.outputPath()` for file paths. A worker-scoped fixture keyed on `workerIndex` can give each worker its own user [8].
- **Handle retries.** `testInfo.retry` tells a test or fixture that it is retrying, for example so it can clear server state first [10].
- **Use locks for shared resources.** When a resource can't be isolated (an external service, a global account setting), a named `lock` (1.63) stops tests that share it from overlapping. Everything else keeps running in parallel [26][8]. `-exclusive-` (1.65) runs a test alone [24].
- **Control time.** The Clock API (1.45, `page.clock.install()`) controls time in the page [23]; the clock guide itself wasn't read.
- More on isolation and cleanup strategy: [Integration §5](./integration-test-best-practices.md#5-test-data-setup-isolation-and-cleanup).

## 9. Parallelism and sharding

- **Default behavior:** files run in parallel across worker processes, and tests within a file run in order in one worker [8]. `fullyParallel: true` parallelizes individual tests [8][16]. Each worker has its own browser and is restarted after a failure [8].
- **Avoid serial mode.** `describe.configure({ mode: 'serial' })` skips the rest of the group after a failure and retries the whole group [8][10]. The docs suggest making tests isolated instead [8]. Locks (§8) are the narrower tool when a shared resource is the reason for serializing.
- **Shard across machines** with `--shard=x/y` [9]:
  - Set `fullyParallel` so shards get even loads; without it, whole files are assigned to shards [9].
  - Use the `blob` reporter on CI and combine shards with `npx playwright merge-reports` [9].
  - In GitHub Actions: a matrix with `fail-fast: false`, one blob artifact per shard, and a merge job [9].
  - Since 1.65, a sharded run fails when no shard has tests [24].
- **Workers on CI:** the CI guide suggests `workers: 1` on CI for stability and reproducibility, and sharding to scale out [12]. Powerful runners can use more workers [12]. On CircleCI's medium class (2 cores), more than 2 workers causes timeouts [12].

## 10. Flakiness: retries, traces, and why retries aren't a fix

- **Outcomes:** with `retries` set, a test is *passed*, *flaky* (failed, then passed on retry) or *failed* [10]. Retries are off by default; the example config uses 2 on CI [10][16].
- **Retries hide flakiness unless you act on the *flaky* label.** Use `failOnFlakyTests` or `--fail-on-flaky-tests` (1.52) to fail CI on flaky tests [29]. The `failures` reporter (1.65) also lists successful retries [24]. `retryStrategy: 'isolated'` (1.62) moves retries to the end of the run, one at a time. That makes it easier to tell a real interaction bug from interference between tests, at the cost of run time [27][29].
- **Traces:** `trace: 'on-first-retry'` is the recommended CI setting [1][11][16]. `'on'` for every test is slow [1][11]. `'retain-on-failure'` records every test and keeps only the failures, and doesn't need retries [11]. Release notes also mention `retain-on-failure-and-retries` (1.59) [23].
- **Prefer traces to videos.** The trace viewer has a timeline, DOM snapshots, network and console [1][11]. Since 1.63, traces can also capture aria and screen snapshots per action [26].
- **Common causes the docs warn against:** manual waits, non-retrying assertions on async state, `first()` and `nth()`, long CSS chains, shared state and third-party content [1][2][3][7].
- For general flaky-test policy (quarantine with a time limit, ownership), see [Integration §7](./integration-test-best-practices.md#7-flakiness-and-determinism).

## 11. Debugging tools

- **UI mode** (`npx playwright test --ui`) [21]:
  - Watch mode, plus filtering by name, tag, project or status.
  - A timeline with before and after DOM snapshots, and network, console and attachment tabs.
  - Pick Locator.
  - Exposing it with `--ui-host=0.0.0.0` makes traces and secrets reachable by anyone who can reach that address [21].
- **Inspector:** `npx playwright test --debug`, optionally for one test by file and line (`file.spec.ts:9`). The VS Code extension adds breakpoints and live locator highlighting [1].
- **Codegen** (`npx playwright codegen <url>`) [22]:
  - Records actions and adds visibility, text and value assertions; since 1.55 it can generate `toBeVisible()` [23].
  - Refines locators until they're unique.
  - Can emulate devices, locale, timezone and color scheme.
- **Trace viewer** [11]:
  - Open traces with `npx playwright show-trace`, from the HTML report, or at trace.playwright.dev.
  - The docs say trace.playwright.dev loads the trace entirely in your browser and sends no data out [11].
- **Locally:** `npx playwright test --trace on` then `npx playwright show-report` [1].

## 12. CI setup

- **Install steps:** `npm ci`, then `npx playwright install --with-deps`, then `npx playwright test` [12]. Install only the browsers you need, for example `install chromium --with-deps` [1].
- **Don't cache browsers.** Restoring the cache takes about as long as downloading, and Linux system dependencies can't be cached [12].
- **Use Linux runners** because they're cheaper [1]. Run on every commit and PR [1].
- **Docker image** `mcr.microsoft.com/playwright:vX.Y.Z-noble` [20]:
  - Pin the tag, and keep it identical to your `@playwright/test` version, or Playwright can't find the browsers.
  - Run with `--init` and `--ipc=host`.
  - The image runs as root, which is fine for your own tests. Use `pwuser` and a seccomp profile for untrusted sites [20].
  - Alpine isn't supported [20].
- **Config switches for CI** [16][12][29]:
  - `forbidOnly: !!process.env.CI` fails the run on a leftover `test.only`.
  - `retries: 2` on CI.
  - `globalTimeout` so a hung run still writes a report. Make any job-level timeout longer than it.
  - `reuseExistingServer: !process.env.CI`.
- **Reporters:**
  - With no reporter set, Playwright uses `dot` on CI and `list` locally [29].
  - Use `html` for a browsable report, `blob` for shards and `junit` for CI test tabs (Azure's example uses JUnit) [9][12].
  - Use `failures` and `onlyFailures` (1.65) to keep output and artifacts small [24].
- **Artifacts:** upload `playwright-report/` with `if: ${{ !cancelled() }}` so it's kept when tests fail. The guide's example keeps it for 30 days [12].
- **Faster PR feedback:** `--only-changed` (1.46) runs only tests affected by the change, before the full suite [12][23]. `testProject.default: false` (1.64) keeps extra browsers in the config without running them locally; on CI, run them with `--project="*"` [25].

## 13. Visual regression caveats

- **Rendering differs by platform.** OS, browser version, hardware, power source and headless mode all change rendering, so baselines are stored per browser and platform (`name-chromium-darwin.png`) [18]. The page says to run tests in the same environment that generated the baselines [18]. In practice that means generating and checking them in the pinned Docker image (§12); the page itself doesn't mention Docker.
- **First run:** the test fails and writes the baseline [18]. Update baselines with `--update-snapshots` [18]. Since 1.64, `missing` mode creates new baselines without failing the run, and `changed` updates only the mismatched ones [25][29].
- **Tolerances:**
  - `threshold` is the per-pixel color tolerance (default 0.2), and `maxDiffPixels` caps how many pixels may differ [18].
  - `stylePath` injects CSS to hide volatile content [18].
  - Move the mouse away (`page.mouse.move(-1, -1)`) to avoid hover effects [18].
- **Commit and review baselines** in version control [18]. Keep OS and browser versions consistent for visual tests [1].
- **Assert structure instead of pixels where you can.** `toMatchAriaSnapshot()` checks the page's accessibility tree, which avoids pixel noise [3][23].

## 14. Linting

- **Use TypeScript and ESLint.** Enable `@typescript-eslint/no-floating-promises` to catch missing `await`s, and run `tsc --noEmit` on CI [1].
- **eslint-plugin-playwright** (v2.12.2, still at `mskelton/eslint-plugin-playwright`) [30][31]:
  - Apply `flat/recommended` only to test files.
  - The recommended set includes `missing-playwright-await`, `prefer-web-first-assertions`, `no-wait-for-timeout`, `no-wait-for-selector`, `no-networkidle`, `no-force-option`, `no-element-handle`, `no-page-pause`, `no-focused-test`, `no-skipped-test`, `no-conditional-in-test`, `no-conditional-expect`, `expect-expect` and `prefer-locator` [30].
  - `no-raw-locators` is available but not in the recommended set [30]. It is a reasonable opt-in to enforce §3.
- **Keep Playwright current** (`npm install -D @playwright/test@latest`) and read the release notes for breaking changes [1]. 1.65 alone changed inert handling, cookie matching and class-field semantics [24].

## From general knowledge (not from the sources read)

- `@typescript-eslint/no-floating-promises` needs type-aware linting (`parserOptions.projectService` or `project`); without it the rule doesn't run.
- When you mock your own backend in e2e tests, back the mocks with contract tests or a smaller set of unmocked tests. Otherwise the mocks drift from the real API.
- Give generated data a per-run prefix (for example the run id plus `testInfo.testId`) so a nightly job can clean up leftovers when teardown doesn't run.
- `toHaveScreenshot` also takes `mask` (to cover dynamic regions) and `animations: 'disabled'`. They weren't confirmed here because the visual comparisons page as read didn't mention them [18].
- Name tests after the user outcome they check, and avoid more than one user journey per test. A test that walks through a long journey fails far from the cause.

## Gaps / not confirmed

- **Summaries, not raw pages:** playwright.dev pages were read as model-written summaries. Exact wording and less prominent details may be missing.
- **Release notes:** the playwright.dev release-notes page was read only up to character 100,000 of about 215,000, which reaches back to roughly 1.45. Earlier releases weren't read. Versions 1.62–1.65 were checked against the GitHub release bodies [24]–[27]. Attributions for 1.45–1.61 rely only on the summarized release-notes page [23].
- **Not documented on the pages read:** when to hit a real backend vs. mock (§7), screenshot `mask` and `animations`, and `--update-snapshots` modes on the visual comparisons page (the modes came from the TestConfig API page [29]).
- **Not read:** the timeouts, global setup/teardown, clock, emulation, aria snapshots, reporters, CLI (`--last-failed`) and Test Agents pages. The codegen guide's `--save-storage`/`--load-storage` flags weren't confirmed; only the codegen intro was read.
- **Lint plugin:** only the README was read. The recommended rule list comes from the README's markers [30], and individual rule docs weren't read.
- **Docker page** showed `v1.64.1` tags while the current release is 1.65.1 [20][24]. The docs page may lag behind the release.
- Playwright Test Agents and MCP (1.56, 1.62) appear in the release notes but weren't evaluated for test-authoring advice.

## Possible follow-ups

- Read the clock, aria snapshot and timeouts guides. Then decide on a house rule for time-dependent UI and for `toMatchAriaSnapshot` vs. `toHaveScreenshot`.
- Write a reference `playwright.config.ts` and GitHub Actions or GitLab workflow for this repo: pinned Docker image, shards plus blob merge, `on-first-retry` traces, `failOnFlakyTests`, `forbidOnly`. Compare it with the existing `playwright-ci-debug` skill's GitLab setup.
- Add Playwright-specific smells (manual waits, `isVisible()` inside `expect`, `nth()`, serial mode, missing `await`) to the `test-smells` skill.
- Evaluate Playwright Test Agents (planner, generator, healer) against these practices.

## Sources

1. [Best Practices (playwright.dev)](https://playwright.dev/docs/best-practices)
2. [Locators (playwright.dev)](https://playwright.dev/docs/locators)
3. [Assertions (playwright.dev)](https://playwright.dev/docs/test-assertions)
4. [Auto-waiting / Actionability (playwright.dev)](https://playwright.dev/docs/actionability)
5. [Authentication (playwright.dev)](https://playwright.dev/docs/auth)
6. [Fixtures (playwright.dev)](https://playwright.dev/docs/test-fixtures)
7. [Isolation / Browser contexts (playwright.dev)](https://playwright.dev/docs/browser-contexts)
8. [Parallelism (playwright.dev)](https://playwright.dev/docs/test-parallel)
9. [Sharding (playwright.dev)](https://playwright.dev/docs/test-sharding)
10. [Retries (playwright.dev)](https://playwright.dev/docs/test-retries)
11. [Trace viewer (playwright.dev)](https://playwright.dev/docs/trace-viewer)
12. [Continuous Integration (playwright.dev)](https://playwright.dev/docs/ci)
13. [Mock APIs (playwright.dev)](https://playwright.dev/docs/mock)
14. [Network (playwright.dev)](https://playwright.dev/docs/network)
15. [Page object models (playwright.dev)](https://playwright.dev/docs/pom)
16. [Test configuration (playwright.dev)](https://playwright.dev/docs/test-configuration)
17. [Projects (playwright.dev)](https://playwright.dev/docs/test-projects)
18. [Visual comparisons (playwright.dev)](https://playwright.dev/docs/test-snapshots)
19. [API testing (playwright.dev)](https://playwright.dev/docs/api-testing)
20. [Docker (playwright.dev)](https://playwright.dev/docs/docker)
21. [UI Mode (playwright.dev)](https://playwright.dev/docs/test-ui-mode)
22. [Generating tests / Codegen intro (playwright.dev)](https://playwright.dev/docs/codegen-intro)
23. [Release notes (playwright.dev; first ~100k characters read, back to ~1.45)](https://playwright.dev/docs/release-notes)
24. [v1.65.0 and v1.65.1 releases (microsoft/playwright, GitHub)](https://github.com/microsoft/playwright/releases/tag/v1.65.0)
25. [v1.64.0 release (microsoft/playwright, GitHub)](https://github.com/microsoft/playwright/releases/tag/v1.64.0)
26. [v1.63.0 release (microsoft/playwright, GitHub)](https://github.com/microsoft/playwright/releases/tag/v1.63.0)
27. [v1.62.0 release (microsoft/playwright, GitHub)](https://github.com/microsoft/playwright/releases/tag/v1.62.0)
28. [Test class API, `test.step` (playwright.dev)](https://playwright.dev/docs/api/class-test)
29. [TestConfig API (playwright.dev)](https://playwright.dev/docs/api/class-testconfig)
30. [eslint-plugin-playwright README (mskelton, GitHub)](https://github.com/mskelton/eslint-plugin-playwright)
31. npm registry metadata for `@playwright/test` (1.65.1) and `eslint-plugin-playwright` (2.12.2), via `npm view`

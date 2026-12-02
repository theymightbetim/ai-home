# Nuxt Testing Best Practices

Research date: 2026-12-01

How to test a Nuxt app: which layer each kind of test belongs in, how to set up `@nuxt/test-utils` with Vitest, and the Nuxt-specific helpers and pitfalls. Almost everything here comes from primary sources: the Nuxt docs (read as raw Markdown from the `nuxt/nuxt` repo), the `nuxt/test-utils` source, examples and GitHub releases, and the Vitest, Vue Test Utils, Vue, Pinia, Nitro and Playwright docs. No blogs were used. Where a point is my own inference from source code rather than something the docs state, it says so. Points from general knowledge are kept in their own section.

**Versions cited** (from `npm view` on the research date [41]):

| Package | Version | Published |
|---|---|---|
| `nuxt` | 4.7.1 (`latest`; the `main` branch is `5.0.0-0`) | 2026-11-30 |
| `@nuxt/test-utils` | 4.4.0 | 2026-11-08 |
| `vitest` | 5.1.2 (5.2.0-beta.1 also out) | 2026-11-25 |
| `@vue/test-utils` | 2.6.0 | 2026-11-15 |
| `pinia` / `@pinia/testing` | 4.1.0 / 2.0.2 | 2026-10-14 |
| `nitropack` (Nitro v2, used by Nuxt 4) | 2.14.0 | 2026-11-23 |
| `@playwright/test` | 1.65.2 | 2026-12-01 |

`@nuxt/test-utils` 4.4.0 declares peers `vitest ^4.0.2 || ^5.0.0`, `nuxt ^3.21.0 || ^4.0.0 || ^5.0.0-0`, `@vue/test-utils ^2.4.2`, `happy-dom >=20.0.11`, `jsdom >=27.4.0`, `@testing-library/vue ^8.0.1`, `@playwright/test ^1.43.1`, and Node `^20.19.0 || ^22.12.0 || >=24.0.0` [23].

**How the sources were read.** The Nuxt testing guide was read in full as raw Markdown from `nuxt/nuxt` `main` (commit `16a0cfc`). It is byte-identical to the `4.x` branch copy, so it applies to Nuxt 4.7 [1]. `nuxt/test-utils` was shallow-cloned at the 4.4.0 tag's tree and its source and examples were read directly [8]–[16]. Release notes were read in full through `gh` [17]–[22]. Vitest, Vue Test Utils, Vue, Pinia, Nitro and Playwright pages were read through a fetch tool that returns a model-written summary, not the raw page.

Companion docs: [Unit Test Best Practices](./unit-test-best-practices.md), [Integration Test Best Practices](./integration-test-best-practices.md), [Playwright Best Practices](./playwright-best-practices.md) and [Identifying bad tests](./identifying-bad-tests.md). Overlapping topics link there instead of repeating them.

## Recent changes that affect the advice

| Version | Change | Why it matters |
|---|---|---|
| test-utils 3.19 | `defineVitestProject` added for Vitest workspaces/projects; Nuxt-environment browser testing [22] | Start of the projects-based setup that is now the recommended one |
| Vitest 3.2 | `workspace` deprecated in favour of `test.projects` [25] | Use `projects`, not a `vitest.workspace` file |
| test-utils 3.21 | `registerEndpoint` `once` option; `renderSuspended` rerender; `mockNuxtImport` accepts the imported function itself as target [22] | |
| test-utils 3.22 | `route: false` skips the initial route change; mount/render helpers reject on render errors [22] | Errors in setup now fail the test instead of being swallowed |
| test-utils **4.0** | Requires Vitest 4; Nuxt now boots in a `beforeAll` hook, not `setupFiles`; `mockNuxtImport` factory receives the original [17] | Mocks now apply to composables used in plugins and middleware. Breaking: Nuxt composables called at the top level of a `describe` block throw `[nuxt] instance unavailable`. Missing exports from `vi.mock` factories now throw |
| test-utils 4.1 | Server logs silenced in e2e by default; `useRuntimeConfig()` config fix [18] | |
| test-utils 4.2 | `render` helper for Vitest Browser Mode; `spy` option on mount/render helpers; Nuxt 5 / Nitro Vite environment support [19] | |
| test-utils 4.3 | Vitest 5 support; `unmockNuxtImport` [20] | |
| Vitest **5.0** | Inline projects now inherit the root config by default (`extends`) [25] | `defineVitestProject` opts out (`extends: false`) so Nuxt's Vite plugins aren't registered twice [9]. Your plain inline projects (`unit`, `e2e`) do inherit root options |
| test-utils 4.4 | `mockNuxtImport` returns the mock; module option to strip `data-testid` from builds [21] | Less need for `vi.hoisted` (see §5) |
| VTU 2.6.0 | Plain object/array props are no longer deeply reactive [30] | Tests that mutate a prop object in place must wrap it in `reactive()` or pass a new value to `setProps` |

## 1. The testing layers in a Nuxt app

The Nuxt docs describe two environments and recommend three folders, each its own Vitest project [1][2]:

| Layer | Folder (or suffix) | Environment | Tools |
|---|---|---|---|
| Pure unit: utils, pure composables, store logic, server helpers | `test/unit/` (`*.unit.spec.ts`) | `node` (or `happy-dom` for plain DOM components) | Vitest, plain VTU `mount` |
| Nuxt-runtime: components, composables and pages that need auto-imports, plugins, injections, router | `test/nuxt/` (`*.nuxt.spec.ts`) | `nuxt` (happy-dom or jsdom underneath) | `@nuxt/test-utils/runtime` |
| End-to-end: built app over HTTP or in a browser | `test/e2e/` (`*.e2e.spec.ts`) | `node` | `@nuxt/test-utils/e2e`, or `@nuxt/test-utils/playwright` |

- The **Nuxt environment** runs a test file inside a Nuxt app in a DOM emulator, with auto-imports, plugins and injections available. `mountSuspended`, `mockNuxtImport` and the other runtime helpers need it, and it only exists for Vitest [1].
- The **Node environment** is for e2e tests, which drive the app from outside, and for unit tests that don't need Nuxt [1].
- A file can be in only one environment, so `@nuxt/test-utils/runtime` and `@nuxt/test-utils/e2e` can't share a file [1].
- The Nuxt docs say unit tests should not rely on Nuxt runtime features such as auto-imports [1]. Vue's own guide says the same in general terms: test components through props, events, slots and rendered output, and pull logic worth testing in depth out into a plain function [31].
- **Server routes** are not a separate environment. Test them end-to-end with `$fetch` against a built server, or unit-test the handler's logic (§8).
- A fourth, newer option: **Vitest Browser Mode** through `@nuxt/test-utils/browser` runs Nuxt-environment component tests in a real browser (§10) [1][19].

For how many tests each layer should get, see [integration-test-best-practices.md](./integration-test-best-practices.md) §2. The Nuxt-runtime layer is effectively a narrow integration test in Fowler's terms (component plus real Nuxt plugins, HTTP mocked).

## 2. Setup: `@nuxt/test-utils` and Vitest projects

**Install** [1]: `@nuxt/test-utils vitest @vue/test-utils happy-dom playwright-core` (choose `happy-dom` or `jsdom`; `playwright-core` only for `createPage` without `@playwright/test`).

**Recommended config: `defineConfig` plus projects** [1][16]. This is what the Nuxt guide and the `app-vitest` example now show. The v4.0 release notes describe that example as following the "advised setup guidelines" [17].

```ts
// vitest.config.ts
import { defineConfig } from 'vitest/config'
import { defineVitestProject } from '@nuxt/test-utils/config'

export default defineConfig({
  test: {
    projects: [
      { test: { name: 'unit', include: ['test/unit/*.{test,spec}.ts'], environment: 'node' } },
      { test: { name: 'e2e', include: ['test/e2e/*.{test,spec}.ts'], environment: 'node' } },
      await defineVitestProject({
        test: { name: 'nuxt', include: ['test/nuxt/*.{test,spec}.ts'], environment: 'nuxt' },
      }),
    ],
  },
})
```

- Use `defineVitestProject` **only** for Nuxt-environment projects. E2E stays a plain `environment: 'node'` project [1].
- Each file should match exactly one project. The Nuxt docs say keeping Nuxt-environment and e2e tests apart matters for stability [1].
- Run one layer with `vitest --project unit` (or `nuxt`, `e2e`) [1][25].
- Co-located tests work with suffix globs (`**/*.nuxt.{test,spec}.ts`), as in the `app-vitest-co-location` example [1][16].
- `package.json` needs `"type": "module"`, or the config file must be named `vitest.config.mts` [1].
- Adding `@nuxt/test-utils/module` to `nuxt.config` is **optional**. It adds a Vitest panel to Nuxt DevTools [1]. The config helper loads the module itself when it resolves the Vite config [9].
- `.env.test` is loaded for tests [1][9].
- Nuxt-specific options go under `test.environmentOptions.nuxt`: `rootDir`, `domEnvironment` (`'happy-dom'` default, or `'jsdom'`), `overrides` (extra Nuxt config), and `mock.intersectionObserver` / `mock.indexedDb` [1].
- **TypeScript:** files under `test/nuxt/` and `tests/nuxt/` are added to the Nuxt app's TS context by default, so `#imports`, `~/` and auto-import types resolve. Add other folders through `typescript.tsConfig.include` [1].

**`defineVitestConfig` (older, simpler style)** still exists in 4.4.0 [9]:
- With `environment: 'nuxt'` it makes every file a Nuxt-environment test. The `i18n` example uses it this way [16].
- With any other environment, it **automatically splits** into two projects: a `nuxt` project matching `**/*.nuxt.{test,spec}.*` and `{test,tests}/nuxt/**`, and a default project for everything else [9]. 4.3 changed this default to include the nested `test/nuxt/**` folder [20].
- It **throws** if you also pass `projects`; the error tells you to use `defineVitestProject` instead [9].
- The Nuxt guide no longer shows `defineVitestConfig` at all [1]. Inference: treat it as legacy and use `defineConfig` with projects for new setups.

## 3. The Nuxt environment: when you need it and what it costs

**When you need it** [1]: the code under test uses auto-imported composables (`useState`, `useFetch`, `useRoute`, `useRuntimeConfig`, `useNuxtApp`), component auto-imports, plugin injections (`$i18n`, a Pinia instance from `@pinia/nuxt`), Nuxt routing or middleware, or the `#imports`/`#components` aliases. If it doesn't, a `node` or `happy-dom` project with plain VTU is lighter (§4).

**What it is** (from the source; partly inference):
- At config time, the helper loads Nuxt with `ssr: false` and `test: true`, starts a build, takes the **client** Vite config, and stops [9]. The environment declares `viteEnvironment: 'client'` [12]. Inference: code runs as client code, so `import.meta.client` is true and server-only branches don't run.
- `window.__NUXT__` starts with `serverRendered: false` and empty `data`/`state` [12]. There is no SSR payload to hydrate from.
- `window.fetch` and `$fetch` are replaced by an in-memory h3 app that serves **only** endpoints registered with `registerEndpoint` (plus Nuxt's build-manifest routes). Your real `server/` routes are not served [12][16].
- Since 4.0, the Nuxt app starts in a `beforeAll` hook, after the file's `vi.mock` and `mockNuxtImport` calls are registered [17].
- One Nuxt app is created per test file, and plugins and `app.vue` run before tests. The docs warn not to mutate global state, or to reset it afterwards [1].

**Cost:**
- Every Nuxt-environment file pays for a Nuxt app plus a DOM. Vitest's performance guide says jsdom and happy-dom are costly to create per file, and happy-dom is cheaper than jsdom [27].
- Resolving the config starts a partial Nuxt build each time Vitest starts [9]. An open test-utils issue reports slow setup on every rerun (#314); only the title was read [40].
- Keep the `nuxt` project's `include` narrow so pure tests don't pay this cost.

**`// @vitest-environment nuxt` comment vs. file naming.**
- Vitest supports a `// @vitest-environment <name>` docblock per file [24].
- The Nuxt guide now **warns against** using it to pick the Nuxt environment. Choose the environment with each project's `include` glob instead, because the comment changes the environment without adding or removing the Vite plugins that `defineVitestProject` sets up [1].
- Inference from source: `mockNuxtImport`, `mockComponent` and `unmockNuxtImport` are compile-time macros applied by the test-utils module's Vite plugin. If that plugin isn't loaded, they throw a "did not get transpiled" error at runtime [10][13].
- So name the file or folder (`*.nuxt.spec.ts`, `test/nuxt/`) and let the project globs route it.

## 4. `mountSuspended` vs. `renderSuspended` vs. plain VTU `mount`

| Helper | Use when | Notes |
|---|---|---|
| `mountSuspended(Comp, opts)` | Component needs the Nuxt runtime, or has async setup (`await useFetch`) | Wraps VTU `mount` in a `<Suspense>` helper, provides the Nuxt app's `provides` and `globalProperties`, and navigates to `route` (default `/`) first [1][11]. Accepts VTU mount options plus `route` (`false` skips navigation), `spy`, `scoped` [1][11] |
| `renderSuspended(Comp, opts)` | Same, but you prefer Testing Library queries (`screen.getByRole`) | Needs `@testing-library/vue` and Vitest `globals: true` for cleanup. Renders into `<div id="test-wrapper">` [1] |
| `render` / `page.render` from `@nuxt/test-utils/browser` | Real-browser component tests (Vitest Browser Mode) | Returns Vitest locators; use `container`, not `attachTo` [1] |
| VTU `mount` | Component doesn't use Nuxt composables, auto-imports or context | The Nuxt guide documents a separate `@vitejs/plugin-vue` + `happy-dom` setup for this case [1] |

Details:
- Both Nuxt helpers are **async**: always `await` them. Since 3.22 they reject if the component throws during render [22].
- `mountSuspended` **unmounts components from earlier calls** before mounting (it calls `cleanupAll()` first) [11]. Don't keep a wrapper from a previous test and expect it to stay alive.
- `spy: true` exposes `setupState` with spied functions [1]. That tests internals. Vue's guide and the [unit-test doc](./unit-test-best-practices.md) §1 both argue for asserting on rendered output and emitted events instead [31]. Keep `spy` for rare cases.
- Plain VTU with an async-setup component needs a manual `<Suspense>` wrapper plus `flushPromises()` [28]. `mountSuspended` does this for you.
- Stubbing: VTU `global.stubs` and `shallow: true` still work through the mount options. VTU warns that `shallow` drops slot content and makes tests less realistic, and suggests `mount` with a few targeted stubs [29]. In Nuxt, prefer `mockComponent` for auto-imported components (§5).
- Vue's guide recommends Testing Library for black-box tests but advises caution with async components and Suspense [31]. `renderSuspended` handles the Suspense part.

## 5. `mockNuxtImport`, `mockComponent`, `registerEndpoint`

### `mockNuxtImport`
- Mocks an auto-import such as `useState`, `useRoute` or `navigateTo`, or your own auto-imported composable. The target can be a string name or, since 3.21, the imported function itself [1][22].
- It is a **macro compiled to a hoisted `vi.mock`**. You can mock each import **once per file**, and the factory can't use variables from the surrounding file [1][10]. Vitest's own rule is the same: `vi.mock` runs before all imports, and its factory can't reference outside variables [26].
- **Changing the mock per test.** There are three documented ways:
  1. Create the spy in `vi.hoisted` and return it from the factory. Then set `mockImplementation` per test and restore or reset between tests [1][26].
  2. Since 4.0, the factory receives the original: `mockNuxtImport(useRoute, original => vi.fn(original))`. Then override with `vi.mocked(useRoute).mockImplementation(...)` and call `vi.resetAllMocks()` in `beforeEach` [1][17].
  3. Since 4.4, it **returns the mock**: `const useStorageMock = mockNuxtImport('useStorage', () => vi.fn())`. This removes the need for `vi.hoisted` in the simple case [10][21]. This one is in the JSDoc and release notes but not yet in the Nuxt guide.
- `unmockNuxtImport(target)` (4.3) undoes a mock [10][20]. It is not in the Nuxt guide.
- Reset semantics: `vi.clearAllMocks` clears call history only. `resetAllMocks` also resets implementations. `restoreAllMocks` only restores `vi.spyOn` spies [26]. The Nuxt examples use `vi.resetAllMocks()` in `beforeEach` [16].
- Since 4.0, mocks take effect **before** Nuxt starts. Mocking a composable used inside a plugin or global middleware now works; the `middleware.spec.ts` example does exactly that [16][17].
- Since 4.0, a `vi.mock` factory that leaves out an export **throws** when that export is accessed. Spread `importOriginal()` [17].

### `mockComponent`
- Replaces a component by PascalCase name or by path/alias. It takes an options object, a factory, or `() => import('./Mock.vue')` [1].
- It is hoisted too. Inside the factory, import Vue APIs dynamically (`const { ref, h } = await import('vue')`) rather than using top-level imports [1].
- The first argument must be a string literal [13].

### `registerEndpoint`
- Registers a handler on the in-memory h3 app behind `fetch`/`$fetch` in the Nuxt environment [1][12]. A component's `useFetch('/api/x')` then gets your fixture with no server running.
- Defaults to GET. Pass `{ method, handler, once }` for other methods or a one-shot response [1].
- It **returns an unregister function**, and registrations stack: unregistering the second restores the first, and with none left you get a 404 [16]. Use this to avoid leaking endpoints between tests.
- It works with query strings (4.0), native `fetch`, `$fetch.create` (3.20), and with h3 v2 handler syntax (3.23) [17][22][16].
- The example suite mocks an absolute external URL (`https://jsonplaceholder...`) directly [16]. The guide also suggests pointing an external `baseURL` at an empty value under a `$test` config override so requests go to the mock app [1].
- It only works in the runtime environment; elsewhere it throws [10].

## 6. Composables: `useState`, `useFetch`/`useAsyncData`, `useRuntimeConfig`

- **Where they work.** In a Nuxt-environment file, a composable that only needs the Nuxt app can be called directly in a test body. The examples call `useRuntimeConfig()`, `useRoute()` and `useState()` inside `it` blocks [16].
- Since 4.0, don't call them at the top level of `describe`. Use `beforeAll`, `beforeEach` or the test itself [17].
- Composables that need a component instance (lifecycle hooks, `await` in setup) should be mounted. Vue's guide shows a `withSetup` host-component helper for this [31]. In Nuxt, `mountSuspended(defineComponent({ setup() { ... } }))` plays that role (inference, based on [1][11]).
- **`useState`** state lives on the per-file Nuxt app, so it **persists between tests in the same file**. The `mount-suspended.spec.ts` example sets `useState('testState')` across tests [16]. Reset it in `afterEach` with `clearNuxtState(keys?)`; since Nuxt 4.4 it can reset to the `init` value (`{ reset: true }`, default from config) [5].
- **`useFetch` / `useAsyncData`**:
  - Serve the response with `registerEndpoint` and mount the component with `mountSuspended`, which awaits async setup [1][16].
  - Calls that share a key share `data`, `error`, `status` and `pending` [4]. With an auto-generated key (file plus line), two tests mounting the same component may see each other's cached data (inference). `clearNuxtData` deletes cached data, errors and pending promises [4].
  - The environment is client-only with no server payload [9][12]. SSR-only behaviour (`server: true` data present before hydration, `useRequestEvent`, `useRequestHeaders`) is **not** exercised here. Cover it with e2e `$fetch` (§9). The `useAsyncData` docs note that with `server: false`, data isn't fetched until hydration ends [4]. Inference: in the Nuxt environment the app is not hydrating, so client-side fetching runs.
  - To mock the composable instead of the endpoint, use `mockNuxtImport('useFetch', ...)`. Mocking at the HTTP boundary with `registerEndpoint` keeps more real code under test. That fits the "mock at the boundary" advice in [integration-test-best-practices.md](./integration-test-best-practices.md) §3.
- **`useRuntimeConfig`** returns the values from `nuxt.config` (the `config.spec.ts` example checks `public` keys) [16]. 4.1 fixed inline config handling [18]. Override for tests with `.env.test`, `environmentOptions.nuxt.overrides`, or `$test`/`$env` blocks in `nuxt.config` [1][6].
- **Server utils that call `useRuntimeConfig()`** fail outside a Nuxt instance. Issue #949 ("instance is not available in server utils unit tests") is open; only the title was read [40]. Pass config in as a parameter, or test through e2e.

## 7. Pinia stores

- **Store logic as a pure unit test**: `beforeEach(() => setActivePinia(createPinia()))`. If your stores rely on Pinia plugins, also create an app and `app.use(pinia)`, because plugins only run once Pinia is installed in an app [32]. This needs no Nuxt environment, but the store file must not depend on Nuxt auto-imports. Import `defineStore` explicitly or put the file in the Nuxt project (inference).
- **Components outside Nuxt**: `mount(Comp, { global: { plugins: [createTestingPinia({ createSpy: vi.fn })] } })` [32]:
  - Actions are stubbed by default. `stubActions: false` runs them; an array or predicate stubs selectively.
  - `initialState` is keyed by store id. Getters can be overwritten in tests, and set back to `undefined` to restore them.
  - `createSpy` is required unless Vitest `globals: true` is on.
  - In a setup store, an action that calls another action directly bypasses the stub [32].
- **Inside the Nuxt environment with `@pinia/nuxt`**, `createTestingPinia` via `mountSuspended`'s `global.plugins` is **unreliable**:
  - Pinia issue #2555 (open) reports stores not mocked and a "App already provides property with key Symbol(pinia)" warning when the Nuxt module is installed. A comment from February 2026 says this still happens with test-utils 4.0 [34].
  - test-utils issue #737 was closed as fixed in 2024, but later comments (May 2026, test-utils 4.0.3) say it isn't [35].
  - Pinia's maintainer suggests using the real Pinia and arranging state rather than a mocked Pinia in this setup [34].
- **Pinia's own Nuxt guidance** [33]:
  - Nuxt-environment tests share one app and one Pinia across a file, so store state leaks between tests.
  - Add a Vitest setup file that, in `beforeEach`, calls `$dispose()` on every store from `getStores(usePinia())` and deletes its entry from `pinia.state.value`.
  - Then set up each test's state with `store.$patch()`. This resets stores only, not other Nuxt state.
- **E2E**: nothing Pinia-specific is needed [32][33].

## 8. Server routes and Nitro handlers

- **Officially documented path: e2e.** `await setup({ rootDir })` builds the app and starts a real server. Then `$fetch('/api/echo', { query })` or `{ method: 'post', body }` checks the full route, including h3 body and query parsing [1][16]. `fetch(url)` gives you status and headers. `getServerLogs()`/`clearServerLogs()` (logs captured by default since 4.1) let you assert on server output [1][18].
- **Not available in the Nuxt environment.** Real `server/` routes aren't served there; only `registerEndpoint` fixtures are [12]. One pattern in the examples registers a **real handler** at a URL by importing it: `registerEndpoint('/x', { method: 'POST', handler: await import('#server/api/forms/blob.post').then(r => r.default) })` [16]. This runs the handler through h3 in-process without a Nitro server. Route rules, server middleware and Nitro plugins don't run (inference).
- **Nitro's own docs.**
  - Nitro v2 (what Nuxt 4 ships, `nitropack` 2.14) has no testing guide in the pages read. Its `$fetch` page explains that internal calls skip HTTP and invoke the handler directly [38].
  - The newer Nitro docs (APIs such as `nitro/vite` and `serverFetch`, apparently Nitro v3; the page doesn't state a version) describe a Vitest integration: tests run in a `nitro` Vite environment, call `serverFetch('/api/hello')`, get a fresh Nitro app per file, and support `vi.mock` for modules imported by routes. The `vmThreads`/`vmForks` pools aren't supported, and tests always run in Node, so platform bindings such as `cloudflare:workers` are unavailable [36][37].
  - The test-utils config has an internal `nitroEnvironment` option and a `nitro-vite-env` example for Nuxt 5's `experimental.nitroViteEnvironment` [9][16]. It is marked `@internal`. I found no Nuxt doc that makes it a supported way to test server routes in-process.
- **Practical split** (synthesis): keep handler logic in plain functions under `server/utils/` and unit-test them in the `unit` project, passing config and dependencies in. Cover the h3 glue (validation, status codes, auth) with a few e2e `$fetch` tests. Use the `#server/...` + `registerEndpoint` pattern when you want a fast in-process check of one handler. See [integration-test-best-practices.md](./integration-test-best-practices.md) §3–§5 for real-vs-fake databases and data isolation.

## 9. E2E: `@nuxt/test-utils/e2e` vs. `@nuxt/test-utils/playwright` vs. plain Playwright

### `@nuxt/test-utils/e2e` (Vitest, Jest, Cucumber or Bun runner)
- Call `await setup({...})` in each `describe` or at file top level. It registers `beforeAll`/`afterAll` hooks that build and serve the app [1][16].
- Key options: `rootDir`, `build` (default true), `server`, `port`, `host` (test an already-running or deployed app, skipping the build), `dev: true` (dev server), `browser` + `browserOptions`, `setupTimeout` (120 s, or 240 s on Windows), `env`, `captureServerLogs` [1][14][16].
- `$fetch(path)` returns SSR HTML or JSON, `fetch(path)` returns a `Response`, and `url(path)` gives the absolute URL [1].
- `createPage(path)` returns a Playwright `Page` and **waits for hydration** before resolving. For later navigations, use `page.goto(url(p), { waitUntil: 'hydration' })` [1]. The docs warn that interacting before hydration causes flakiness [1].
- Inference: each file that calls `setup` builds and starts its own server unless you pass `host`. Group e2e assertions into few files, or run one server and point every file at it with `host` (the docs note this can be much faster) [1].
- Best for: SSR output checks (`$fetch` HTML), API route checks, and module fixture tests. This is the workflow the module-author guide uses [3].

### `@nuxt/test-utils/playwright` (Playwright Test runner)
- Configure with `defineConfig<ConfigOptions>({ use: { nuxt: { rootDir } } })`, or per file with `test.use({ nuxt: {...} })` [1].
- Import `test`/`expect` from `@nuxt/test-utils/playwright`. The `goto` fixture accepts `waitUntil: 'hydration'` or `'route'` [1][15].
- The Nuxt fixture is **worker-scoped**: each Playwright worker builds and starts the app once, bounded by `setupTimeout` [14][15].
- The example config uses Playwright defaults: `fullyParallel`, `forbidOnly` on CI, retries 2 on CI, `trace: 'on-first-retry'`, and 1 worker on CI [16].
- Best for: browser e2e when you want the Playwright runner, but don't want to write your own `webServer` and hydration wait.

### Plain Playwright against a built app
- Build once (`nuxt build`), then let Playwright start the server with `webServer: { command: 'node .output/server/index.mjs', url, reuseExistingServer: !process.env.CI }` and `use.baseURL` [39]. The `.output/server/index.mjs` path is from general knowledge.
- You lose the `hydration` wait. Wait on a user-visible signal with web-first assertions instead; see [playwright-best-practices.md](./playwright-best-practices.md) §4.
- Best for: the closest match to production, one build shared by every worker and shard, and suites that also run against staging.

All of [playwright-best-practices.md](./playwright-best-practices.md) (locators, isolation, auth reuse, network mocking, CI, sharding) applies to the last two options unchanged.

## 10. Speed

- **Put each test at the cheapest layer** (pure `node` < `happy-dom` + VTU < `nuxt` < e2e). The Nuxt docs' three-project layout exists for this [1][2]. See [integration-test-best-practices.md](./integration-test-best-practices.md) §2 on pushing tests down.
- **Nuxt environment**: happy-dom (the default) is cheaper than jsdom [27]. Keep the `nuxt` project's `include` tight. Every file in it pays for a DOM and a Nuxt app (§3).
- **Vitest knobs** [27]:
  - Isolation is on by default. `isolate: false` (with `threads`) is fastest for DOM suites, but only if tests leave no shared state. Nuxt-environment tests share global state by design, so measure first (`vitest doctor`).
  - `forks` is the default pool.
  - Shard with `--shard` and `--reporter=blob`, then `--merge-reports`.
  - Read the `Duration` breakdown (environment, import, transform, setup) before tuning.
- **E2E**: reuse one build. Use `host` to target a running server [1], `@nuxt/test-utils/playwright`'s per-worker fixture [15], or plain Playwright with `webServer` [39]. `dev: true` avoids a production build but tests dev-mode behaviour [16].
- **Browser Mode** (`@vitest/browser-playwright` + `@nuxt/test-utils/browser`) gives real-browser fidelity for component tests [1]. It is slower than a DOM emulator. Vue's guide says the same about browser-based component runners in general [31].
- Coverage: when coverage is enabled, the config turns on client sourcemaps automatically [9]. An open issue reports misleading component coverage through Nuxt imports (#891); only the title was read [40].

## 11. Common pitfalls

- **Auto-imports in "unit" tests.** A file in the `node`/`unit` project can't use `useState`, `ref` auto-imports or `#imports`. Either import explicitly (`import { ref } from 'vue'`) or move the test to the `nuxt` project [1]. The TS context only covers `test/nuxt/` by default, so the editor may be happy while the runner fails [1].
- **Picking the environment with a comment** instead of a project glob (§3) [1].
- **Calling composables at `describe` scope** after upgrading to test-utils 4 / Vitest 4 gives `[nuxt] instance unavailable` [17].
- **Mixing `runtime` and `e2e` imports** in one file [1]. test-utils 4.1 added a warning for e2e use inside the Nuxt Vitest setup [18].
- **Plugins and middleware run for real.** All plugins and `app.vue` run once per file before tests [1], and `mountSuspended` navigates to `/` by default, which runs global route middleware [1][11]. Mock their dependencies with `mockNuxtImport`, which since 4.0 applies before plugins run [17], or pass `route: false` [1]. The middleware example mocks `navigateTo` with `original => vi.fn(original)` to assert on redirects [16]. An older open issue asks for a way to mock plugins directly (#544); only the title was read [40].
- **SSR vs. client.** The Nuxt environment is client-only (`ssr: false`, client Vite environment, `serverRendered: false`) [9][12]. Hydration mismatches, `useRequestHeaders`, server-only components and SSR payload behaviour need e2e tests (`$fetch` for HTML, `createPage` for hydration) [1].
- **Leaking state.** `useState`, `useAsyncData` caches, Pinia stores and `registerEndpoint` registrations all live for the whole file. Use `clearNuxtState`/`clearNuxtData`, Pinia's dispose-all-stores setup file, and the unregister function that `registerEndpoint` returns [5][4][33][16].
- **Prop mutation after VTU 2.6.** Mutating a plain-object prop in place no longer re-renders. Pass a new object to `setProps`, or wrap the object in `reactive()` [30].
- **i18n and other modules.** Modules in `nuxt.config` load in the Nuxt environment, so `$t`/`t` work in `mountSuspended`/`renderSuspended` with `@nuxtjs/i18n` installed. The `i18n` example asserts translated text from the `en` locale [16]. Expect module plugins to run (and to cost time) in every Nuxt-environment file. Override module options for tests with `environmentOptions.nuxt.overrides` [1].
- **`data-testid` in production.** 4.4's `removeTestIdAttribute` module option can strip test ids from production builds [21]. If you use it, e2e tests against a production build can't use `getByTestId`; prefer role locators anyway ([playwright-best-practices.md](./playwright-best-practices.md) §3).

## From general knowledge (not from the sources read)

- `nuxt build` writes the server to `.output/server/index.mjs`, which is what a plain-Playwright `webServer.command` usually runs. `nuxt preview` is an alternative.
- h3 handlers can also be unit-tested by building an event with h3's test helpers, or by mounting the handler in a throwaway h3 app (the `fetch.spec.ts` example does the latter with `listhen` [16]). How to build mock events differs between h3 v1 and v2, and I didn't check it.
- With `@testing-library/vue`, prefer `findBy*` queries after async work instead of manual `flushPromises`.
- Snapshotting whole `mountSuspended(App)` HTML (as the docs' examples do) makes a brittle change-detector test. Assert on specific text or roles instead. See [identifying-bad-tests.md](./identifying-bad-tests.md).

## Gaps / not confirmed

- **Summaries, not raw pages:** Vitest, VTU, Vue, Pinia, Nitro and Playwright pages were read through a summarising fetch tool. The Nuxt docs and test-utils source were read raw.
- **Nuxt guide lags the library:** the 4.4 `mockNuxtImport` return value, `unmockNuxtImport`, `scoped`, and `removeTestIdAttribute` are documented only in JSDoc and release notes [10][20][21].
- **Nitro version:** the Nitro testing page [36] doesn't state its version. Its applicability to Nuxt 4 (Nitro v2) is doubtful, and to Nuxt 5 unconfirmed. Nitro v2's own docs had no testing page in what I read [38].
- **In-process server-route testing in Nuxt** via the `nitroEnvironment` option is internal and undocumented [9]. I didn't test what it enables.
- **Pinia + `@pinia/nuxt` + `createTestingPinia`:** status is contested (one issue closed, one open, recent comments say it's still broken) [34][35]. I didn't reproduce it.
- **Issues #314, #544, #891, #949** were read by title only [40].
- **`useAsyncData` key sharing across tests** in one file is inferred from the docs [4] and the per-file app model [1], not from a test-utils statement.
- **Vitest 5 migration guide** wasn't read. Only the projects page's "since 5.0" note on `extends` [25] and test-utils' handling of it [9] were checked.
- Vitest Browser Mode was covered only as far as the Nuxt guide goes [1]. Vitest's browser docs weren't read.

## Possible follow-ups

- Write a reference `vitest.config.ts` + `playwright.config.ts` for a Nuxt 4 app in this repo's style (three projects, happy-dom, Pinia reset setup file, `registerEndpoint` cleanup helper) and try it against a real app.
- Reproduce the `createTestingPinia` + `@pinia/nuxt` problem on current versions and decide on a house rule.
- Revisit server-route testing once Nuxt 5 ships Nitro v3, to see whether `serverFetch`-style in-process tests become supported for Nuxt.
- Add Nuxt-specific smells to the `test-smells` skill: whole-app inline snapshots, `spy: true` setupState assertions, missing `await` on `mountSuspended`, `// @vitest-environment nuxt`, state leaks via `useState`.

## Sources

1. [Testing (Nuxt docs, getting-started/testing; raw Markdown from nuxt/nuxt `main` @16a0cfc, identical to `4.x`)](https://nuxt.com/docs/getting-started/testing)
2. [`test/` directory (Nuxt docs)](https://nuxt.com/docs/guide/directory-structure/test)
3. [Test Your Module (Nuxt docs, module author guide)](https://nuxt.com/docs/guide/modules/testing)
4. [useAsyncData (Nuxt docs)](https://nuxt.com/docs/api/composables/use-async-data)
5. [clearNuxtState (Nuxt docs)](https://nuxt.com/docs/api/utils/clear-nuxt-state)
6. [Configuration: Environment Overrides (Nuxt docs)](https://nuxt.com/docs/getting-started/configuration#environment-overrides)
7. [State Management, Usage with Pinia (Nuxt docs)](https://nuxt.com/docs/getting-started/state-management)
8. [nuxt/test-utils README (GitHub)](https://github.com/nuxt/test-utils)
9. [`src/config.ts`: `defineVitestConfig`, `defineVitestProject`, Nuxt loading (nuxt/test-utils)](https://github.com/nuxt/test-utils/blob/main/src/config.ts)
10. [`src/runtime-utils/mock.ts`: `registerEndpoint`, `mockNuxtImport`, `unmockNuxtImport`, `mockComponent` (nuxt/test-utils)](https://github.com/nuxt/test-utils/blob/main/src/runtime-utils/mock.ts)
11. [`src/runtime-utils/mount.ts` and `utils/suspended.ts` (nuxt/test-utils)](https://github.com/nuxt/test-utils/blob/main/src/runtime-utils/mount.ts)
12. [`src/runtime/shared/environment.ts` and `src/environments/vitest/index.ts` (nuxt/test-utils)](https://github.com/nuxt/test-utils/blob/main/src/runtime/shared/environment.ts)
13. [`src/module/plugins/mock.ts`: macro transform (nuxt/test-utils)](https://github.com/nuxt/test-utils/blob/main/src/module/plugins/mock.ts)
14. [`src/e2e/types.ts`: `setup` options (nuxt/test-utils)](https://github.com/nuxt/test-utils/blob/main/src/e2e/types.ts)
15. [`src/playwright.ts`: Playwright fixtures (nuxt/test-utils)](https://github.com/nuxt/test-utils/blob/main/src/playwright.ts)
16. [Examples: `app-vitest`, `app-vitest-co-location`, `app-vitest-full` (`fetch`, `middleware`, `config`, `mount-suspended` specs), `app-playwright`, `nitro-v3`, `nitro-vite-env`, `i18n` (nuxt/test-utils)](https://github.com/nuxt/test-utils/tree/main/examples)
17. [v4.0.0 release notes and migration guide (nuxt/test-utils)](https://github.com/nuxt/test-utils/releases/tag/v4.0.0)
18. [v4.1.0 release (nuxt/test-utils)](https://github.com/nuxt/test-utils/releases/tag/v4.1.0)
19. [v4.2.0 release (nuxt/test-utils)](https://github.com/nuxt/test-utils/releases/tag/v4.2.0)
20. [v4.3.0 release (nuxt/test-utils)](https://github.com/nuxt/test-utils/releases/tag/v4.3.0)
21. [v4.4.0 release (nuxt/test-utils)](https://github.com/nuxt/test-utils/releases/tag/v4.4.0)
22. [v3.19.0–v3.23.0 releases (nuxt/test-utils)](https://github.com/nuxt/test-utils/releases)
23. [`package.json` peer dependencies and engines, v4.4.0 (nuxt/test-utils)](https://github.com/nuxt/test-utils/blob/main/package.json)
24. [Test Environment (vitest.dev, v5.1.2)](https://vitest.dev/guide/environment)
25. [Test Projects (vitest.dev, v5.1.2)](https://vitest.dev/guide/projects)
26. [Vi API: `vi.mock`, `vi.hoisted`, mock reset helpers (vitest.dev)](https://vitest.dev/api/vi)
27. [Improving Performance (vitest.dev, v5.1.2)](https://vitest.dev/guide/improving-performance)
28. [Asynchronous Behavior / Suspense (Vue Test Utils docs)](https://test-utils.vuejs.org/guide/advanced/async-suspense)
29. [Stubs and Shallow Mount (Vue Test Utils docs)](https://test-utils.vuejs.org/guide/advanced/stubs-shallow-mount)
30. [v2.6.0 release (vuejs/test-utils, GitHub)](https://github.com/vuejs/test-utils/releases/tag/v2.6.0)
31. [Testing (Vue.js guide, scaling-up/testing)](https://vuejs.org/guide/scaling-up/testing)
32. [Testing stores (Pinia cookbook, v4 docs)](https://pinia.vuejs.org/cookbook/testing.html)
33. [Nuxt, incl. "Resetting stores in Nuxt tests" (Pinia docs, v4)](https://pinia.vuejs.org/ssr/nuxt.html)
34. [Pinia Nuxt module breaks the `createTestingPinia` helper in tests (vuejs/pinia #2555, open)](https://github.com/vuejs/pinia/issues/2555)
35. [mountSuspended & createTestingPinia (nuxt/test-utils #737, closed 2024, later comments)](https://github.com/nuxt/test-utils/issues/737)
36. [Testing (nitro.build/docs/testing; newer Nitro, version not stated)](https://nitro.build/docs/testing)
37. [Vite integration (nitro.build/docs/vite)](https://nitro.build/docs/vite)
38. [Fetch (Nitro v2 docs, v2.nitro.build/guide/fetch)](https://v2.nitro.build/guide/fetch)
39. [Web server (playwright.dev)](https://playwright.dev/docs/test-webserver)
40. nuxt/test-utils open issues, titles only: [#314 setup slow on rerun](https://github.com/nuxt/test-utils/issues/314), [#544 mocking plugins](https://github.com/nuxt/test-utils/issues/544), [#891 coverage via Nuxt imports](https://github.com/nuxt/test-utils/issues/891), [#949 runtime config in server utils unit tests](https://github.com/nuxt/test-utils/issues/949)
41. npm registry metadata via `npm view` for `nuxt`, `@nuxt/test-utils`, `vitest`, `@vue/test-utils`, `pinia`, `@pinia/testing`, `nitropack`, `@playwright/test`, `happy-dom` (2026-12-01)

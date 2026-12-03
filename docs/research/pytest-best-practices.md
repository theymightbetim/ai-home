# pytest Best Practices

Research date: 2026-12-02

Best practices for Python test suites written with pytest and its main plugins. Almost everything here comes from docs.pytest.org, the pytest-dev/pytest repository (the 9.2.0 tag), the official docs of pytest-xdist, pytest-cov, coverage.py, pytest-asyncio and pytest-mock, the Python `unittest.mock` docs, and the Hypothesis docs. No blogs were used. Points from general knowledge are kept in their own section.

Most docs pages were read through a fetch tool that returns a model-written summary, not the raw page. Where exact wording mattered (CLI flags, ini options, import modes, deprecations), the raw `.rst` sources were read from the pytest repo at tag `9.2.0` [2][4][22]. Version claims were checked against the PyPI JSON API [43] and the changelogs [21][29][33].

For how pytest fits the wider picture, see the companion docs: [Unit Test Best Practices](./unit-test-best-practices.md) (test doubles, behavior vs. implementation), [Integration Test Best Practices](./integration-test-best-practices.md) (real DB vs. fake, test data, flakiness, parallelism) and [Identifying bad tests](./identifying-bad-tests.md). Overlapping topics are cross-linked below rather than repeated.

## Versions

Current releases on PyPI on the research date [43]:

| Package | Version | Released | Requires Python |
|---|---|---|---|
| pytest | **9.2.0** | 2026-10-27 | >=3.10 |
| pytest-xdist | **3.8.0** | 2025-07-01 | >=3.9 |
| pytest-asyncio | **1.5.0** | 2026-11-12 | >=3.10 |
| pytest-cov | **7.1.0** | 2026-03-21 | >=3.9 |
| pytest-mock | **3.17.0** | 2026-10-17 | >=3.10 |
| coverage | 7.18.0 | 2026-11-29 | >=3.11 |
| hypothesis | 6.170.27 | 2026-11-30 | >=3.11 |
| pytest-randomly | 5.1.0 | 2026-11-08 | >=3.11 |

## Recent changes that affect the advice

From the pytest changelog [21] and deprecations page [22] unless noted.

| Version | Change | Why it matters |
|---|---|---|
| pytest 8.0 | `PytestRemovedIn8Warning` became errors; Python 3.7 dropped; parametrize IDs guaranteed unique (can change node IDs) [21] | Pinning CI to node IDs can break on upgrade |
| pytest 8.1.1 | `consider_namespace_packages`; `--import-mode=importlib` tries a normal import first [21] | `importlib` mode became more practical |
| pytest 8.2 | Args from a file with `@file`; `importorskip(exc_type=...)` [21] | |
| pytest 8.4 | Tests returning non-`None` now **fail**; tests containing `yield` now **error**; async tests without a plugin fail; `RaisesGroup`/`RaisesExc`; `raises(check=...)`; `capteesys` fixture; Python 3.8 dropped [21] | `return True` instead of `assert` was a silent no-op; now caught |
| pytest 9.0 | **Native TOML config** (`[tool.pytest]`, `pytest.toml`); **`strict` mode** plus `strict_parametrization_ids`; `strict_xfail`/`strict_config`/`strict_markers` as the new names; subtests built in; Python 3.9 dropped; `PytestRemovedIn9Warning` is an error [21] | Changes the recommended config file shape and the "turn this on" list |
| pytest 9.0 | Marks applied to fixture functions removed (they never did anything); sync test requesting an async fixture removed [22] | Common silent mistakes now surface |
| pytest 9.1 | `importorskip` catches only `ModuleNotFoundError` by default [22]; `--max-warnings`; `approx()` supports `datetime`/`timedelta`; non-Collection `parametrize` values (generators) deprecated; class-scoped fixtures as plain instance methods deprecated [21][22] | A broken install no longer silently skips tests |
| pytest 9.2 | `indirect`, `ids`, `scope` in `parametrize` are **keyword-only**; `strict_markers` also validates `-m` expressions; `approx()` rejects nested containers; `yield_fixture` scheduled for removal; higher-scoped fixtures as instance methods deprecated [21] | Positional `parametrize` args break |
| pytest-asyncio 1.0 | `event_loop` fixture removed; `loop_scope` replaces `scope` on the `asyncio` mark [33] | Old async fixture recipes no longer work |
| pytest-asyncio 1.4 / 1.5 | Overriding `event_loop_policy` deprecated in favour of the `pytest_asyncio_loop_factories` hook; `fixture-scope` value for `asyncio_default_fixture_loop_scope` [33] | |
| pytest-cov 7.0 | Own subprocess support (the `.pth` hack) **removed**; requires coverage >= 7.10.6; use coverage's `patch = subprocess` [29][28] | Subprocess coverage silently disappears unless you configure coverage.py |

## 1. Project layout and import modes

- **Put tests outside the package, and use the `src` layout.** The docs recommend tests outside application code for most projects and "strongly suggest" the `src` layout, particularly with the default `prepend` import mode, because it avoids common pitfalls [1]. Tests inside the package (run with `pytest --pyargs mypkg`) are fine when tests should ship with the code [1].
- **Install the package in editable mode** in a virtualenv (`pip install -e . --group dev`, or `uv sync` then `uv run pytest`) so tests run against your source [1]. Without an editable install, use `pythonpath = ["src"]` in config, or `PYTHONPATH=src` ad hoc [1].
- **Use tox (or similar) for final verification**, since it tests the installed package and catches packaging problems [1]. Don't use `python setup.py test` or `pytest-runner` [1].
- **Import modes** [2]:
  - `prepend` (default): inserts the test file's base directory at the start of `sys.path`. Without `__init__.py` files, test file names must be unique. With them, the repo root ends up on `sys.path`, which can shadow the installed package [1][2].
  - `append`: same logic, but appends to `sys.path`, so an installed package wins [2].
  - `importlib`: doesn't touch `sys.path`, and test module names needn't be unique [2]. The Good Integration Practices page recommends it for new projects [1].
  - **Catch with `importlib`:** test modules can't import each other, and helper modules in `tests/` (e.g. `tests.helpers`) aren't importable. The docs suggest putting such helpers in the application package (e.g. `app.testing.helpers`) and fixtures in `conftest.py` [2].
  - pytest no longer plans to make `importlib` the default; `prepend` stays the default indefinitely because `importlib` has its own drawbacks [2].
- `python -m pytest` differs from `pytest` only in adding the current directory to `sys.path` [20].
- The docs point to `flake8-pytest-style` for linting test code; it isn't an official pytest project [1].

## 2. Configuration

- **Pick one config file.** pytest checks, in order: `pytest.toml`/`.pytest.toml`, `pytest.ini`/`.pytest.ini`, `pyproject.toml`, `tox.ini`, `setup.cfg`. The first match wins and options are never merged [3]. Since 9.0, multiple config files produce a warning [21]. `setup.cfg` is not recommended [3].
- **Native TOML (9.0+) vs. INI-style TOML** [3][21]:
  - `[tool.pytest]` in `pyproject.toml` (or `[pytest]` in `pytest.toml`) uses real TOML types: lists for `addopts`, booleans, and so on.
  - `[tool.pytest.ini_options]` (6.0+) is still supported, with INI-style string values. The two tables can't be used together.
  - Use `ini_options` only if you need pytest older than 9.0 to read the config.
- **`addopts`** adds default CLI options. `--rootdir` can't go in it [3].
- **Rootdir** comes from the location of the config file (or `-c`), and sets node IDs and the `.pytest_cache` location. It doesn't change `sys.path` [3].
- Other options worth knowing [4]: `testpaths` (where collection starts), `minversion`, `required_plugins` (error if a plugin or version range is missing), `empty_parameter_set_mark` (`skip` by default; `fail_at_collect` is the strict option).
- 9.2 tightened validation: `-c` errors on a missing path, and registered options such as `junit_family` validate their values [21].

A config consistent with the sources above:

```toml
# pyproject.toml (pytest >= 9.0)
[tool.pytest]
minversion = "9.0"
testpaths = ["tests"]
addopts = ["-ra", "--import-mode=importlib"]
strict = true
filterwarnings = ["error"]
markers = [
    "slow: long-running test",
]
```

Each line is sourced: `-ra` [3][19], `importlib` [1], `strict` [1][4], `filterwarnings = error` [16], `markers` [9]. The combination itself is my synthesis.

## 3. Fixture design

### Scope choice
- Scopes are `function` (default), `class`, `module`, `package`, `session` [5]. A fixture may depend on a broader-scoped fixture but not a narrower one [5].
- The docs' example of a wider scope is an expensive resource (an SMTP connection at `module` scope) [5]. Reading the examples together, the pattern is: default to `function` for isolation and widen only for expensive, read-only setup (my inference; the page doesn't state it as a rule).
- `scope` can be a callable, e.g. to pick `session` scope only when a `--keep-containers` flag is passed [5].
- **Class-scoped and higher fixtures defined as instance methods are deprecated** (9.1, 9.2): attributes set on `self` aren't visible to tests because each test gets a new instance. Use `@classmethod` [22][21].

### Autouse
- An `autouse=True` fixture applies to every test in its scope without being requested [5]. That makes the dependency invisible at the test site. The docs' own uses are narrow: a class-scoped "act" step [5], and a `conftest.py` fixture that blocks network calls via `monkeypatch` [11].
- Advice from these examples: keep autouse for cross-cutting safety nets (blocking the network, resetting global state), and request everything else explicitly (my synthesis).

### Yield teardown
- Code after `yield` is teardown, and fixtures tear down in reverse setup order [5].
- If a fixture raises before `yield`, its teardown doesn't run, but fixtures that already finished are still torn down [5].
- **One state-changing action per fixture**, each with its own teardown. If one fixture does several things and fails halfway, earlier actions may never be undone [5].
- `request.addfinalizer` is the lower-level alternative; register it only after the state change succeeds [5].
- pytest doesn't handle `SIGTERM`/`SIGQUIT` specially, so fixtures managing external resources can leak if the run is killed [6].
- Calling `request.getfixturevalue()` for a new fixture during teardown is deprecated (9.1) and will error in pytest 10. Request it before `yield` [22].

### Factories as fixtures
Return a function when a test needs several objects, and track what was created so teardown can clean up [5]:

```python
@pytest.fixture
def make_customer():
    created = []
    def _make(name):
        rec = models.Customer(name=name)
        created.append(rec)
        return rec
    yield _make
    for rec in created:
        rec.destroy()
```

### Overriding and conftest.py
- Fixtures in a `conftest.py` are visible to tests in that directory and below, with no import [5].
- A fixture can be overridden in a subdirectory's `conftest.py`, in a test module, or by `@pytest.mark.parametrize` with the same name. The override can request the original by name [5]. Since 9.1, override precedence is based on visibility in the collection tree [21].
- **Don't import fixtures into test modules.** Load shared fixture modules with `pytest_plugins = "mylibrary.fixtures"` in the top-level `conftest.py` [5].
- `@pytest.mark.usefixtures` is for fixtures whose value a test doesn't need. Marks on fixture functions never did anything and were removed in 9.0 [5][22].
- **Avoiding sprawl:** the fixtures explanation recommends removing unnecessary dependencies between fixtures, because an error in any fixture turns the test into an error and hides the real problem [6]. The docs don't give guidance on conftest size or organization beyond directory scoping (see Gaps).
- List what's available with `pytest --fixtures` and `--fixtures-per-test` [4].

## 4. Parametrization

- `@pytest.mark.parametrize("a,b", [...])` runs a test once per tuple. Stacked decorators give the cartesian product [7].
- **Mark single cases** with `pytest.param(..., marks=pytest.mark.xfail(reason=...))` instead of skipping the whole test [7][10].
- **IDs**: pass `ids=[...]`, an `ids=` callable, or `pytest.param(..., id="...")`. Check them with `--collect-only` and select them with `-k` [8].
- **`strict_parametrization_ids`** (9.0) errors on duplicate IDs instead of silently suffixing `0`, `1`, ... [4].
- **Indirect parametrization** sends values to a fixture of the same name (`request.param`), so expensive objects are built at run time, not at collection. `indirect=["x"]` applies it to some arguments only [8].
- **Use lists or tuples, not generators.** Generators get exhausted and tests are silently skipped; this is deprecated in 9.1 [22]. pytest-xdist also needs the same order and count of tests on every worker, so don't parametrize from sets [25].
- Parameter values aren't copied, so a test that mutates a list or dict affects later cases [7].
- 9.2: `indirect`, `ids` and `scope` must be passed by keyword [21].
- `pytest_generate_tests` builds parameters dynamically (e.g. from a CLI option) [7].
- Subtests (`subtests.test(...)`, 9.0) are a built-in alternative when cases are only known at run time [21]. The subtests how-to page was not read.

## 5. Markers and strictness

- **Register every custom marker** in config so typos are caught; `pytest --markers` lists them [9].
- **Turn strictness on.** The Good Integration Practices page recommends it where possible [1]. `strict = true` (9.0+) enables [4]:
  - `strict_config`: warnings while parsing the pytest config become errors.
  - `strict_markers`: unknown markers are errors, including names in `-m` expressions (9.2).
  - `strict_parametrization_ids`: duplicate IDs are errors.
  - `strict_xfail`: an unexpected pass (XPASS) fails the suite.
- **Pin pytest if you use `strict`.** Future strictness options are switched on automatically, so the reference advises using it only with a pinned or locked pytest, or if you want new checks as they arrive [4]. The alternative is to list the four options individually [1].
- **Skip vs. xfail** [10]:
  - `skip`/`skipif` for tests that can't run here (platform, missing dependency). Prefer boolean conditions; string conditions are kept mainly for backward compatibility.
  - `xfail` for known bugs. Add `raises=` so only the expected exception counts, and `run=False` for tests that crash the interpreter.
  - With strict xfail, a fixed bug shows up as a failure, so the stale marker gets removed.
- `pytest.importorskip("mod")` now skips only on `ModuleNotFoundError` (9.1), so a broken install fails loudly [22].
- **Warnings as errors.** `filterwarnings = ["error", ...]` turns warnings into failures, with targeted `ignore` lines; the last matching filter wins [16]. `--max-warnings=N` (9.1) lets you ratchet a warning count down [16][21]. The docs discourage `--disable-warnings` and `-p no:warnings` [16].

## 6. Mocking: monkeypatch vs. mock

General guidance on doubles is in [Unit Test Best Practices §3](./unit-test-best-practices.md) and [Integration Test Best Practices §3](./integration-test-best-practices.md) (managed vs. unmanaged dependencies). This section covers only the pytest mechanics.

- **`monkeypatch`** sets or deletes attributes, dict items and environment variables, prepends to `sys.path`, or changes directory, and undoes everything after the test [11]. `monkeypatch.context()` limits a patch to a `with` block [11].
- **`pytest-mock`'s `mocker`** wraps `unittest.mock.patch` (`patch`, `patch.object`, `patch.dict`, `spy`, `stub`, `resetall`) and undoes patches automatically, at whichever scope fixture you use (`mocker`, `class_mocker`, `module_mocker`, `package_mocker`, `session_mocker`) [35].
  - Don't use `mocker.patch` as a context manager or decorator; the plugin warns. Use `mocker.patch.context_manager` if you really mean it [35].
  - `mocker.spy` wraps the real function and records calls, return values and exceptions; it works on async functions too [35].
  - For async stubs, assert with `assert_awaited*`, not `called`/`call_count` [35].
- **Which to use** (my synthesis): `monkeypatch` when you just need to replace a value, function or env var; `mocker` when you need call recording, spies or autospec. The pytest docs don't compare the two.
- **Patch where the name is looked up.** If `b.py` does `from a import SomeClass`, patch `b.SomeClass`, not `a.SomeClass` [36]. The monkeypatch page says the same for `from os import getcwd` [11]. pytest-mock points here when a patch seems to have no effect [35].
- **Autospec.** A plain `Mock` accepts any attribute or call, so tests keep passing after a refactor renames a method [36]. `patch(..., autospec=True)` or `create_autospec()` copies signatures recursively, so a wrong call raises `TypeError` [36]. Limits [36]:
  - Instance attributes created in `__init__` don't exist on the class, so autospec can't see them. Declare them as class attributes, or set them on the mock.
  - Members defaulting to `None` become plain mocks.
  - Autospec introspects the spec, so properties with side effects can cause trouble.
  - `spec_set=True` also blocks setting attributes that don't exist.
- `Mock` raises on attributes starting with `assert`/`assret`/`asert` and similar, so misspelled assertion methods fail instead of passing silently [36]. `seal()` stops a mock from auto-creating new attributes [36].
- **Prefer injecting dependencies to patching them** in code you control [11]. Don't patch builtins such as `open`, or stdlib objects pytest itself uses, as this can break pytest [11]. The Python docs add that mocks don't check how units are wired together, so integration tests are still needed [36].

## 7. Temporary files, environment and output

- **`tmp_path`** gives each test its own `pathlib.Path` directory; **`tmp_path_factory`** (session scope) is for shared expensive data [12].
- `tmpdir`/`tmpdir_factory` are legacy (`py.path`). Find remaining uses with `-p no:legacypath` [12].
- Retention: the last 3 runs are kept by default. `tmp_path_retention_policy` is `all`, `failed` or `none` [12][4].
- `--basetemp` is wiped before each run, so point it only at a directory pytest owns [12].
- **Environment variables:** `monkeypatch.setenv`/`delenv` revert after the test; test both the "set" and "unset" cases [11].
- **Isolating home and cwd:** patch `Path.home` and use `monkeypatch.chdir(tmp_path)` so tests don't touch the real user's files [11].
- **Captured output** [13]:
  - `capsys` captures Python-level stdout/stderr. `capfd` captures at the file-descriptor level, including subprocesses and C extensions. Binary variants exist.
  - `readouterr()` snapshots what has been captured so far.
  - `capteesys` (8.4) captures and also passes output through [21].
  - stdin is a null object, so code must not wait for input.
- **Logs (`caplog`)** [14]:
  - Assert on `caplog.record_tuples` (logger, level, message) for exact checks.
  - Use `caplog.set_level()` or `with caplog.at_level(...)` when the test needs a lower level than the global `log_level`.
  - Don't let code under test replace the root logger's handlers (e.g. `dictConfig` on root), as that removes the `caplog` handler.

## 8. Assertions, `raises`, `warns`, `approx`

- Use plain `assert`; pytest rewrites it to show intermediate values [15]. Rewriting only applies to collected test modules. For helper modules with asserts, call `pytest.register_assert_rewrite("pkg.helpers")` before importing them, e.g. in the root `conftest.py` [15].
- Since 8.4, a test that returns a non-`None` value fails [21], which catches `return x == y` written instead of `assert`.
- **`pytest.raises`**:
  - Use `match=` for the message. It's a `re.search`, also checks `__notes__`, and escaping matters; `|` is treated as regex since 9.1 [15][21].
  - Subclasses match, so check `excinfo.type is X` if you need the exact type [15].
  - Keep only the raising call inside the block (inferred from the docs' examples [15]).
  - `check=` (8.4) runs a custom predicate on the exception [21].
  - For exception groups, use `pytest.RaisesGroup`/`pytest.RaisesExc`. `excinfo.group_contains()` can't prove no other exceptions occurred [15].
- **`pytest.warns(Category, match=...)`** asserts a warning; `pytest.deprecated_call()` covers deprecation warnings; `recwarn` records them all [16].
- **`pytest.approx`** for floats; the flaky-tests page names exact float or timing comparisons as a flakiness source [15][17]. Since 9.1 it handles `datetime`/`timedelta` (an explicit tolerance is required), and since 9.2 it rejects nested containers [21].
- Use `pytest.raises` for exceptions your code raises deliberately, and `xfail(raises=...)` for known bugs [15].

## 9. Async testing (pytest-asyncio)

- pytest itself doesn't run `async def` tests. Since 8.4 they fail when no async plugin is installed, and since 9.0 a sync test requesting an async fixture is an error [21][22].
- **Modes** [31][32]:
  - `strict` (default) handles only tests marked `@pytest.mark.asyncio` and fixtures decorated with `@pytest_asyncio.fixture`. Use it if you mix async libraries (asyncio and trio) or other async plugins.
  - `auto` treats every async test and fixture as asyncio. The concepts page calls it the recommended default when asyncio is your only async library.
- **Loop scope** [31][32]:
  - By default each test gets its own loop (function scope), which isolates tests.
  - `@pytest.mark.asyncio(loop_scope="module")` shares a loop with a wider collector. Keep neighbouring tests on the same loop scope.
  - `asyncio_default_test_loop_scope` (default `function`) and `asyncio_default_fixture_loop_scope` set the defaults. The docs say the fixture default will become `function` when unset in future versions; set it explicitly. 1.5 adds `fixture-scope`, which makes each async fixture's loop match its own `scope` [32][33].
- **Migrating from 0.2x** [34][33]:
  - Remove overrides of the `event_loop` fixture (removed in 1.0).
  - On fixtures, use `@pytest_asyncio.fixture(loop_scope="...", scope="...")` with matching values.
  - Change `asyncio(scope=...)` to `asyncio(loop_scope=...)`.
  - For custom loops, use the `pytest_asyncio_loop_factories` hook (1.4) instead of overriding `event_loop_policy`.
- Async tests run one at a time, by design, to avoid cross-test interference [31]. `--asyncio-debug` turns on asyncio debug mode [33].

```toml
[tool.pytest]
asyncio_mode = "auto"
asyncio_default_fixture_loop_scope = "function"
```

## 10. Parallelism and test isolation (pytest-xdist)

- `-n auto` starts one worker per physical core, `-n logical` one per logical core (needs `psutil`), and `-n 0` turns xdist off [23].
- **`--dist` modes** [23]:
  - `load` (default): any test to any free worker, with no order guarantee.
  - `loadscope`: groups by module, or by class for methods.
  - `loadfile`: groups by file.
  - `loadgroup`: groups tests sharing `@pytest.mark.xdist_group(name=...)`.
  - `worksteal`: like `load`, but rebalances when test durations are uneven.
  - `no`: plain sequential pytest.
  Grouping modes only guarantee tests in a group share a worker. Don't rely on order in any mode.
- **Session fixtures run once per worker**, not once per run. To do work once, use a `FileLock` in `tmp_path_factory.getbasetemp().parent` [24]. For per-worker resources (one DB or account per worker), use the `worker_id` fixture or `PYTEST_XDIST_WORKER`; `testrun_uid` identifies the whole run [24].
- xdist gives each worker its own `basetemp`, all under one per-run directory [12].
- **Limitations** [25]:
  - Every worker must collect the same tests in the same order.
  - `-s` output doesn't come back from workers.
  - `--pdb` doesn't work. Reproduce the failure without `-n`, then debug.
- **Isolation**: tests that change global state generally can't run in parallel, and failures only under xdist often mean order dependence [17]. Database strategies for parallel runs (per-worker DBs, rolled-back transactions) are in [Integration Test Best Practices §5 and §8](./integration-test-best-practices.md).

## 11. Coverage (pytest-cov / coverage.py)

- **Keep settings in coverage.py's own config** (`[tool.coverage.*]` in `pyproject.toml` or `.coveragerc`) and keep CLI flags short [27]. Note that pytest-cov overrides coverage's `parallel` setting, `--cov=SRC` overrides `source`, and `--cov-branch` overrides `branch` [27]. With several sources, list them in config and pass a bare `--cov=` [27].
- If `--cov` is the last item in `addopts`, write `--cov=` so it doesn't swallow the next argument [27].
- Useful flags [27]:
  - `--cov-report=term-missing`, `xml`, `html`, `json`, `lcov` or `markdown` (6.3+) [29].
  - `--cov-fail-under=N`, which since 7.1 computes the total the same way regardless of report settings [29].
  - `--cov-branch` for branch coverage.
  - `--cov-context=test` to record which test covered each line.
  - `--no-cov` when using a debugger.
- **Under xdist**, `pytest --cov=myproj -n auto` reports combined coverage across workers with no extra steps [26].
- **Subprocesses** (pytest-cov 7.0+) need coverage's own patch. It also sets `parallel = true` [28][30]:

  ```toml
  [tool.coverage.run]
  patch = ["subprocess"]
  ```

  coverage.py 7.10 added `patch` values `subprocess`, `_exit`, `execv` and `fork` [30].
- Other coverage.py settings [30]:
  - `branch = true` is off by default. The config page's examples enable it but don't explicitly recommend it.
  - `relative_files = true` lets you measure on one machine and report on another; `source` must be set in the config file.
  - Prefer `exclude_also` (7.2+) over `exclude_lines`, which replaces the defaults, including `pragma: no cover`.
  - `[paths]` maps equivalent paths when combining data from different machines.
- Coverage is not a quality measure on its own; see [Unit Test Best Practices §5](./unit-test-best-practices.md) and mutation testing in [Identifying bad tests](./identifying-bad-tests.md).

## 12. Flakiness and order dependence

General causes, retries and quarantine are covered in [Integration Test Best Practices §7](./integration-test-best-practices.md) and [Identifying bad tests](./identifying-bad-tests.md). pytest-specific points from the docs' flaky-tests page [17]:

- **Root causes it names:** uncontrolled system state, order dependence (exposed by xdist or random ordering), overly strict assertions (use `approx`), and threads.
- **Threads:** pytest is single-threaded. Wait for threads a test spawns before it ends, and don't call `pytest.raises`/`pytest.warns` from multiple threads, as they aren't thread-safe.
- **`xfail(strict=False)` as a temporary manual quarantine** only; the page calls it rather dangerous to use permanently.
- **`PYTEST_CURRENT_TEST`** shows which test is running, to find a hang.
- **Delete or rewrite** a flaky test that other tests already cover, or move it to a lower level.
- **Plugins the page lists:**
  - Re-running: pytest-rerunfailures, pytest-replay, pytest-flakefinder.
  - Random order: pytest-randomly, pytest-random-order.
  - Classifying failures: pytest-flakefighters.

  These plugins weren't evaluated here.
- **pytest-randomly** (from its own README, the plugin's official docs [42]):
  - Shuffles modules, then classes, then functions.
  - Reseeds `random` (and Faker, factory_boy, NumPy's legacy RNG and others) before each test.
  - Prints the seed. Rerun an order with `--randomly-seed=<n>` or `--randomly-seed=last`, or disable it with `-p no:randomly`.
  - Works with xdist.
- `--sw` (stepwise) and `--lf` help bisect a failure that appears only after a certain test ran [18] (applying them to order bugs is my suggestion).

## 13. Property-based testing (Hypothesis)

- Write `@given(strategy)` tests that state properties over generated inputs. Pin inputs that must always be checked with `@example(...)`; explicit examples always run and aren't shrunk [38].
- **Settings profiles** [37][39]:
  - Register with `settings.register_profile("name", ...)` in `conftest.py`.
  - Select with `--hypothesis-profile=name` or `settings.load_profile(os.getenv("HYPOTHESIS_PROFILE", "default"))`.
  - A built-in **`ci` profile loads automatically when the `CI` env var is set**. It sets `derandomize=True`, `deadline=None`, `database=None` and `print_blob=True`, and suppresses the `too_slow` health check [39].
- **Determinism vs. exploration:** `derandomize` seeds from the test function, so each commit re-tests the same cases. The API reference suggests deterministic runs per commit and randomized runs elsewhere, e.g. nightly [39].
- **`deadline`** defaults to 200 ms per example locally and `None` on CI [39].
- **Function-scoped pytest fixtures run once per test, not once per generated example.** The `function_scoped_fixture` health check warns about this. Reset state inside the test, and suppress the check only if the fixture needs no reset [39].
- **Replaying failures** [38]:
  - Failing inputs are saved in `.hypothesis/` and retried first on the next run.
  - The docs say not to rely on that database for correctness, because upgrades and source edits invalidate it.
  - To share failures, use a networked database such as `RedisExampleDatabase` or `GitHubArtifactDatabase`.
  - On failure CI prints a `@reproduce_failure(...)` blob. Use it temporarily, then replace it with an `@example`.
  - `--hypothesis-seed=<int>` reproduces a run by seed [40].
- **Flaky Hypothesis tests** (`FlakyFailure`) come from state leaking between examples or unmanaged randomness. Use `register_random()` for custom PRNGs [41].
- The pytest plugin adds `@pytest.mark.hypothesis` to every Hypothesis test and offers `--hypothesis-show-statistics` [40].

## 14. CLI flags for daily use and CI

From the reference [4], cache [18], output [19] and usage [20] pages.

| Flag | Use |
|---|---|
| `-x` / `--maxfail=N` | Stop at the first failure, or after N |
| `--lf` | Rerun only last run's failures (`--lfnf=none` to run nothing if none failed) |
| `--ff` | Run last failures first, then the rest. May reorder tests and repeat fixture setup [4] |
| `--nf` | New test files first |
| `--sw` / `--sw-skip` | Stepwise: stop at a failure, resume there next run |
| `-k EXPR` | Select by name/keyword expression (case-insensitive) |
| `-m EXPR` | Select by marker; validated under `strict_markers` since 9.2 [4] |
| `path::Class::test[param]` | Run one node ID |
| `--durations=N` (`--durations-min`) | Show the N slowest setup/call durations (`0` for all; default minimum 0.005 s) |
| `-ra` | Short summary of everything except passes (skips, xfails, errors); default is `fE` |
| `-l` / `--showlocals`, `--tb=short` | More or less traceback detail |
| `--pdb`, `--trace` | Debugger on failure, or at the start of each test (not under xdist [25]) |
| `--co` / `--collect-only -q` | See what would run, including parametrize IDs |
| `--fixtures`, `--markers` | List available fixtures and markers |
| `@args.txt` | Read arguments from a file (8.2+) |
| `--junit-xml=PATH` | JUnit XML for CI. `junit_family` defaults to `xunit2`; `junit_duration_report = "call"` excludes setup/teardown time [4][19] |
| `--cache-clear` | Start with an empty cache (the cache page suggests it for reproducible CI) [18] |
| `-p no:NAME` | Disable a plugin (e.g. `no:randomly`, `no:cacheprovider`) |
| `--max-warnings=N` | Fail (exit code 6) if warnings exceed N (9.1+) [16] |

A CI invocation assembled from the above (my synthesis): `pytest -ra --strict -n auto --cov --cov-report=xml --junit-xml=report.xml --durations=20`.

## From general knowledge (not from the sources read)
- Keep `conftest.py` files close to the tests that use their fixtures; a single giant root `conftest.py` is the usual source of "fixture sprawl" and hidden coupling.
- Prefer small, explicit factory fixtures (or a library such as factory_boy) over deeply chained fixtures; long fixture chains are hard to read from the test.
- Pin pytest and plugins in a lock file, especially with `strict = true`, and upgrade them deliberately.
- Put `.hypothesis/` and `.pytest_cache/` in `.gitignore`. The Hypothesis page read doesn't say whether to commit `.hypothesis/`.
- Mark slow or integration tests (e.g. `slow`, `integration`) and run `-m "not slow"` locally, with the full suite in CI.
- `pytest-timeout` is commonly used to turn hangs into failures in CI; not researched here.

## Gaps / not confirmed
- **Fetch-tool summaries.** Most docs pages were read through a tool that returns a summary, not the raw text. CLI flags, ini options, import modes and deprecations were checked against the raw `.rst` at the `9.2.0` tag [2][4][22], but other details are only as good as those summaries.
- **pytest changelog**: only the first ~200k of ~658k characters were read. That covers 8.0 to 9.2. Earlier versions weren't needed.
- **pytest API reference HTML** was too long to read in full via the fetch tool; the raw `reference.rst` was used instead [4].
- **Fixtures explanation page** [6] says nothing about conftest organization or sprawl, so the sprawl advice here is limited to the dependency point plus general knowledge.
- **pytest-asyncio how-to index** returned only its header. The individual how-tos (session-scoped loops for all tests, xdist use) were not read beyond the migration guide [34].
- **Hypothesis** landing page gave no guidance. The stateful-testing, health-check how-to and example-database pages were not read. Whether to commit `.hypothesis/` is unconfirmed.
- **pytest-cov xdist page** [26] shows only the CLI; it doesn't discuss config or edge cases (e.g. `--dist each`).
- **pytest-mock** usage page doesn't cover autospec details or `mock_use_standalone_module`; autospec guidance comes from the Python docs [36].
- **`caplog` with non-propagating loggers** (`propagate = False`) is not covered by the logging page. It's likely such loggers aren't captured, but unconfirmed.
- **Subtests** (9.0) are only known from the changelog; the subtests how-to page wasn't read.
- **Exit codes** page not read.
- **pytest-xdist changelog** not read; 3.8.0 (July 2025) is still the latest on PyPI.
- Not evaluated: pytest-rerunfailures, pytest-replay, pytest-flakefinder, pytest-timeout.

## Possible follow-ups
- Read the pytest-asyncio how-tos for running all tests in one session loop and for use with xdist.
- Hypothesis stateful testing and the health-checks how-to; decide on a `.hypothesis/` policy for CI.
- A per-worker database recipe for xdist (testrun_uid / worker_id + Testcontainers), joined up with [Integration §4–§5](./integration-test-best-practices.md).
- Evaluate pytest-rerunfailures vs. pytest-randomly for a CI flakiness workflow.
- Turn §2, §5 and §14 into a starter `pyproject.toml` and CI command for this repo's Python projects, and feed the checklist into the `tdd` and `test-smells` skills.

## Sources
1. [Good Integration Practices (docs.pytest.org)](https://docs.pytest.org/en/stable/explanation/goodpractices.html)
2. [pytest import mechanisms and sys.path/PYTHONPATH (pytest-dev/pytest, `doc/en/explanation/pythonpath.rst` at 9.2.0)](https://github.com/pytest-dev/pytest/blob/9.2.0/doc/en/explanation/pythonpath.rst)
3. [Configuration (docs.pytest.org)](https://docs.pytest.org/en/stable/reference/customize.html)
4. [API reference: CLI flags and configuration options (pytest-dev/pytest, `doc/en/reference/reference.rst` at 9.2.0)](https://github.com/pytest-dev/pytest/blob/9.2.0/doc/en/reference/reference.rst)
5. [How to use fixtures (docs.pytest.org)](https://docs.pytest.org/en/stable/how-to/fixtures.html)
6. [About fixtures (docs.pytest.org)](https://docs.pytest.org/en/stable/explanation/fixtures.html)
7. [How to parametrize fixtures and test functions (docs.pytest.org)](https://docs.pytest.org/en/stable/how-to/parametrize.html)
8. [Parametrizing tests, examples (docs.pytest.org)](https://docs.pytest.org/en/stable/example/parametrize.html)
9. [How to mark test functions with attributes (docs.pytest.org)](https://docs.pytest.org/en/stable/how-to/mark.html)
10. [How to use skip and xfail (docs.pytest.org)](https://docs.pytest.org/en/stable/how-to/skipping.html)
11. [How to monkeypatch/mock modules and environments (docs.pytest.org)](https://docs.pytest.org/en/stable/how-to/monkeypatch.html)
12. [How to use temporary directories and files in tests (docs.pytest.org)](https://docs.pytest.org/en/stable/how-to/tmp_path.html)
13. [How to capture stdout/stderr output (docs.pytest.org)](https://docs.pytest.org/en/stable/how-to/capture-stdout-stderr.html)
14. [How to manage logging (docs.pytest.org)](https://docs.pytest.org/en/stable/how-to/logging.html)
15. [How to write and report assertions in tests (docs.pytest.org)](https://docs.pytest.org/en/stable/how-to/assert.html)
16. [How to capture warnings (docs.pytest.org)](https://docs.pytest.org/en/stable/how-to/capture-warnings.html)
17. [Flaky tests (docs.pytest.org)](https://docs.pytest.org/en/stable/explanation/flaky.html)
18. [How to re-run failed tests and maintain state between test runs (docs.pytest.org)](https://docs.pytest.org/en/stable/how-to/cache.html)
19. [Managing pytest's output (docs.pytest.org)](https://docs.pytest.org/en/stable/how-to/output.html)
20. [How to invoke pytest (docs.pytest.org)](https://docs.pytest.org/en/stable/how-to/usage.html)
21. [Changelog (docs.pytest.org; 8.0–9.2 read)](https://docs.pytest.org/en/stable/changelog.html)
22. [Deprecations and Removals (pytest-dev/pytest, `doc/en/deprecations.rst` at 9.2.0)](https://github.com/pytest-dev/pytest/blob/9.2.0/doc/en/deprecations.rst)
23. [pytest-xdist: Running tests across processes / distribution modes](https://pytest-xdist.readthedocs.io/en/stable/distribution.html)
24. [pytest-xdist: How-tos](https://pytest-xdist.readthedocs.io/en/stable/how-to.html)
25. [pytest-xdist: Known limitations](https://pytest-xdist.readthedocs.io/en/stable/known-limitations.html)
26. [pytest-cov: Distributed testing (xdist)](https://pytest-cov.readthedocs.io/en/latest/xdist.html)
27. [pytest-cov: Configuration](https://pytest-cov.readthedocs.io/en/latest/config.html)
28. [pytest-cov: Subprocess support](https://pytest-cov.readthedocs.io/en/latest/subprocess-support.html)
29. [pytest-cov: Changelog](https://pytest-cov.readthedocs.io/en/latest/changelog.html)
30. [coverage.py: Configuration reference](https://coverage.readthedocs.io/en/latest/config.html)
31. [pytest-asyncio: Concepts](https://pytest-asyncio.readthedocs.io/en/stable/concepts.html)
32. [pytest-asyncio: Configuration reference](https://pytest-asyncio.readthedocs.io/en/stable/reference/configuration.html)
33. [pytest-asyncio: Changelog](https://pytest-asyncio.readthedocs.io/en/stable/reference/changelog.html)
34. [pytest-asyncio: Migrate from 0.23 to 1.0](https://pytest-asyncio.readthedocs.io/en/stable/how-to-guides/migrate_from_0_23.html)
35. [pytest-mock: Usage](https://pytest-mock.readthedocs.io/en/latest/usage.html)
36. [unittest.mock (docs.python.org): "Where to patch", Autospeccing, `seal()`](https://docs.python.org/3/library/unittest.mock.html)
37. [Hypothesis: Configuring test settings](https://hypothesis.readthedocs.io/en/latest/tutorial/settings.html)
38. [Hypothesis: Replaying failed tests](https://hypothesis.readthedocs.io/en/latest/tutorial/replaying-failures.html)
39. [Hypothesis: API reference (settings, health checks, `ci` profile)](https://hypothesis.readthedocs.io/en/latest/reference/api.html)
40. [Hypothesis: Integrations reference (pytest plugin)](https://hypothesis.readthedocs.io/en/latest/reference/integrations.html)
41. [Hypothesis: Flaky failures](https://hypothesis.readthedocs.io/en/latest/tutorial/flaky.html)
42. [pytest-randomly README (pytest-dev/pytest-randomly, GitHub)](https://github.com/pytest-dev/pytest-randomly)
43. PyPI JSON API (`https://pypi.org/pypi/<package>/json`) for pytest, pytest-xdist, pytest-asyncio, pytest-cov, pytest-mock, coverage, hypothesis and pytest-randomly, queried 2026-12-02

# embeddedos-org: error handling

- Status: Proposed
- Last verified against: master at 01ec5a5
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Error model and codes

The repository has no runtime service, so its error model is the exit code
and the printed verdict of each check. The browser scripts have no error
channel; the one guarded call is the `localStorage` access in
[js/search.js](../../js/search.js) (`getRecent` returns `[]` and
`saveRecent` ignores the failure when storage is unavailable).

| Check | Pass | Fail | Source |
| --- | --- | --- | --- |
| Canon check | exit 0, prints `OK: no canonical-list violations.` | exit 1, prints `FOUND n forbidden reference(s)` with `path:line -> reason`, then `FAIL — please fix ...` | [scripts/check-product-canon.py](../../scripts/check-product-canon.py) `main()` |
| Python suites (README runner) | exit 0 when every category has 0 failures and 0 errors; prints `RESULT: ALL TESTS PASSED ✓` | exit 1; prints `FAILURE DETAILS` lines containing `FAIL:`, `ERROR:` or `AssertionError` | [tests/run_all_tests.py](../../tests/run_all_tests.py) `main()` |
| Python suites (README runner), load error | not applicable | a module that fails to load counts as one failure with `load_error` set | `run_category()` `except Exception` branch |
| Python suites (CI runner) | exit 0 when all four `unittest discover` calls return 0 | exit 1; prints `SOME TEST SUITES FAILED` | [run_all_tests.py](../../run_all_tests.py) |
| CI test job | always success | never fails on test results | [ci.yml](../../.github/workflows/ci.yml) |
| Governance tests | `OK` | `FAILED (failures=n)`; `FAILED (errors=1)` when PyYAML is missing | [tests/governance/test_community_governance.py](../../tests/governance/test_community_governance.py) |
| Playwright specs | `npx playwright test` exit 0 | non-zero; on CI `forbidOnly` fails a run that contains `test.only` | [playwright.config.js](../../playwright.config.js) |
| HTML validation | always exit 0 (`\|\| true`) | never fails | [package.json](../../package.json) `lint:html` |
| Markdown lint and lychee | tool exit 0 | tool exit non-zero; lychee `fail: true` | [lint-readme.yml](../../.github/workflows/lint-readme.yml) |
| Weekly crawl | linkinator exit 0 | broken links fail the step | [health-check.yml](../../.github/workflows/health-check.yml) |
| Release-branch sync | ref updated or created | `set -euo pipefail` fails the step on any `gh api` error | [sync-release-branch.yml](../../.github/workflows/sync-release-branch.yml) |

## Timeouts and retries

- Weekly crawl: `--timeout 10000` on both steps and, for the live site,
  `--retry` with `--retry-errors-count 2`
  ([health-check.yml](../../.github/workflows/health-check.yml)).
- Playwright: `retries: process.env.CI ? 2 : 0`, `trace: 'on-first-retry'`,
  `screenshot: 'only-on-failure'`, `webServer.timeout: 60_000`
  ([playwright.config.js](../../playwright.config.js)).
- Python simulation scripts: `page.goto(..., timeout=10000)`
  ([tests/simulation/test_mobile_full_simulation.py](../../tests/simulation/test_mobile_full_simulation.py)
  line 109).
- `npm run check:links`: `--timeout 10000`
  ([package.json](../../package.json)).
- Python `unittest` suites and both runners set no timeouts.
- Concurrency: `linked-issue.yml` cancels a superseded run for the same
  pull request (`cancel-in-progress: true`), so an older verdict cannot
  overwrite a newer one (comment in the file); `sync-release-branch.yml`
  serialises tag runs (`cancel-in-progress: false`).

## Pass, fail and not run

ADR-208 requires that a timeout or a stub is never a pass, and that a check
reports its real result. At this commit:

- The `ci.yml` step ends with `|| echo "Tests configured"` and discards
  stderr, so the job passes even when tests fail. Issue #29 records a
  reviewer re-run of `python3 run_all_tests.py` at this commit that exited
  1.
- `python3 tests/run_all_tests.py` on a clean export of 01ec5a5 printed
  "TOTAL: 328 tests | 31 failures | 0 errors | 0 skipped" and
  "RESULT: SOME TESTS FAILED". The 31 failures are 27 distinct methods,
  because the functional module is counted twice.
- Most of the 27 assert navigation markup that `js/site-chrome.js` v4.0 no
  longer produces: for example `test_site_chrome_has_inject_function`
  (expects `function inject`) and `test_site_chrome_has_detect_active`
  (expects `detectActive`) in
  [tests/unit/test_unit_core.py](../../tests/unit/test_unit_core.py) lines
  126 to 127, `test_index_uses_nav_links_class` in
  [tests/integration/test_integration.py](../../tests/integration/test_integration.py)
  line 44, and five `TestNavRegressions` methods in
  [tests/regression/test_regression.py](../../tests/regression/test_regression.py).
  The others assert CSS breakpoints and hover rules
  (`TestResponsiveDesign`, `TestInteractionPatternsUI` in
  [tests/ui_ux/test_ui_ux.py](../../tests/ui_ux/test_ui_ux.py)).
- `python3 -m unittest tests.acceptance.test_acceptance` on the same export
  ran 36 tests with 1 failure; that suite is reached only by the root
  runner.
- [tests/simulation/test_emulation_simulation.py](../../tests/simulation/test_emulation_simulation.py)
  holds one method, `test_simulation_flow`, whose body is
  `self.assertTrue(True)`; the root runner counts it as a pass.
- In the README runner a category's status is `PASS` when it has no
  failures and no errors; skipped tests are summed but do not change the
  status, so an all-skipped category would print `PASS`.
- The CI runner prints "100% COVERAGE ACHIEVED" on success, but no workflow
  measures coverage. [codecov.yml](../../codecov.yml) and
  [.coveragerc](../../.coveragerc) set 100 percent targets that no job
  reads. Coverage is not verified.
- A missing optional module (PyYAML, Python `playwright`) makes a module
  fail to import; `unittest` reports that as an error, not as "not run".

```mermaid
flowchart TD
  RUN["python3 run_all_tests.py"] --> R{"exit code"}
  R -->|"0"| OK["step succeeds"]
  R -->|"non-zero"| MASK["echo Tests configured"]
  MASK --> OK2["step succeeds"]
  OK --> GREEN["CI badge green"]
  OK2 --> GREEN
```

Caption: current `ci.yml` behaviour.

```mermaid
flowchart TD
  CAT["category in tests/run_all_tests.py"] --> LOAD{"module loads?"}
  LOAD -->|"no"| LF["failures = 1, load_error set"]
  LOAD -->|"yes"| RUNC["TextTestRunner.run"]
  RUNC --> CNT{"failures or errors above 0?"}
  CNT -->|"yes"| FAIL["category FAIL"]
  CNT -->|"no, skips ignored"| PASS["category PASS"]
  LF --> FAIL
  FAIL --> EXIT1["exit 1"]
  PASS --> ALL{"all categories PASS?"}
  ALL -->|"yes"| EXIT0["exit 0"]
  ALL -->|"no"| EXIT1
```

Caption: current result mapping of the README runner (`run_category()`
and `main()`).

## Recovery and rollback

- Content errors are fixed by a new commit; there is no deployment to roll
  back (README "Status").
- The `release` branch is moved to the newest tag by
  [sync-release-branch.yml](../../.github/workflows/sync-release-branch.yml)
  with `force=true`; rollback means pushing a new tag. The file says the
  branch must never be pushed by hand.
- [scripts/build-deploy.py](../../scripts/build-deploy.py) rewrites files in
  place and deletes `tests/` and `.github/`; the README says to run it only
  on a throwaway deploy branch, so recovery is discarding that branch.

## Logging

All output goes to stdout or the workflow log. Nothing is persisted or
uploaded. The crawl and lychee jobs print verbose results to the job log;
`sync-release-branch.yml` also writes a Markdown step summary; Playwright
uses the `github` and `line` reporters on CI.

## Current state

As described above: checks have exit codes, but the CI test job masks
failures, `lint:html` cannot fail, one simulation test is a stub, and 27
distinct Python test methods fail at this commit.

## Target state (v10.2.1)

- Required jobs use no `|| true`-style masking (EI18 acceptance criteria;
  ADR-208).
- Stub, placeholder and all-skipped suites are reported as not run and are
  never counted as passes; coverage targets that CI never measures are
  removed or measured (EI28 acceptance criteria).
- The failing tests are fixed or removed (adoption map row).
- Missing tools are reported as "not run", not as success or as an
  unexplained error (ADR-208).

## Gaps

| ID | Gap | Evidence | Tracked by |
| --- | --- | --- | --- |
| ORG-GAP-15 | CI test job masks failures, so a failing suite reports success | `ci.yml` step `\|\| echo "Tests configured"`; reviewer re-run in issue #29 | EI18 |
| ORG-GAP-17 | 31 Python test failures (27 distinct) at this commit | `python3 tests/run_all_tests.py` on a clean export of 01ec5a5; README "Status" | [#28](https://github.com/embeddedos-org/embeddedos-org/issues/28) |
| ORG-GAP-18 | Coverage claim and 100 percent targets with no coverage measurement | `run_all_tests.py` success message; `codecov.yml`; `.coveragerc`; no coverage step in any workflow | EI28; [embeddedos-org#29](https://github.com/embeddedos-org/embeddedos-org/issues/29) |
| ORG-GAP-30 | Checks that report success without doing the work: an always-true simulation test, an HTML lint script that cannot fail, and a runner that ignores skips in its category status | `tests/simulation/test_emulation_simulation.py`; `package.json` `lint:html`; `tests/run_all_tests.py` `main()` | EI28 |

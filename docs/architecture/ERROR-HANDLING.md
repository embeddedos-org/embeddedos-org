# embeddedos-org: error handling

- Status: Proposed
- Last verified against: master at 01ec5a5
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Error model and codes

The repository has no runtime service, so its error model is the exit code
of each check.

| Check | Pass | Fail | Source |
| --- | --- | --- | --- |
| Canon check | exit 0 | exit 1 on any forbidden name or count | [scripts/check-product-canon.py](../../scripts/check-product-canon.py) |
| Python suites (README runner) | exit 0 when every category has 0 failures and 0 errors | exit 1; a category that fails to load counts as one failure | [tests/run_all_tests.py](../../tests/run_all_tests.py) |
| Python suites (CI runner) | exit 0 when all four `unittest discover` calls succeed | exit 1 | [run_all_tests.py](../../run_all_tests.py) |
| CI test job | always success | never fails on test results | [ci.yml](../../.github/workflows/ci.yml) |
| Markdown lint and lychee | tool exit 0 | tool exit non-zero; lychee `fail: true` | [lint-readme.yml](../../.github/workflows/lint-readme.yml) |
| Weekly crawl | linkinator exit 0 | broken links | [health-check.yml](../../.github/workflows/health-check.yml) |

## Timeouts and retries

- Weekly crawl: `--timeout 10000` and, for the live site, `--retry` with
  `--retry-errors-count 2` ([health-check.yml](../../.github/workflows/health-check.yml)).
- Playwright: timeouts and retries are set in
  [playwright.config.js](../../playwright.config.js).
- Python suites set no timeouts.

## Pass, fail and not run

ADR-208 requires that a timeout or a stub is never a pass, and that a check
reports its real result. At this commit:

- The `ci.yml` step ends with `|| echo "Tests configured"` and discards
  stderr, so the job passes even when tests fail. A local run of
  `python3 run_all_tests.py` at this commit exited 1 (the first discovery
  pass ran 318 tests with 28 failures and 3 errors).
- `python3 tests/run_all_tests.py` reported 328 tests and 31 failures
  locally; the README records the same totals.
- The CI runner prints "100% COVERAGE ACHIEVED" on success, but no workflow
  measures coverage. [codecov.yml](../../codecov.yml) and
  [.coveragerc](../../.coveragerc) set 100 percent targets that no job
  reads. Coverage is not verified.
- Missing optional modules (PyYAML, Python `playwright`) make a module fail
  to import; `unittest` reports that as an error, not as "not run".

```mermaid
flowchart TD
  RUN["run_all_tests.py"] --> R{"exit code"}
  R -->|"0"| OK["step succeeds"]
  R -->|"non-zero"| MASK["echo Tests configured"]
  MASK --> OK2["step succeeds"]
  OK --> GREEN["CI badge green"]
  OK2 --> GREEN
```

Caption: current `ci.yml` behaviour.

## Recovery and rollback

- Content errors are fixed by a new commit; there is no deployment to roll
  back (README "Status").
- The `release` branch is moved to the newest tag by
  [sync-release-branch.yml](../../.github/workflows/sync-release-branch.yml);
  rollback means pushing a new tag.
- [scripts/build-deploy.py](../../scripts/build-deploy.py) rewrites files in
  place; the README says to run it only on a throwaway deploy branch.

## Logging

All output goes to stdout or the workflow log. Nothing is persisted or
uploaded. The crawl and lychee jobs print verbose results to the job log.

## Current state

As described above: checks have exit codes, but the CI test job masks
failures and 31 Python test failures exist at this commit.

## Target state (v10.2.1)

- Required jobs use no `|| true`-style masking (EI18 acceptance criteria;
  ADR-208).
- The failing tests are fixed or removed (adoption map row).
- Missing tools are reported as "not run", not as success or as an
  unexplained error (ADR-208).

## Gaps

| ID | Gap | Evidence | Tracked by |
| --- | --- | --- | --- |
| ORG-GAP-15 | CI test job masks failures, so a failing suite reports success | `ci.yml` step `\|\| echo "Tests configured"`; local `run_all_tests.py` exit 1 | EI18 |
| ORG-GAP-17 | 31 Python test failures (27 distinct) at this commit | `python3 tests/run_all_tests.py` local run; README "Status" | [#28](https://github.com/embeddedos-org/embeddedos-org/issues/28) |
| ORG-GAP-18 | Coverage claim and 100 percent targets with no coverage measurement | `run_all_tests.py` success message; `codecov.yml`; `.coveragerc`; no coverage step in any workflow | [embeddedos-org#29](https://github.com/embeddedos-org/embeddedos-org/issues/29) |

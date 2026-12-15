# embeddedos-org: execution flow

- Status: Proposed
- Last verified against: master at 01ec5a5
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Entry points

| Entry point | Command | Defined in |
| --- | --- | --- |
| Local site server | `npm run serve` (port 8080) | [package.json](../../package.json) |
| Playwright tests | `npm run test:chromium` and other `test:*` scripts | [package.json](../../package.json), [playwright.config.js](../../playwright.config.js) |
| Python suites (README) | `python3 tests/run_all_tests.py` | [tests/run_all_tests.py](../../tests/run_all_tests.py) |
| Python suites (CI) | `python3 run_all_tests.py` | [run_all_tests.py](../../run_all_tests.py), [ci.yml](../../.github/workflows/ci.yml) |
| Governance tests | `python3 -m unittest tests.governance.test_community_governance` | [tests/governance/test_community_governance.py](../../tests/governance/test_community_governance.py) |
| Canon check | `python3 scripts/check-product-canon.py` | [scripts/check-product-canon.py](../../scripts/check-product-canon.py) |
| Deploy minifier | `python3 scripts/build-deploy.py` (deploy branch only, per README) | [scripts/build-deploy.py](../../scripts/build-deploy.py) |
| Browser page load | open any page; it loads `js/site-chrome.js` | for example [index.html](../../index.html) |

## Main sequence diagrams

Pull request or push to `master`, current state:

```mermaid
sequenceDiagram
  participant Dev as Contributor
  participant GH as GitHub
  participant CI as ci.yml
  participant LR as lint-readme.yml
  participant CC as check-canon.yml
  participant LI as linked-issue.yml
  Dev->>GH: push or open pull request
  GH->>CI: run_all_tests.py
  CI-->>GH: success (exit code masked)
  GH->>LR: markdownlint and lychee (if .md changed)
  GH->>CC: canon check (if .html or .md changed)
  GH->>LI: linked-issue policy (pull requests only)
  LI-->>GH: verdict from .github policy at SHA 9c70a24
```

Tag push, current state:

```mermaid
sequenceDiagram
  participant M as Maintainer
  participant GH as GitHub
  participant SR as sync-release-branch.yml
  M->>GH: push tag vX.Y.Z
  GH->>SR: run on tag
  SR->>GH: set release branch to the tag commit
```

## Build, test and release flow

| Workflow file | Trigger | Job | In org allowlist |
| --- | --- | --- | --- |
| [ci.yml](../../.github/workflows/ci.yml) | push, pull request | `run_all_tests.py` | yes |
| [codeql.yml](../../.github/workflows/codeql.yml) | push, pull request, weekly | CodeQL JavaScript | yes |
| [lint-readme.yml](../../.github/workflows/lint-readme.yml) | push, pull request on `*.md` | markdownlint, lychee offline | no |
| [check-canon.yml](../../.github/workflows/check-canon.yml) | push, pull request, dispatch | canon check | no |
| [health-check.yml](../../.github/workflows/health-check.yml) | weekly, dispatch | linkinator crawl | no |
| [linked-issue.yml](../../.github/workflows/linked-issue.yml) | pull request | linked-issue policy | no |
| [sync-release-branch.yml](../../.github/workflows/sync-release-branch.yml) | tag push | move `release` branch | no |

"In org allowlist" compares the file name with the allowed names in the
`.github` `governance/workflows.json` (`ci.yml`, `pr-policy.yml`,
`codeql.yml`, `scorecard.yml`, `scheduled.yml`, `release.yml`, `docs.yml`).
`ci.yml` does not call the `.github` reusable workflow guard or approval
gate at this commit.

No workflow builds or publishes release assets, runs the Playwright specs,
or runs the governance tests. Release notes on GitHub exist (for example
`v3.0.1`), but no `release.yml` exists at this commit.

## Place in the end-to-end flow

The end-to-end flow names no stage owner role for this repository. It
appears only through blocker 1 ("Stage 1, 6, 12: no single organisation
inventory"), where the hand-written README in this repository is one of
three competing inventories. Its link-index role sits beside Stage 1
(intent and discovery, portals) and its pull-request policy beside Stage 12
(feedback and change, `pr-policy.yml` linked-issue rules).

## Current state

As tabled above. The CI test job always reports success; the README
"Status" section states this, and a local run of `python3 run_all_tests.py`
at this commit exited with code 1.

## Target state (v10.2.1)

- All jobs live in allowlisted files, with the reusable workflow guard and
  approval gate (org CI policy in `governance/workflows.json`; issue #26).
- Release-branch sync moves into `release.yml`; the weekly crawl into
  `scheduled.yml`; lint and canon checks into `ci.yml` or `docs.yml`.
- Stage 1 and 12 participation follows the merge-or-retire decision and
  the inventory authority (open decision 1, EI01).

## Gaps

| ID | Gap | Evidence | Tracked by |
| --- | --- | --- | --- |
| ORG-GAP-12 | Five workflow files are outside the org allowlist and `ci.yml` does not call the workflow guard or approval gate | `.github/workflows/`; `.github` `governance/workflows.json` | [#26](https://github.com/embeddedos-org/embeddedos-org/issues/26) |
| ORG-GAP-13 | Playwright specs and governance tests run in no workflow | `ci.yml` runs only `run_all_tests.py`; `tests/*.spec.js`; `tests/governance/` | [embeddedos-org#29](https://github.com/embeddedos-org/embeddedos-org/issues/29) |
| ORG-GAP-14 | `flow.html` presents a build-to-deploy platform flow (including a "583 tests passed" result) that differs from the v10.2.1 end-to-end flow and cites no evidence in this repository | `flow.html` "EoS Platform Flow" section; end-to-end flow stages 1 to 12 | [embeddedos-org#29](https://github.com/embeddedos-org/embeddedos-org/issues/29) |

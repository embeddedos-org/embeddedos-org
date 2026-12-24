# embeddedos-org: execution flow

- Status: Proposed
- Last verified against: master at 01ec5a5
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Entry points

| Entry point | Command | Defined in |
| --- | --- | --- |
| Local site server | `npm run serve` (`npx http-server . -p 8080 -s`) | [package.json](../../package.json) |
| Playwright tests | `npm run test`, `test:chromium`, `test:links`, `test:seo`, `test:perf`, `test:a11y`, `test:responsive`, `test:headed` | [package.json](../../package.json), [playwright.config.js](../../playwright.config.js) |
| Link check of the local copy | `npm run check:links` (linkinator on `http://localhost:8080`) | [package.json](../../package.json) |
| HTML validation | `npm run lint:html` (`html-validate '*.html' 'docs/*.html' \|\| true`) | [package.json](../../package.json) |
| Lighthouse | `npm run lighthouse` (`npx @lhci/cli collect`) | [package.json](../../package.json) |
| Combined audit | `npm run audit` (`npm run test && npm run check:links`) | [package.json](../../package.json) |
| Python suites (README) | `python3 tests/run_all_tests.py` | [tests/run_all_tests.py](../../tests/run_all_tests.py) |
| Python suites (CI) | `python3 run_all_tests.py` | [run_all_tests.py](../../run_all_tests.py), [ci.yml](../../.github/workflows/ci.yml) |
| Governance tests | `python3 -m unittest tests.governance.test_community_governance` | [tests/governance/test_community_governance.py](../../tests/governance/test_community_governance.py) |
| Browser simulation scripts | `python3 tests/simulation/test_playwright_simulation.py` and `test_mobile_full_simulation.py` (expect a server on port 8777) | [tests/simulation/](../../tests/simulation/) |
| Canon check | `python3 scripts/check-product-canon.py` | [scripts/check-product-canon.py](../../scripts/check-product-canon.py) |
| Deploy minifier | `python3 scripts/build-deploy.py` (deploy branch only, per README) | [scripts/build-deploy.py](../../scripts/build-deploy.py) |
| Browser page load | open any page; it loads `/js/site-chrome.js` first | for example [index.html](../../index.html) |

## Main sequence diagrams

Pull request or push to `master`, current state:

```mermaid
sequenceDiagram
  participant Dev as Contributor
  participant GH as GitHub
  participant CI as ci.yml
  participant CQ as codeql.yml
  participant LR as lint-readme.yml
  participant CC as check-canon.yml
  participant LI as linked-issue.yml
  Dev->>GH: push or open pull request
  GH->>CI: job build-and-test runs python3 run_all_tests.py
  CI-->>GH: success, exit code masked
  GH->>CQ: job analyze, javascript-typescript
  GH->>LR: jobs markdownlint and lychee, if md changed
  GH->>CC: job validate, if html or md changed
  GH->>LI: job policy, pull requests only
  LI-->>GH: verdict from .github policy at SHA 9c70a24
```

Tag push, current state:

```mermaid
sequenceDiagram
  participant M as Maintainer
  participant GH as GitHub
  participant SR as sync-release-branch.yml
  M->>GH: push tag vX.Y.Z or vX.Y.Z-rc.N
  GH->>SR: job sync on the tagged commit
  SR->>GH: gh api PATCH refs/heads/release, or POST if absent
  SR->>GH: write step summary with tag and SHA
```

Weekly crawl, current state:

```mermaid
sequenceDiagram
  participant CR as cron Monday 06:00
  participant HC as health-check.yml
  participant WWW as www.embeddedos.org
  participant PR as github.com/embeddedos-org
  CR->>HC: job linkinator
  HC->>WWW: linkinator@6 --recurse, timeout 10000, retry
  HC->>PR: linkinator@6, timeout 10000
  HC-->>CR: job fails on broken links
```

The page-load sequence of the browser scripts is in
[COMPONENT-DESIGN.md](COMPONENT-DESIGN.md#6-site-chrome-and-scripts).

## Build, test and release flow

| Workflow file | Trigger | Job and steps | In org allowlist |
| --- | --- | --- | --- |
| [ci.yml](../../.github/workflows/ci.yml) | push and pull request on `master`, `main` | `build-and-test`: checkout; `python3 run_all_tests.py 2>/dev/null \|\| echo "Tests configured"` | yes |
| [codeql.yml](../../.github/workflows/codeql.yml) | push and pull request on `master`, `main`, `develop`; cron `30 5 * * 1` | `analyze`: checkout; `codeql-action/init` and `analyze` for `javascript-typescript` | yes |
| [lint-readme.yml](../../.github/workflows/lint-readme.yml) | push and pull request touching `**/*.md` | `markdownlint`: `npx --yes markdownlint-cli '**/*.md' --ignore node_modules --ignore docs/wiki`; `lychee`: `--offline --no-progress --verbose --exclude-path '^docs/wiki/'` with `fail: true` | no |
| [check-canon.yml](../../.github/workflows/check-canon.yml) | push and pull request touching `**/*.html`, `**/*.md`, the script or the workflow; `workflow_dispatch` | `validate`: Python 3.12; `python scripts/check-product-canon.py` | no |
| [health-check.yml](../../.github/workflows/health-check.yml) | cron `0 6 * * 1`; `workflow_dispatch` | `linkinator`: two crawl steps (live site, organisation profile) with documented `--skip` lists | no |
| [linked-issue.yml](../../.github/workflows/linked-issue.yml) | `pull_request` types `opened`, `edited`, `reopened`, `synchronize` | `policy`: reusable call to `.github` `linked-issue-policy.yml` | no |
| [sync-release-branch.yml](../../.github/workflows/sync-release-branch.yml) | tag push `v[0-9]+.[0-9]+.[0-9]+` and `-rc.[0-9]+` | `sync`: checkout tag; compute SHA; `gh api` update or create `refs/heads/release`; summary | no |

"In org allowlist" compares the file name with the allowed names in the
`.github` `governance/workflows.json` (`ci.yml`, `pr-policy.yml`,
`codeql.yml`, `scorecard.yml`, `scheduled.yml`, `release.yml`, `docs.yml`).
`ci.yml` does not call the `.github` reusable workflow guard or approval
gate at this commit.

No workflow builds or publishes release assets, runs the Playwright specs,
runs the governance tests or runs `npm` at all. Release notes on GitHub
exist (for example `v3.0.1`), but no `release.yml` exists at this commit.

## Place in the end-to-end flow

The end-to-end flow names no stage owner role for this repository. It
appears only through blocker 1 ("Stage 1, 6, 12: no single organisation
inventory"), where the hand-written README in this repository is one of
three competing inventories.

| Design flow | Node | Place of this repository | Status |
| --- | --- | --- | --- |
| End-to-end Stage 1 (intent and discovery) | `S1` | Beside it: index and portal copy; owning repos are the two portals, ebuild, EoStudio and eBooks | not an owner |
| End-to-end Stage 12 (feedback and change) | `S12` | Issue intake routing (`.github/ISSUE_TEMPLATE/config.yml`) and the linked-issue rule (`linked-issue.yml`); the design places this rule in `pr-policy.yml` | partial |
| Diagram 00 gate | `G0` truth gate | README index is a competing inventory (EI01) | partial |
| Diagram 05 build DAG | all nodes | No resolve, build, verify or release step; nothing is built | not applicable |
| Diagram 07 update and feedback | `ISSUE` | Same-repository closing issue required on pull requests | partial |
| Diagram 07 update and feedback | `TEST` "Build, affected tests and evidence in allowlisted workflows" | Tests run in `ci.yml` with a masked result; five files outside the allowlist | partial |
| Diagram 07 update and feedback | `APPROVE` to `COMMIT` | No release signature, staging, trial or ledger | not applicable |
| Diagram 08 qualification lanes | `E0` "G0: inventory, contracts, ownership, security track EI15, claims EI16" | Inventory (EI01), owners (open decision 7) and claims (EI16) touch this repository | partial |
| Diagram 08 qualification lanes | `E1` to `E5`, `B0` to `B4`, `REL`, `P11` | No device, hardware, tool release or pilot lane | not applicable |

```mermaid
flowchart LR
  subgraph D07["diagram 07 update-feedback"]
    ISSUE["ISSUE: triage and issue"]
    PLAN["PLAN"]
    TEST["TEST: allowlisted workflows"]
    APPROVE["APPROVE and later nodes"]
  end
  subgraph D08["diagram 08 lanes"]
    E0["E0: G0 inventory, owners, claims"]
  end
  LI["linked-issue.yml"] -->|"partial"| ISSUE
  CFG["ISSUE_TEMPLATE/config.yml"] -->|"routes intake"| ISSUE
  CI["ci.yml, masked"] -->|"partial"| TEST
  IDX["README index"] -->|"competing inventory"| E0
  CANON["check-product-canon.py"] -->|"claim consistency"| E0
  ISSUE --> PLAN --> TEST --> APPROVE
```

Caption: current place in diagrams 07 and 08. Nodes this repository does
not reach are grouped.

## Current state

As tabled above. The CI test job always reports success; the README
"Status" section states this. Issue #29 records a reviewer re-run of
`python3 run_all_tests.py` at this commit that exited with code 1; this
pass did not re-run the root runner, because its discovery also imports
the simulation scripts.

## Target state (v10.2.1)

- All jobs live in allowlisted files, with the reusable workflow guard and
  approval gate (org CI policy in `governance/workflows.json`; issue #26;
  EI18).
- Release-branch sync moves into `release.yml`; the weekly crawl into
  `scheduled.yml`; the linked-issue call into `pr-policy.yml`; lint and
  canon checks into `ci.yml` or `docs.yml`.
- Stage 1 and 12 participation follows the merge-or-retire decision and
  the inventory authority (open decision 1, EI01).
- The live-site crawl has an owner recorded in the design (ORG-GAP-25).

## Gaps

| ID | Gap | Evidence | Tracked by |
| --- | --- | --- | --- |
| ORG-GAP-12 | Five workflow files are outside the org allowlist and `ci.yml` does not call the workflow guard or approval gate | `.github/workflows/`; `.github` `governance/workflows.json` | [#26](https://github.com/embeddedos-org/embeddedos-org/issues/26) |
| ORG-GAP-13 | Playwright specs and governance tests run in no workflow | `ci.yml` runs only `run_all_tests.py`; `tests/*.spec.js`; `tests/governance/` | [embeddedos-org#29](https://github.com/embeddedos-org/embeddedos-org/issues/29) |
| ORG-GAP-14 | `flow.html` presents a build-to-deploy platform flow (including a "583 tests passed" result) that differs from the v10.2.1 end-to-end flow and cites no evidence in this repository | `flow.html` "EoS Platform Flow" section; end-to-end flow stages 1 to 12 | [embeddedos-org#29](https://github.com/embeddedos-org/embeddedos-org/issues/29) |
| ORG-GAP-25 | The weekly link crawl of `www.embeddedos.org` and the organisation profile runs from this repository, but the design assigns site and profile link monitoring to no repository | `health-check.yml` jobs "Crawl live site" and "Crawl org profile"; end-to-end flow Stage 1 evidence lane; ADR-203 Verification table; `governance/workflows.json` `scheduled.yml` description | tracked in [embeddedos-org#29](https://github.com/embeddedos-org/embeddedos-org/issues/29) |

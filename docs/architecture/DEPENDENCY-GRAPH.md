# embeddedos-org: dependency graph

- Status: Proposed
- Last verified against: master at 01ec5a5
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Build and runtime dependencies

The static pages need only a browser and the external references listed
under [External runtime references](#external-runtime-references). The
dependencies below are for tests and automation.

### Node packages

[package.json](../../package.json) declares five `devDependencies`;
[package-lock.json](../../package-lock.json) (lockfile version 3, 150
packages) locks them.

| Dependency | Range in package.json | Locked version | Licence (lock) | Used by |
| --- | --- | --- | --- | --- |
| `@playwright/test` | `^1.42.0` | 1.62.1 (with `playwright` 1.62.1) | Apache-2.0 | `tests/*.spec.js` |
| `http-server` | `^14.1.0` | 14.1.1 | MIT | `npm run serve`; `webServer` in `playwright.config.js` |
| `linkinator` | `^6.0.0` | 6.3.0 | MIT | `npm run check:links` |
| `html-validate` | `^8.0.0` | 8.29.0 | MIT | `npm run lint:html` |
| `wait-on` | `^7.2.0` | 7.2.0 | MIT | declared; no script uses it |

`npm run lighthouse` calls `npx @lhci/cli`, which `package.json` does not
declare, so its version is whatever `npx` resolves at run time.

### Python

| Dependency | Version | Where pinned | Used by |
| --- | --- | --- | --- |
| Python 3 | 3.12 for the canon check; runner default elsewhere | [check-canon.yml](../../.github/workflows/check-canon.yml) `actions/setup-python@v5`; [ci.yml](../../.github/workflows/ci.yml) has no setup step | scripts and Python suites |
| Standard library (`unittest`, `re`, `pathlib`, `hashlib`, `xml.etree`, `html.parser`) | with Python | none needed | all `unittest` suites, canon check, minifier |
| PyYAML | not pinned | no requirements file | [tests/governance/test_community_governance.py](../../tests/governance/test_community_governance.py) line 8 |
| Python `playwright` and a Chromium browser | not pinned | no requirements file | [tests/simulation/test_playwright_simulation.py](../../tests/simulation/test_playwright_simulation.py), [tests/simulation/test_mobile_full_simulation.py](../../tests/simulation/test_mobile_full_simulation.py) |

### Workflow actions and tools

| Dependency | Version | Where pinned | Used by |
| --- | --- | --- | --- |
| `actions/checkout` | `v4` (tag) | `ci.yml`, `codeql.yml`, `check-canon.yml`, `lint-readme.yml`, `sync-release-branch.yml` | checkout |
| `actions/setup-python` | `v5` (tag) | [check-canon.yml](../../.github/workflows/check-canon.yml) | canon check |
| `actions/setup-node` | `v4` (tag), Node.js `20` | [lint-readme.yml](../../.github/workflows/lint-readme.yml), [health-check.yml](../../.github/workflows/health-check.yml) | markdownlint, linkinator |
| `github/codeql-action/init`, `analyze` | `v4` (tag) | [codeql.yml](../../.github/workflows/codeql.yml) | CodeQL `javascript-typescript` |
| `lycheeverse/lychee-action` | `v2` (tag) | [lint-readme.yml](../../.github/workflows/lint-readme.yml) | offline link check |
| `markdownlint-cli` | not pinned (`npx --yes markdownlint-cli`) | [lint-readme.yml](../../.github/workflows/lint-readme.yml) | Markdown lint with [.markdownlint.yml](../../.markdownlint.yml) |
| `linkinator@6` | major version | [health-check.yml](../../.github/workflows/health-check.yml) | weekly crawl |
| `gh` CLI | runner image | [sync-release-branch.yml](../../.github/workflows/sync-release-branch.yml) | `gh api` ref update |
| `.github` `linked-issue-policy.yml` | commit `9c70a2440f2cfca5551523fc0a18d7e77bf31ab3` | [linked-issue.yml](../../.github/workflows/linked-issue.yml); also `POLICY_SHA` in the governance test | pull-request policy |

[.github/dependabot.yml](../../.github/dependabot.yml) enables weekly
updates for `github-actions` only; the npm and pip entries are commented
out.

## External runtime references

These are loaded or linked by the pages at view time, not at build time.

| Reference | Kind | Where |
| --- | --- | --- |
| `fonts.googleapis.com`, `fonts.gstatic.com` | Stylesheet and font files | `<link>` tags in the HTML pages; `@import` on line 7 of [style.css](../../style.css) |
| `www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX` | Script reference with a placeholder measurement ID | [index.html](../../index.html) lines 57 to 62 |
| `raw.githubusercontent.com/embeddedos-org/<repo>/master/...` | Images from 14 organisation repositories, this one included | [books.html](../../books.html) book covers and [README.md](../../README.md) logo |
| `github.com/embeddedos-org/<repo>/releases/latest` | Download links | [books.html](../../books.html), [eApps/index.html](../../eApps/index.html) |
| Social profiles (x.com, YouTube, LinkedIn, Facebook) | Links | page footers, for example [docs/index.html](../../docs/index.html) |

Whether the placeholder tag sends any data is not verified; no deployment
of these files exists (README "Status").

## Organisation repositories consumed and consuming

| Direction | Repository | What |
| --- | --- | --- |
| Consumed (automation) | `.github` | Reusable `linked-issue-policy.yml` at a pinned commit |
| Consumed (content, by hand) | embeddedos-stack | `eai-edge` pins and quick-start commands restated in `stacks/` |
| Consumed (content, by hand) | embeddedos-org.github.io | The page set is a copy; `sitemap.xml` and canonical links name its origin |
| Consumed (view time) | 13 other organisation repositories | Book covers and release links in `books.html` |
| Linked, not consumed | Product repositories, `.github`, portals | URLs in the index and pages |
| Crawled | `www.embeddedos.org`, `github.com/embeddedos-org` | Weekly link crawl in `health-check.yml` |
| Consuming | none found | No organisation repository or workflow found that imports files from this repository |

The "Consuming: none found" row is the result of reading this repository and
the organisation design; other repositories were not searched.

## Dependency diagram

```mermaid
graph LR
  ORG["embeddedos-org"]
  NPM["npm devDependencies, package-lock.json"]
  NPX["npx-resolved tools: lhci, markdownlint-cli"]
  PY["Python 3 standard library"]
  YAML["PyYAML, undeclared"]
  PWPY["Python playwright, undeclared"]
  GHP[".github linked-issue-policy, SHA pin"]
  ACT["GitHub Actions, tag refs"]
  STK["embeddedos-stack, copied by hand"]
  EXT["Google Fonts, product repo images"]
  ORG --> NPM
  ORG --> NPX
  ORG --> PY
  ORG --> YAML
  ORG --> PWPY
  ORG --> GHP
  ORG --> ACT
  ORG -.-> STK
  ORG -.->|"view time"| EXT
```

Caption: current state. Dotted edges are not build or test dependencies.

## Licence notes

- Repository licence: MIT ([LICENSE](../../LICENSE));
  [CITATION.cff](../../CITATION.cff) also states MIT.
- Locked npm licences from [package-lock.json](../../package-lock.json):
  `@playwright/test` and `playwright` Apache-2.0; `http-server`,
  `linkinator`, `html-validate` and `wait-on` MIT.
- The site footer in [js/site-chrome.js](../../js/site-chrome.js) states
  "Apache 2.0 License" (line 320) and the footer link "License (Apache
  2.0)" (line 103), which differ from [LICENSE](../../LICENSE).
- Book covers and other images are loaded from other organisation
  repositories under those repositories' terms.
- No licence-by-licence review was performed for this document.

## Current state

Node test dependencies are locked; Python test dependencies beyond the
standard library are undeclared, and two npx-resolved tools are unpinned.
Version metadata disagree: [package.json](../../package.json) says 3.0.1,
[CITATION.cff](../../CITATION.cff) says 3.0.0, the navigation shows
`v1.0.0` ([js/site-chrome.js](../../js/site-chrome.js) line 137), and the
latest tag is `v3.0.1`.

## Target state (v10.2.1)

- Repository lists and counts depend on the single organisation inventory
  (open decision 1, EI01) instead of hand-maintained copies.
- Stack pages depend on embeddedos-stack manifests by generation (ADR-203,
  EC08), or the pages leave this repository (adoption map row).
- One licence and one version source, with the other strings generated
  from it or removed (EI35).

## Gaps

| ID | Gap | Evidence | Tracked by |
| --- | --- | --- | --- |
| ORG-GAP-09 | Python test dependencies (PyYAML, playwright) are not declared in any requirements file | Imports in `tests/governance/test_community_governance.py` and `tests/simulation/`; no `requirements*.txt` or `pyproject.toml` | [embeddedos-org#29](https://github.com/embeddedos-org/embeddedos-org/issues/29) |
| ORG-GAP-10 | Site footer licence text differs from LICENSE | `js/site-chrome.js` lines 103 and 320; `LICENSE` | EI35; [embeddedos-org#29](https://github.com/embeddedos-org/embeddedos-org/issues/29) |
| ORG-GAP-11 | Version metadata disagree (3.0.1, 3.0.0, v1.0.0) | `package.json`; `CITATION.cff`; `js/site-chrome.js` line 137; tag `v3.0.1` | EI35; [embeddedos-org#29](https://github.com/embeddedos-org/embeddedos-org/issues/29) |

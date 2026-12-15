# embeddedos-org: dependency graph

- Status: Proposed
- Last verified against: master at 01ec5a5
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Build and runtime dependencies

The static pages need only a browser. The dependencies below are for tests
and automation.

| Dependency | Version | Where pinned | Used by |
| --- | --- | --- | --- |
| `@playwright/test` | `^1.42.0`; locked 1.62.1 | [package.json](../../package.json), [package-lock.json](../../package-lock.json) | `tests/*.spec.js` |
| `http-server` | `^14.1.0`; locked 14.1.1 | same | `npm run serve` |
| `linkinator` | `^6.0.0`; locked 6.3.0 | same | `npm run check:links` |
| `html-validate` | `^8.0.0`; locked 8.29.0 | same | `npm run lint:html` |
| `wait-on` | `^7.2.0`; locked 7.2.0 | same | declared, no script uses it |
| Python 3 | 3.12 in CI for the canon check | [check-canon.yml](../../.github/workflows/check-canon.yml) | Python tests and scripts |
| PyYAML | not pinned | no requirements file | [tests/governance/test_community_governance.py](../../tests/governance/test_community_governance.py) |
| Python `playwright` | not pinned | no requirements file | `tests/simulation/test_playwright_simulation.py`, `tests/simulation/test_mobile_full_simulation.py` |
| Node.js | 20 in CI | [lint-readme.yml](../../.github/workflows/lint-readme.yml), [health-check.yml](../../.github/workflows/health-check.yml) | markdownlint, linkinator |
| `markdownlint-cli` | not pinned (`npx --yes`) | [lint-readme.yml](../../.github/workflows/lint-readme.yml) | Markdown lint |
| `linkinator@6` | major version | [health-check.yml](../../.github/workflows/health-check.yml) | weekly crawl |
| `lycheeverse/lychee-action` | `v2` | [lint-readme.yml](../../.github/workflows/lint-readme.yml) | offline link check |
| `github/codeql-action` | `v4` | [codeql.yml](../../.github/workflows/codeql.yml) | CodeQL |
| `actions/checkout`, `actions/setup-python`, `actions/setup-node` | `v4`, `v5`, `v4` | workflow files | all jobs |
| `.github` linked-issue policy | commit `9c70a24` | [linked-issue.yml](../../.github/workflows/linked-issue.yml) | pull-request policy |

[.github/dependabot.yml](../../.github/dependabot.yml) enables weekly updates
for `github-actions` only; the npm and pip entries are commented out.

## Organisation repositories consumed and consuming

| Direction | Repository | What |
| --- | --- | --- |
| Consumed | `.github` | Reusable `linked-issue-policy.yml` at a pinned commit |
| Linked, not consumed | Product repositories, embeddedos-stack, portals | URLs in the index and pages |
| Crawled | `www.embeddedos.org` | Weekly link crawl in `health-check.yml` |
| Consuming | none found | No organisation repository or workflow found that imports files from this repository |

The "Consuming: none found" row is the result of reading this repository and
the organisation design; other repositories were not searched.

## Dependency diagram

```mermaid
graph LR
  ORG["embeddedos-org"]
  NPM["npm devDependencies (package-lock.json)"]
  PY["Python 3 standard library"]
  YAML["PyYAML (undeclared)"]
  PWPY["Python playwright (undeclared)"]
  GHP[".github linked-issue-policy (SHA pin)"]
  ACT["GitHub Actions (tag refs)"]
  ORG --> NPM
  ORG --> PY
  ORG --> YAML
  ORG --> PWPY
  ORG --> GHP
  ORG --> ACT
```

## Licence notes

- Repository licence: MIT ([LICENSE](../../LICENSE)); [CITATION.cff](../../CITATION.cff)
  also states MIT.
- Locked npm licences from [package-lock.json](../../package-lock.json):
  `@playwright/test` and `playwright` Apache-2.0; `http-server`,
  `linkinator`, `html-validate` and `wait-on` MIT.
- The site footer in [js/site-chrome.js](../../js/site-chrome.js) states
  "Apache 2.0 License", which differs from [LICENSE](../../LICENSE).
- No licence-by-licence review was performed for this document.

## Current state

Node test dependencies are locked; Python test dependencies beyond the
standard library are undeclared. Version metadata disagree:
[package.json](../../package.json) says 3.0.1,
[CITATION.cff](../../CITATION.cff) says 3.0.0, and the latest tag is
`v3.0.1`.

## Target state (v10.2.1)

- Repository lists and counts depend on the single organisation inventory
  (open decision 1, EI01) instead of hand-maintained copies.
- Stack pages depend on embeddedos-stack manifests by generation (ADR-203,
  EC08), or the pages leave this repository (adoption map row).

## Gaps

| ID | Gap | Evidence | Tracked by |
| --- | --- | --- | --- |
| ORG-GAP-09 | Python test dependencies (PyYAML, playwright) are not declared in any requirements file | Imports in `tests/governance/test_community_governance.py` and `tests/simulation/`; no `requirements*.txt` or `pyproject.toml` | [embeddedos-org#29](https://github.com/embeddedos-org/embeddedos-org/issues/29) |
| ORG-GAP-10 | Site footer licence text differs from LICENSE | `js/site-chrome.js` footer; `LICENSE` | [embeddedos-org#29](https://github.com/embeddedos-org/embeddedos-org/issues/29) |
| ORG-GAP-11 | Version metadata disagree (3.0.1 versus 3.0.0) | `package.json`; `CITATION.cff`; tag `v3.0.1` | [embeddedos-org#29](https://github.com/embeddedos-org/embeddedos-org/issues/29) |

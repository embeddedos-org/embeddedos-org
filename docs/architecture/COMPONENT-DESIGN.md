# embeddedos-org: component design

- Status: Proposed
- Last verified against: master at 01ec5a5
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Component table

Owners: the repository has no CODEOWNERS file at this commit. Named owners
are open decision 7, so every owner below is "TBD (open decision 7)".

| Component | Path | Responsibility | Owner |
| --- | --- | --- | --- |
| Repository index | [README.md](../../README.md) | Links to repositories, sites and books | TBD (open decision 7) |
| Static pages | [index.html](../../index.html), root `*.html` | Copy of portal pages | TBD (open decision 7) |
| Product pages | [docs/](../../docs/) | One page per product plus an index | TBD (open decision 7) |
| Stacks pages | [stacks/](../../stacks/) | Describe the `eai-edge` profile | TBD (open decision 7) |
| App-store page | [eApps/](../../eApps/) | App catalogue page | TBD (open decision 7) |
| Site chrome | [js/site-chrome.js](../../js/site-chrome.js) | Shared navigation and footer | TBD (open decision 7) |
| Site scripts | [js/search.js](../../js/search.js), [js/ebot-chat.js](../../js/ebot-chat.js), [js/animations.js](../../js/animations.js) | Page search, keyword answer widget, effects | TBD (open decision 7) |
| Styles and media | [style.css](../../style.css), [images/](../../images/), [docs/videos/](../../docs/videos/) | Presentation and media | TBD (open decision 7) |
| Wiki snapshot | [docs/wiki/](../../docs/wiki/) | Versioned copy of six wiki pages | TBD (open decision 7) |
| Canon check | [scripts/check-product-canon.py](../../scripts/check-product-canon.py) | Fails on forbidden product names and counts | TBD (open decision 7) |
| Deploy minifier | [scripts/build-deploy.py](../../scripts/build-deploy.py) | Minifies files for a deploy branch | TBD (open decision 7) |
| Python tests | [tests/](../../tests/), [run_all_tests.py](../../run_all_tests.py) | Page and governance checks | TBD (open decision 7) |
| Browser tests | `tests/*.spec.js`, [playwright.config.js](../../playwright.config.js) | Playwright checks | TBD (open decision 7) |
| Automation | [.github/workflows/](../../.github/workflows/) | CI, lint, CodeQL, crawl, policy, release branch | TBD (open decision 7) |
| Contributor rules | [AGENTS.md](../../AGENTS.md), [.ai/](../../.ai/) | Change rules for people and agents | TBD (open decision 7) |

`js/ebot-chat.js` matches typed questions against a fixed keyword table in the
file and returns stored answers; it makes no network request.

## Public interfaces

- The README repository index and the static page URLs are the only public
  surfaces.
- No library, CLI, API or schema is published.
- [scripts/check-product-canon.py](../../scripts/check-product-canon.py) is
  a command-line check with exit codes 0 and 1 (documented in its
  docstring).

## Component diagram

```mermaid
flowchart LR
  CHROME["js/site-chrome.js"]
  PAGES["Root pages, docs, eApps, stacks"]
  JS["js/search.js and js/ebot-chat.js"]
  CSS["style.css and images"]
  CANON["scripts/check-product-canon.py"]
  PYT["tests (Python)"]
  PW["tests/*.spec.js (Playwright)"]
  PAGES -->|"load"| CHROME
  PAGES -->|"load"| JS
  PAGES -->|"use"| CSS
  CANON -->|"scans .html and .md"| PAGES
  PYT -->|"read files"| PAGES
  PW -->|"HTTP via npm run serve"| PAGES
```

## Extension points

- A new navigation entry goes into `NAV_ITEMS` in
  [js/site-chrome.js](../../js/site-chrome.js) (AGENTS.md change rules).
- A new forbidden name or count goes into `FORBIDDEN` in
  [scripts/check-product-canon.py](../../scripts/check-product-canon.py).
- A new test category is added to `CATEGORIES` in
  [tests/run_all_tests.py](../../tests/run_all_tests.py).

## Current state

The components above exist at this commit. Two test runners exist and run
different suites: [run_all_tests.py](../../run_all_tests.py) at the root
(called by `ci.yml`) uses `unittest discover`, and
[tests/run_all_tests.py](../../tests/run_all_tests.py) (named in the README)
runs nine fixed categories. The canon check hard-codes canonical counts of
13 products and 14 books.

## Target state (v10.2.1)

- Component ownership is named with at least two CODEOWNERS for any
  repository in the first profile (open decision 7, G0 exit in the
  organisation architecture). This repository is not in a profile.
- Counts and repository lists derive from the single inventory (open
  decision 1, EI01) rather than from constants.
- If the portal copy is retired, the static-page components leave this
  repository (adoption map row).

## Gaps

| ID | Gap | Evidence | Tracked by |
| --- | --- | --- | --- |
| ORG-GAP-05 | Canonical product and book counts are constants in the canon check, not derived from the inventory | `FORBIDDEN` list in `scripts/check-product-canon.py`; open decision 1 | EI01 |
| ORG-GAP-06 | No CODEOWNERS file; component owners undefined | No `CODEOWNERS` in root, `.github/` or `docs/`; end-to-end flow blocker 14 | EI01 (open decision 7) |
| ORG-GAP-07 | Two divergent Python test runners; CI calls a different runner from the README | `run_all_tests.py`; `tests/run_all_tests.py`; `ci.yml` | [embeddedos-org#29](https://github.com/embeddedos-org/embeddedos-org/issues/29) |

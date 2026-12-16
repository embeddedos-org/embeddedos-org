# embeddedos-org: component design

- Status: Proposed
- Last verified against: master at 01ec5a5
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Component table

Owners: the repository has no CODEOWNERS file at this commit. Named owners
are open decision 7, so every owner below is "TBD (open decision 7)". The
table lists every top-level subsystem found by `git ls-files` at 01ec5a5
(rule 9); each has a subsection under [Subsystems](#subsystems).

| # | Component | Path | Responsibility | Owner |
| --- | --- | --- | --- | --- |
| 1 | Repository index | [README.md](../../README.md) | Landing page and hand-written link tree of the organisation repositories | TBD (open decision 7) |
| 2 | Content pages | root `*.html` ([index.html](../../index.html), [flow.html](../../flow.html) and six others) | Copy of the developer-portal pages | TBD (open decision 7) |
| 3 | Documentation hub | [docs/index.html](../../docs/index.html), `docs/e*.html` | Product card hub plus 12 redirect stubs | TBD (open decision 7) |
| 4 | App catalogue page | [eApps/](../../eApps/) | EoSim, EoStudio and eBrowser download and play page | TBD (open decision 7) |
| 5 | Stacks pages | [stacks/](../../stacks/) | Describe the `eai-edge` stack profile | TBD (open decision 7) |
| 6 | Site chrome and scripts | [js/](../../js/) | Shared navigation, footer, search, answer widget, effects | TBD (open decision 7) |
| 7 | Styles and media | [style.css](../../style.css), [images/](../../images/), `docs/videos/`, `docs/screenshots/`, `docs/book/` | Presentation and committed media | TBD (open decision 7) |
| 8 | Hosting and search metadata | [sitemap.xml](../../sitemap.xml), [robots.txt](../../robots.txt), [_headers](../../_headers) | Crawler and host hints for the portal origin | TBD (open decision 7) |
| 9 | Wiki snapshot | [docs/wiki/](../../docs/wiki/) | Versioned copy of the six GitHub Wiki pages | TBD (open decision 7) |
| 10 | Canon check | [scripts/check-product-canon.py](../../scripts/check-product-canon.py) | Fails on forbidden product names and counts | TBD (open decision 7) |
| 11 | Deploy minifier | [scripts/build-deploy.py](../../scripts/build-deploy.py) | Minifies files in place for a deploy branch | TBD (open decision 7) |
| 12 | Python test suites | [tests/](../../tests/) subdirectories, [tests/run_all_tests.py](../../tests/run_all_tests.py), [run_all_tests.py](../../run_all_tests.py) | Static text checks of pages, scripts and governance files | TBD (open decision 7) |
| 13 | Browser test suites | `tests/*.spec.js`, [playwright.config.js](../../playwright.config.js), [package.json](../../package.json) | Playwright checks against a served copy | TBD (open decision 7) |
| 14 | CI workflows | [.github/workflows/](../../.github/workflows/) | Seven workflow files | TBD (open decision 7) |
| 15 | Contribution intake templates | [.github/PULL_REQUEST_TEMPLATE.md](../../.github/PULL_REQUEST_TEMPLATE.md), [.github/ISSUE_TEMPLATE/config.yml](../../.github/ISSUE_TEMPLATE/config.yml), [.github/dependabot.yml](../../.github/dependabot.yml) | Pull-request form, issue routing, update bot | TBD (open decision 7) |
| 16 | Community and policy files | [CONTRIBUTING.md](../../CONTRIBUTING.md), [CODE_OF_CONDUCT.md](../../CODE_OF_CONDUCT.md), [SECURITY.md](../../SECURITY.md), [LICENSE](../../LICENSE), [CITATION.cff](../../CITATION.cff), [CHANGELOG.md](../../CHANGELOG.md) | Contribution, conduct, disclosure, licence, citation, history | TBD (open decision 7) |
| 17 | Contributor and agent rules | [AGENTS.md](../../AGENTS.md), [CLAUDE.md](../../CLAUDE.md), [.ai/](../../.ai/) and eight root rule files | Change rules for people and AI agents | TBD (open decision 7) |
| 18 | Quality configuration | [codecov.yml](../../codecov.yml), [.coveragerc](../../.coveragerc), [.markdownlint.yml](../../.markdownlint.yml), [.gitignore](../../.gitignore) | Coverage targets, Markdown lint rules, ignore list | TBD (open decision 7) |
| 19 | Architecture set | [docs/architecture/](README.md) | This eight-file document set | TBD (open decision 7) |

## Public interfaces

- **Public surfaces.** The README index and the static page URLs. No
  library, package, API or schema is published.
- **Command-line checks.** `python3 scripts/check-product-canon.py` (exit
  0 or 1, docstring of
  [check-product-canon.py](../../scripts/check-product-canon.py));
  `python3 tests/run_all_tests.py` and `python3 run_all_tests.py` (exit 0
  or 1); the npm scripts in [package.json](../../package.json).
- **Browser globals.** [js/search.js](../../js/search.js) exposes
  `window.EosSearch` with `open`, `close`, `filter`, `saveRecent` and
  `pages`. The other three scripts are closures with no globals.
- **Reusable workflow call.**
  [linked-issue.yml](../../.github/workflows/linked-issue.yml) calls
  `embeddedos-org/.github/.github/workflows/linked-issue-policy.yml` at
  commit `9c70a2440f2cfca5551523fc0a18d7e77bf31ab3` with input
  `policy_ref`.

## Component diagram

```mermaid
flowchart LR
  subgraph CONTENT["Content"]
    IDX["README.md index"]
    PAGES["Root pages"]
    HUB["docs hub and stubs"]
    APPS["eApps page"]
    STK["stacks pages"]
    WIKI["docs/wiki snapshot"]
  end
  subgraph RUNTIME["Browser runtime"]
    CHROME["js/site-chrome.js"]
    SEARCH["js/search.js"]
    BOT["js/ebot-chat.js"]
    ANIM["js/animations.js"]
    CSS["style.css and images"]
  end
  subgraph CHECKS["Checks"]
    CANON["check-product-canon.py"]
    PYT["Python suites"]
    PW["Playwright specs"]
    GOV["governance test"]
  end
  CI[".github/workflows"]
  PAGES --> CHROME
  PAGES --> SEARCH
  PAGES --> BOT
  PAGES --> ANIM
  HUB --> CHROME
  APPS --> CHROME
  STK --> CHROME
  PAGES --> CSS
  CANON -->|"scans .html and .md"| CONTENT
  PYT -->|"reads files as text"| PAGES
  PYT -->|"reads files as text"| RUNTIME
  PW -->|"HTTP on port 8080"| PAGES
  GOV -->|"hashes"| WIKI
  GOV -->|"parses"| CI
  CI -->|"runs"| CANON
  CI -->|"runs root runner"| PYT
```

Caption: current state. `docs/e*.html` load no script; `docs/index.html`
and `eApps/index.html` load only `js/site-chrome.js` (script tags in each
file).

## Subsystems

### 1. Repository index

- **Path:** [README.md](../../README.md).
- **Responsibility:** GitHub landing page; links every organisation
  repository, the two websites, books and community channels.
- **Public interface:** the sections "Status", "Websites and books",
  "Repository index" (five tables: Platform, Services, Domains and
  applications, Engineering and hardware, Organization, build and public
  sites), "Quick start" and "Release model".
- **Internal structure:** Markdown with a centred HTML header
  (`markdownlint-disable-file MD033 MD041` on line 1) and badges between
  `begin/end: org-uniform badges` markers.
- **Dependencies:** none at build time. Its content is hand-copied from a
  GitHub listing "as listed by GitHub on 2026-12-11".
- **Tests:** `test_readme_and_site_chrome_publish_all_community_urls` in
  [tests/governance/test_community_governance.py](../../tests/governance/test_community_governance.py)
  checks five community URLs; `lint-readme.yml` lints the file.

### 2. Content pages

- **Path:** [index.html](../../index.html) (930 lines),
  [books.html](../../books.html),
  [getting-started.html](../../getting-started.html),
  [hardware-lab.html](../../hardware-lab.html), [kids.html](../../kids.html),
  [get-involved.html](../../get-involved.html), [flow.html](../../flow.html),
  [404.html](../../404.html).
- **Responsibility:** copy of the developer-portal pages (README "What this
  repository does").
- **Public interface:** page URLs. Notable sections: `index.html` "The
  EmbeddedOS Ecosystem", "System Architecture" (line 637) and "Product
  Reference Library"; `books.html` 13 download links to product
  repositories' `releases/latest` plus `docs/book` links;
  `hardware-lab.html` six board guides (Raspberry Pi, BeagleBone, STM32,
  NXP, ESP32, SiFive);
  `flow.html` "EoS Platform Flow", "Runtime Architecture", "CI/CD
  Pipeline" and "Hardware Targets" (lines 136, 184, 204, 219).
- **Internal structure:** each page has a `nav.navbar` and a `footer`
  placeholder that [js/site-chrome.js](../../js/site-chrome.js) fills, an
  `#eos-search-overlay` block, and loads `/js/site-chrome.js`,
  `js/search.js`, `js/animations.js` and `js/ebot-chat.js`. Three pages
  carry JSON-LD (`application/ld+json`): `index.html` and both stacks
  pages.
- **Dependencies:** Google Fonts stylesheets; book covers from
  `raw.githubusercontent.com/embeddedos-org/<repo>/master` in
  `books.html`; `index.html` line 57 references
  `googletagmanager.com/gtag/js?id=G-XXXXXXXXXX` (a placeholder ID).
- **Tests:** the Python suites (subsystem 12) assert markup substrings;
  the Playwright specs load the pages listed in their `PAGES` arrays.
- **Design note:** the "System Architecture" section of `index.html`
  ("How all 13 EmbeddedOS repositories work together") and the "Runtime
  Architecture" and "CI/CD Pipeline" sections of `flow.html` (gates "G1
  Test All 15 Repos", "G2 Cross-Compile 3 Archs", "G3 EoSim 21 Boards")
  are public architecture depictions that differ from the organisation
  layer, zone and gate model (gap ORG-GAP-21).

### 3. Documentation hub

- **Path:** [docs/index.html](../../docs/index.html) and twelve
  `docs/e*.html` files (for example [docs/eos.html](../../docs/eos.html)).
- **Responsibility:** product card hub.
- **Public interface:** `/docs/`. Each card has an "API Reference" button
  (for example `docs/index.html` line 56, `href="eos.html"`).
- **Internal structure:** every `docs/e*.html` file is 20 lines with
  `<meta http-equiv="refresh" content="0; url=/docs/">` and a
  `window.location.replace('/docs/')` call, so each "API Reference"
  button returns to the hub. `docs/index.html` line 154 holds an inline
  `EosSearch` page list instead of loading `js/search.js`.
- **Dependencies:** `js/site-chrome.js`, `../style.css`.
- **Tests:** `test_no_broken_internal_links` in
  [tests/unit/test_unit_core.py](../../tests/unit/test_unit_core.py)
  (fails at this commit; see [ERROR-HANDLING.md](ERROR-HANDLING.md)).
- **Design note:** register entry F12 (eDocs) asks for versioned API
  references; this hub links none (gap ORG-GAP-29).

### 4. App catalogue page

- **Path:** [eApps/index.html](../../eApps/index.html) and seven SVG icons
  in [eApps/icons/](../../eApps/icons/).
- **Responsibility:** EoSim play page, EoStudio and eBrowser summaries,
  downloads by platform.
- **Public interface:** `/eApps/` with anchors `#games`, `#extension` and
  `#cli`; 23 `sim-card` entries; download rows that link to
  `github.com/embeddedos-org/eApps/releases/latest`.
- **Internal structure:** one HTML file with an inline script (line 498).
- **Dependencies:** `js/site-chrome.js`, `../style.css`, eApps releases.
- **Tests:** the Python suites read it as text through their page lists.

### 5. Stacks pages

- **Path:** [stacks/index.html](../../stacks/index.html),
  [stacks/eai-edge.html](../../stacks/eai-edge.html).
- **Responsibility:** describe the `eai-edge` profile and two roadmap
  profiles.
- **Public interface:** `/stacks/` and `/stacks/eai-edge.html`.
- **Internal structure:** `eai-edge.html` holds a component table with
  pins `v0.1.0` for eNI, eIPC and eAI (lines 117 to 119), a quick-start
  block that clones `embeddedos-stack` and passes `-DEFAB_PIN_*` CMake
  options (line 145), and JSON-LD.
- **Dependencies:** restates embeddedos-stack data by hand (EC08 subject
  matter; ADR-203 ratification row for this repository).
- **Tests:** none specific; the canon check and the Python suites scan
  them.

```mermaid
flowchart TB
  STKREPO["embeddedos-stack manifests/eai-edge.yml"]
  IDXP["stacks/index.html"]
  EDGE["stacks/eai-edge.html"]
  PINS["Pin table: v0.1.0 for eNI, eIPC, eAI"]
  QS["Quick start: clone, cmake -DEFAB_PIN_*"]
  LD["JSON-LD description"]
  STKREPO -.->|"copied by hand"| PINS
  EDGE --> PINS
  EDGE --> QS
  EDGE --> LD
  IDXP -->|"links"| EDGE
```

Caption: current state of the stacks pages. The dotted edge is a manual
copy; no generator exists in this repository.

### 6. Site chrome and scripts

- **Path:** [js/site-chrome.js](../../js/site-chrome.js) (banner "v4.0",
  458 lines), [js/search.js](../../js/search.js),
  [js/ebot-chat.js](../../js/ebot-chat.js),
  [js/animations.js](../../js/animations.js).
- **Responsibility:** one navigation and footer for every page; page
  search; a keyword answer widget; scroll effects.
- **Public interface:** `site-chrome.js` data tables `NAV_ITEMS` (line
  10) and `FOOTER_COLS` (line 67); builders `buildNav`, `buildFooter`,
  `buildEBot`, `buildScrollTop` and `buildSearch`, called from `init()`
  (line 445). `search.js` global `EosSearch` with a 22-entry `pages`
  index and recent searches stored under the `localStorage` key
  `eos_recent_searches` (line 31, at most five). `ebot-chat.js` a
  22-entry `KB` table matched by `findAnswer()` (line 32), with no
  network request. `animations.js` `initScrollReveal`, `initScrollTop`,
  `initActiveNav` and `initStagger`.
- **Internal structure:** each file is an IIFE. `site-chrome.js` and
  `ebot-chat.js` both create `#ebot-fab`; each checks for an existing
  element first (`site-chrome.js` line 331; `ebot-chat.js` comment from
  line 70). `site-chrome.js` builds a `#search-overlay` shell;
  `search.js` drives the page's own `#eos-search-overlay`.
- **Dependencies:** browser DOM only.
- **Tests:** `TestJavaScriptUnit` in
  [tests/unit/test_unit_core.py](../../tests/unit/test_unit_core.py) and
  `TestJSHTMLIntegration` in
  [tests/integration/test_integration.py](../../tests/integration/test_integration.py)
  assert source substrings; two of them expect `function inject` and
  `detectActive`, which `site-chrome.js` v4.0 no longer contains.

```mermaid
sequenceDiagram
  participant B as Browser
  participant P as Page HTML
  participant C as site-chrome.js
  participant S as search.js
  participant E as ebot-chat.js
  participant A as animations.js
  B->>P: GET page
  P->>C: script /js/site-chrome.js
  C->>P: init builds nav, footer, eBot, scroll-top, search shell
  P->>S: script js/search.js
  S->>P: bind eos-search-overlay and the slash and Escape keys
  P->>E: script js/ebot-chat.js
  E->>P: skip widget when ebot-fab exists
  P->>A: script js/animations.js
  A->>P: reveal, reuse scroll-top, active nav, stagger
```

Caption: current page-load order for the eight root pages and both stacks
pages (script tags in those files).

### 7. Styles and media

- **Path:** [style.css](../../style.css) (841 lines; imports Google Fonts
  on line 7), [images/](../../images/) (brand, hero, products, sections),
  [favicon.ico](../../favicon.ico), `docs/videos/` (two MP4 files),
  `docs/screenshots/` (eleven PNG files) and `docs/book/cover.png`.
- **Responsibility:** presentation and media.
- **Internal structure:** 36 media files total 81,195,457 bytes, which is
  99 percent of the 81,969,841 bytes in the tree at 01ec5a5
  (`git ls-tree -r -l 01ec5a5`). Eight `images/**/*_original.png` files
  sit beside their resized copies.
- **Tests:** `TestFileSizeBudgets` and `TestImageOptimization` in
  [tests/performance/test_performance_benchmarks.py](../../tests/performance/test_performance_benchmarks.py).

### 8. Hosting and search metadata

- **Path:** [sitemap.xml](../../sitemap.xml) (34 URLs, all on
  `https://embeddedos-org.github.io/`), [robots.txt](../../robots.txt)
  (allow all; sitemap on the same origin) and [_headers](../../_headers)
  (response header declarations for hosts that read this format).
- **Responsibility:** tell crawlers and a host about the portal origin.
  Every URL names the embeddedos-org.github.io origin, not this
  repository.
- **Tests:** `TestSitemapUnit` in
  [tests/unit/test_unit_core.py](../../tests/unit/test_unit_core.py);
  `TestSecurityHeaders` in
  [tests/security/test_security.py](../../tests/security/test_security.py).

### 9. Wiki snapshot

- **Path:** [docs/wiki/](../../docs/wiki/) (Home, Getting-Started,
  Development, Security, FAQ and `_Sidebar`).
- **Responsibility:** versioned review copy of the published Wiki
  (AGENTS.md change rules).
- **Internal structure:** generated pages; `Home.md` records the inspected
  source commit `3ac56c840574`.
- **Tests:** `test_versioned_wiki_matches_exact_published_pages` and
  `test_wiki_page_links_resolve_under_github_wiki_convention` in
  [tests/governance/test_community_governance.py](../../tests/governance/test_community_governance.py)
  (SHA-256 per page in `WIKI_HASHES`).
- **Design note:** `Development.md` lists `cmake` build commands from the
  eos and eBoot READMEs as this repository's test commands (gap
  ORG-GAP-28).

### 10. Canon check

- **Path:**
  [scripts/check-product-canon.py](../../scripts/check-product-canon.py).
- **Responsibility:** fail on forbidden product names and counts.
- **Public interface:** `main() -> int`; exit 0 or 1; prints `Scanning N
  file(s)`, then `OK` or `FOUND n forbidden reference(s)`.
- **Internal structure:** `FORBIDDEN` (twelve regular expressions, for
  example `\b15 [Pp]roducts\b` with the reason "canonical is 13"),
  `EXPECTED_AT_LEAST_ONCE` (empty), `SCAN_EXTS = {'.html', '.md'}`,
  `EXCLUDE_DIR_NAMES` and `EXCLUDE_PATH_FRAGMENTS` (which includes
  `CHANGELOG.md`).
- **Dependencies:** Python standard library.
- **Tests:** none of its own; run by
  [check-canon.yml](../../.github/workflows/check-canon.yml). A local run
  on a clean export of 01ec5a5 printed "Scanning 56 file(s)" and "OK: no
  canonical-list violations." with exit 0.

### 11. Deploy minifier

- **Path:** [scripts/build-deploy.py](../../scripts/build-deploy.py).
- **Responsibility:** prepare a deploy branch.
- **Internal structure:** `minify_css`, `minify_js` and `minify_html`
  (regular-expression rewrites) applied in place to every `.css`, `.js`
  and `.html` file outside `node_modules`, then `shutil.rmtree` of
  `tests`, `test-screenshots` and `.github`.
- **Tests:** none. No workflow runs it; README "Quick start" says to run
  it only on a throwaway deploy branch.

### 12. Python test suites

- **Path:** eleven directories under [tests/](../../tests/), the README
  runner [tests/run_all_tests.py](../../tests/run_all_tests.py) and the CI
  runner [run_all_tests.py](../../run_all_tests.py).
- **Responsibility:** static checks: each suite reads files under
  `SITE_ROOT` as text and asserts substrings, structure or sizes. No
  `unittest` suite starts a browser or a server.
- **Public interface:** `CATEGORIES` in `tests/run_all_tests.py` (nine
  labels; `tests.functional.test_functional_e2e` is listed twice, as
  "Functional" and "E2E"); `run_category()` returns run, failures,
  errors, skipped and elapsed. The root runner calls `unittest discover`
  four times (`tests`, `tests/functional`, `tests/performance` and
  `tests/simulation`).

| Suite | Path | Test methods | Classes (examples) | Run by |
| --- | --- | --- | --- | --- |
| Unit | [tests/unit/test_unit_core.py](../../tests/unit/test_unit_core.py) | 67 | `TestHTMLStructure`, `TestCSSUnit`, `TestJavaScriptUnit`, `TestSitemapUnit`, `TestPackageJsonUnit` | both runners |
| Integration | [tests/integration/test_integration.py](../../tests/integration/test_integration.py) | 38 | `TestCSSHTMLIntegration`, `TestNavCSSIntegration` | both runners |
| Functional and E2E | [tests/functional/test_functional_e2e.py](../../tests/functional/test_functional_e2e.py) | 50 | `TestFunctionalNavigation`, `TestFunctionalAllPages` | both runners |
| Security | [tests/security/test_security.py](../../tests/security/test_security.py) | 16 | `TestExternalLinkSafety`, `TestSecurityHeaders` | both runners |
| Performance | [tests/performance/test_performance_benchmarks.py](../../tests/performance/test_performance_benchmarks.py) | 19 | `TestFileSizeBudgets`, `TestPageResourceCount` | both runners |
| Smoke | [tests/smoke/test_smoke.py](../../tests/smoke/test_smoke.py) | 22 | `TestCriticalFilesSmoke` | both runners |
| Regression | [tests/regression/test_regression.py](../../tests/regression/test_regression.py) | 20 | `TestNavRegressions`, `TestCSSRegressions` | both runners |
| UI and UX | [tests/ui_ux/test_ui_ux.py](../../tests/ui_ux/test_ui_ux.py) | 46 | `TestResponsiveDesign`, `TestInteractionPatternsUI` | both runners |
| Acceptance | [tests/acceptance/test_acceptance.py](../../tests/acceptance/test_acceptance.py) | 36 | `TestSEOAcceptance`, `TestProductShowcaseAcceptance` | root runner only |
| Governance | [tests/governance/test_community_governance.py](../../tests/governance/test_community_governance.py) | 6 | `CommunityGovernanceTest` | root runner only (needs PyYAML) |
| Simulation | [tests/simulation/](../../tests/simulation/) | 1 | `TestEmbeddedOsGitHubIoSimulation` | root runner only |

The simulation directory also holds
[test_playwright_simulation.py](../../tests/simulation/test_playwright_simulation.py)
and
[test_mobile_full_simulation.py](../../tests/simulation/test_mobile_full_simulation.py).
They define no `unittest` test case; they are `asyncio` scripts with a
`__main__` entry that drive Python Playwright against
`http://localhost:8777`, a different port from the `npm run serve` port
8080. The single `unittest` method in
[test_emulation_simulation.py](../../tests/simulation/test_emulation_simulation.py)
asserts `True` (gap ORG-GAP-30).

```mermaid
flowchart LR
  RR["tests/run_all_tests.py"]
  CR["run_all_tests.py (root)"]
  CI["ci.yml"]
  U["unit"]
  I["integration"]
  F["functional, listed twice"]
  S["security, performance, smoke"]
  R["regression, ui_ux"]
  A["acceptance"]
  G["governance"]
  SIM["simulation"]
  RR --> U
  RR --> I
  RR --> F
  RR --> S
  RR --> R
  CR -->|"discover tests"| U
  CR --> I
  CR --> F
  CR --> S
  CR --> R
  CR --> A
  CR --> G
  CR -->|"discover tests/simulation"| SIM
  CI -->|"python3 run_all_tests.py"| CR
```

Caption: which runner reaches which suite at 01ec5a5. The README names
`tests/run_all_tests.py`; `ci.yml` calls the root runner.

### 13. Browser test suites

- **Path:** [tests/accessibility.spec.js](../../tests/accessibility.spec.js),
  [tests/links.spec.js](../../tests/links.spec.js),
  [tests/performance.spec.js](../../tests/performance.spec.js),
  [tests/responsive.spec.js](../../tests/responsive.spec.js),
  [tests/seo.spec.js](../../tests/seo.spec.js) and
  [playwright.config.js](../../playwright.config.js).
- **Responsibility:** check served pages in Chromium.
- **Public interface:** npm scripts `test`, `test:chromium`, `test:links`,
  `test:seo`, `test:perf`, `test:a11y` and `test:responsive`
  ([package.json](../../package.json)). Each spec reads
  `process.env.BASE_URL || 'http://localhost:8080'`.
- **Internal structure:** `testMatch: '*.spec.js'`, one project
  `chromium`, a `webServer` that runs `npx http-server . -p 8080 -s`, and
  `retries: process.env.CI ? 2 : 0`.
- **Tests:** these are the tests; no workflow runs them (gap ORG-GAP-13).

### 14. CI workflows

- **Path:** [.github/workflows/](../../.github/workflows/).
- **Responsibility:** checks on push and pull request, a weekly crawl, a
  pull-request policy and release-branch sync. Jobs, triggers and
  commands are tabled in
  [EXECUTION-FLOW.md](EXECUTION-FLOW.md#build-test-and-release-flow).
- **Tests:** the governance test parses
  [linked-issue.yml](../../.github/workflows/linked-issue.yml) with
  `yaml.safe_load` and checks its trigger, pin and permissions.

```mermaid
flowchart LR
  PUSH["push"] --> CIW["ci.yml"]
  PR["pull_request"] --> CIW
  PUSH --> CQ["codeql.yml"]
  PR --> CQ
  CRON1["cron Monday 05:30"] --> CQ
  MD["push or PR touching md"] --> LR["lint-readme.yml"]
  HM["push or PR touching html or md"] --> CC["check-canon.yml"]
  PR --> LI["linked-issue.yml"]
  CRON2["cron Monday 06:00"] --> HC["health-check.yml"]
  TAG["tag vX.Y.Z"] --> SR["sync-release-branch.yml"]
  LI --> POL[".github linked-issue-policy.yml"]
  HC --> WWW["www.embeddedos.org"]
  HC --> PROF["github.com/embeddedos-org"]
  SR --> REL["release branch"]
```

Caption: current triggers and targets of the seven workflow files.

### 15. Contribution intake templates

- **Path:**
  [.github/PULL_REQUEST_TEMPLATE.md](../../.github/PULL_REQUEST_TEMPLATE.md),
  [.github/ISSUE_TEMPLATE/config.yml](../../.github/ISSUE_TEMPLATE/config.yml)
  and [.github/dependabot.yml](../../.github/dependabot.yml).
- **Responsibility:** pull-request form with a required "Closing issue"
  section (`Fixes #ISSUE_NUMBER`); issue routing; Actions updates.
- **Internal structure:** `config.yml` sets `blank_issues_enabled: false`
  and six contact links that route reports to eos, eBoot,
  embeddedos-org.github.io, eApps, eos Discussions and this repository's
  `SECURITY.md`. `dependabot.yml` enables `github-actions` weekly; the
  npm and pip entries are comments.
- **Tests:**
  `test_pull_request_template_requires_same_repository_closing_issue` in
  the governance test.

### 16. Community and policy files

- **Path:** [CONTRIBUTING.md](../../CONTRIBUTING.md),
  [CODE_OF_CONDUCT.md](../../CODE_OF_CONDUCT.md),
  [SECURITY.md](../../SECURITY.md), [LICENSE](../../LICENSE) (MIT),
  [CITATION.cff](../../CITATION.cff) (version 3.0.0) and
  [CHANGELOG.md](../../CHANGELOG.md) (entries 3.0.0 and 3.0.1).
- **Responsibility:** contribution routing, conduct, disclosure, licence,
  citation and history.
- **Design note:** the changelog entries describe workflows and artifacts
  that do not exist at this commit (gap ORG-GAP-19).

### 17. Contributor and agent rules

- **Path:** [AGENTS.md](../../AGENTS.md) (repository guidance) and a
  generated rule set marked `<!-- generated: eos-ai-scaffold -->`:
  [CLAUDE.md](../../CLAUDE.md), [MODES.md](../../MODES.md),
  [ORCHESTRATION.md](../../ORCHESTRATION.md),
  [HANDOFF.md](../../HANDOFF.md), [TASKS.md](../../TASKS.md),
  [MEMORY.md](../../MEMORY.md), [VERIFY.md](../../VERIFY.md),
  [QUALITY.md](../../QUALITY.md), [TESTING.md](../../TESTING.md),
  [SECURITY-STANDARDS.md](../../SECURITY-STANDARDS.md) and ten role
  briefs in [.ai/](../../.ai/) (architect, backend, docs, frontend,
  performance, planner, release, reviewer, security, testing).
- **Responsibility:** change rules, evidence states (`PASS`, `FAIL`,
  `NOT RUN` and `UNKNOWN` in `VERIFY.md`), a routing table and a
  precedence order (`CLAUDE.md`), a task ledger and a decision log.
- **Internal structure:** the `CLAUDE.md` "Routing" table points each
  activity to one file; "Precedence" orders the user instruction,
  `CLAUDE.md`, the topic file and the role brief.
- **Design note:** the organisation architecture (section 14) keeps one
  canonical standards set in `.github` and lets each repository keep only
  its own AGENTS, MEMORY and TASKS files; this repository carries the
  full generated set (gap ORG-GAP-22). Each file is reconciled in
  [README.md](README.md#in-repository-design-documents-reconciled).

### 18. Quality configuration

- **Path:** [codecov.yml](../../codecov.yml) (project and patch target 100
  percent), [.coveragerc](../../.coveragerc) (`fail_under = 100`),
  [.markdownlint.yml](../../.markdownlint.yml) (MD013 at 80 columns with
  tables exempt; MD060 consistent) and [.gitignore](../../.gitignore).
- **Responsibility:** declare coverage targets and lint rules.
- **Design note:** no workflow measures coverage (gap ORG-GAP-18), and
  [TESTING.md](../../TESTING.md) states a 95 percent target for new code,
  which differs from the 100 percent in these files.

### 19. Architecture set

- **Path:** [docs/architecture/](README.md).
- **Responsibility:** this set, in the eight-file layout of the
  organisation template.
- **Tests:** `lint-readme.yml` lints every `*.md` file outside
  `docs/wiki`, so it covers this directory.

## Extension points

- A new navigation entry goes into `NAV_ITEMS` in
  [js/site-chrome.js](../../js/site-chrome.js) (AGENTS.md change rules).
- A new forbidden name or count goes into `FORBIDDEN` in
  [scripts/check-product-canon.py](../../scripts/check-product-canon.py).
- A new Python test category goes into `CATEGORIES` in
  [tests/run_all_tests.py](../../tests/run_all_tests.py); the root runner
  picks up any `test_*.py` file under `tests/` by discovery.
- A new Playwright spec is a `tests/*.spec.js` file (`testMatch` in
  [playwright.config.js](../../playwright.config.js)).
- A new search entry goes into `pages` in
  [js/search.js](../../js/search.js) and, for the hub, into the inline
  list in `docs/index.html`.

## Current state

The nineteen subsystems above exist at this commit. Two test runners exist
and reach different suites; 27 distinct Python test methods fail, most of
them asserting navigation markup that `js/site-chrome.js` v4.0 no longer
produces (see
[ERROR-HANDLING.md](ERROR-HANDLING.md#pass-fail-and-not-run)). The canon
check hard-codes canonical counts of 13 products and 14 books.

## Target state (v10.2.1)

- Component ownership is named, with at least two CODEOWNERS for any
  repository in the first profile (open decision 7). This repository is
  not in a profile.
- Counts and repository lists derive from the single inventory (open
  decision 1, EI01) rather than from constants.
- Stack and compatibility pages are generated from embeddedos-stack
  (ADR-203 ratification row) or leave the repository.
- If the portal copy is retired (adoption map row), subsystems 2 to 8 and
  11 to 13 leave this repository; subsystems 1, 9 and 14 to 17 need a
  recorded home first (gap ORG-GAP-24).
- The repository keeps only its own AGENTS, MEMORY and TASKS files and
  refers to the `.github` standards set (organisation architecture,
  section 14).

## Gaps

| ID | Gap | Evidence | Tracked by |
| --- | --- | --- | --- |
| ORG-GAP-05 | Canonical product and book counts are constants in the canon check, not derived from the inventory | `FORBIDDEN` list in `scripts/check-product-canon.py`; open decision 1 | EI01 |
| ORG-GAP-06 | No CODEOWNERS file; component owners undefined | No `CODEOWNERS` in root, `.github/` or `docs/`; end-to-end flow blocker 14 | EI01 (open decision 7) |
| ORG-GAP-07 | Two divergent Python test runners; CI calls a different runner from the README | `run_all_tests.py`; `tests/run_all_tests.py`; `ci.yml` | [embeddedos-org#29](https://github.com/embeddedos-org/embeddedos-org/issues/29) |
| ORG-GAP-21 | Public architecture depictions differ from the organisation model: `index.html` "System Architecture" shows 13 repositories in one stack; `flow.html` "Runtime Architecture" shows no zones, and its "CI/CD Pipeline" names gates G1 to G3 with meanings that collide with the organisation gates G0 to G9 | `index.html` line 637; `flow.html` lines 184 and 204; ADR-201; ADR-207; glossary row G0-G9 | tracked in [embeddedos-org#29](https://github.com/embeddedos-org/embeddedos-org/issues/29) |
| ORG-GAP-22 | The generated AI-agent standards set is duplicated here, while the organisation architecture keeps one standards set in `.github` and only AGENTS, MEMORY and TASKS per repository; no backlog item carries that rule | `CLAUDE.md`, `MODES.md`, `ORCHESTRATION.md`, `HANDOFF.md`, `VERIFY.md`, `QUALITY.md`, `TESTING.md`, `SECURITY-STANDARDS.md` and `.ai/` (10 files), all marked `generated: eos-ai-scaffold`; architecture.md section 14; no matching item in `ecosystem-backlog.yaml` | tracked in [embeddedos-org#29](https://github.com/embeddedos-org/embeddedos-org/issues/29) |
| ORG-GAP-28 | The wiki snapshot's Development page lists `cmake` commands from other repositories as this repository's test commands, with an older inspected commit | `docs/wiki/Development.md` "Documented test commands"; `docs/wiki/Home.md` "Inspected source commit" | tracked in [embeddedos-org#29](https://github.com/embeddedos-org/embeddedos-org/issues/29) |
| ORG-GAP-29 | Every "API Reference" button of the documentation hub leads to a redirect stub that returns to the hub; no API reference exists in the copy (register F12) | `docs/index.html` line 56; `docs/e*.html` meta refresh to `/docs/` (12 files); `sitemap.xml` lists the stubs | tracked in [embeddedos-org#29](https://github.com/embeddedos-org/embeddedos-org/issues/29) |

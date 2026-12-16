# embeddedos-org: data flow

- Status: Proposed
- Last verified against: master at 01ec5a5
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Data objects and formats

| Object | Format | Where | Source of the data |
| --- | --- | --- | --- |
| Repository index | Markdown tables (five groups, 30 rows) | [README.md](../../README.md) "Repository index" | Hand-written from a GitHub listing of 2026-12-11 |
| Site pages | HTML5, CSS, JavaScript | Root `*.html`, [docs/](../../docs/), [stacks/](../../stacks/), [eApps/](../../eApps/) | Hand-written |
| Structured page data | JSON-LD in `<script type="application/ld+json">` | [index.html](../../index.html), [stacks/index.html](../../stacks/index.html), [stacks/eai-edge.html](../../stacks/eai-edge.html) | Hand-written |
| Stack description | HTML table with version pins (`v0.1.0` for eNI, eIPC, eAI) and CMake options | [stacks/eai-edge.html](../../stacks/eai-edge.html) lines 117 to 119 and 145 | Hand-written restatement of embeddedos-stack data (EC08 subject matter) |
| Hardware facts | HTML board guides and target lists | [hardware-lab.html](../../hardware-lab.html), [flow.html](../../flow.html) "Hardware Targets" | Hand-written (EC02 subject matter) |
| Navigation and footer model | JavaScript arrays `NAV_ITEMS`, `FOOTER_COLS` | [js/site-chrome.js](../../js/site-chrome.js) lines 10 and 67 | Hand-written |
| Search index | JavaScript array of `{t, u, d, k}` (22 entries) | [js/search.js](../../js/search.js); inline copy in [docs/index.html](../../docs/index.html) line 154 | Hand-written |
| Answer table | JavaScript array `KB` of `{q: [...], a: '...'}` (22 entries) | [js/ebot-chat.js](../../js/ebot-chat.js) line 5 | Hand-written |
| Recent searches | JSON array of page titles, at most five | Browser `localStorage` key `eos_recent_searches` ([js/search.js](../../js/search.js) line 31) | Visitor input |
| Sitemap | XML sitemap, 34 `<loc>` entries | [sitemap.xml](../../sitemap.xml) | Hand-written; all URLs on `embeddedos-org.github.io` |
| Crawler and host hints | `robots.txt`; `_headers` (path block with header lines) | [robots.txt](../../robots.txt), [_headers](../../_headers) | Hand-written |
| Wiki snapshot | Markdown, six pages | [docs/wiki/](../../docs/wiki/) | Copied from the GitHub Wiki; SHA-256 values in `WIKI_HASHES` of [tests/governance/test_community_governance.py](../../tests/governance/test_community_governance.py) |
| Media | PNG, MP4, ICO, SVG | [images/](../../images/), `docs/videos/`, `docs/screenshots/`, `docs/book/`, [eApps/icons/](../../eApps/icons/) | Committed binaries |
| Canon rules | Python list of `(regex, reason)` tuples | `FORBIDDEN` in [scripts/check-product-canon.py](../../scripts/check-product-canon.py) | Hand-written |
| Test output | Console text; Playwright `github` and `line` reporters on CI | stdout of [tests/run_all_tests.py](../../tests/run_all_tests.py); [playwright.config.js](../../playwright.config.js) `reporter` | Generated per run; not stored |
| Release-branch summary | Markdown written to `$GITHUB_STEP_SUMMARY` | [sync-release-branch.yml](../../.github/workflows/sync-release-branch.yml) "Summary" step | Generated per tag push |

No cross-repository contract format (EC01 to EC19) is produced or parsed by
this repository. The stacks and hardware pages carry EC08 and EC02 subject
matter as prose, not as contract records.

## Flow diagram

```mermaid
flowchart LR
  GHL["GitHub repository listing"]
  WIKI["GitHub Wiki"]
  STK["embeddedos-stack manifests"]
  PRODREL["Product repo releases and docs/book"]
  IDX["README.md index"]
  SNAP["docs/wiki snapshot"]
  STP["stacks pages"]
  BOOKS["books.html"]
  JS["search index and KB arrays"]
  LS["visitor localStorage"]
  TEST["tests and canon check"]
  OUT["CI log, not stored"]
  GHL -->|"copied by hand"| IDX
  WIKI -->|"copied by hand"| SNAP
  STK -->|"restated by hand"| STP
  PRODREL -->|"linked: releases/latest"| BOOKS
  JS -->|"saveRecent"| LS
  IDX --> TEST
  SNAP -->|"SHA-256 compare"| TEST
  STP --> TEST
  TEST --> OUT
```

Caption: current state. Every inbound arrow into the repository is a manual
copy; no generator exists in this repository.

## Flow-matrix rows

The baseline flow matrix (`baseline/flow-matrix.csv`) describes flows
between trust zones. This repository has no runtime component, so it
produces and carries no flow. Its CI identity runs in zone Z5, which makes
three rows relevant.

| Flow | Source to destination | Required authority or constraint | Negative acceptance | This repository |
| --- | --- | --- | --- | --- |
| flow F24 | Z5 CI to Z5 independent signer (candidate and evidence) | Source digest, tests, role separation | Unapproved candidate rejected; no key export | not applicable: no candidate or evidence record is produced ([.github/workflows/](../../.github/workflows/)) |
| flow F25 | Z5 independent signer to Z6 artifact service (release) | Signed manifest and actual artifact digest | Consumer verification failure | not applicable: no artifact is published; tags only move the `release` branch |
| flow F31 | Z5 coding agent or CI identity to Z5 production signing key (forbidden) | DENY | Attempt to self-sign or self-approve rejected | must deny; no signing key or signing step exists here (see [SECURITY-ARCHITECTURE.md](SECURITY-ARCHITECTURE.md#forbidden-flows-to-deny)) |

Flows F01 to F23, F26 to F30 and F32 to F34 are not applicable: their
sources and destinations are runtime zones Z0 to Z4 and Z6.

## Persistence

- All content is persisted as files in git. No database, cache or artifact
  store is used, and no workflow uploads artifacts
  ([.github/workflows/](../../.github/workflows/)).
- The only runtime store is the visitor's browser `localStorage` key
  `eos_recent_searches` ([js/search.js](../../js/search.js) functions
  `getRecent` and `saveRecent`).
- Committed media dominate the repository: 36 files under `images/`,
  `docs/videos/`, `docs/screenshots/` and `docs/book/` total 81,195,457
  bytes of the 81,969,841 bytes in the tree (`git ls-tree -r -l
  01ec5a5`). The largest single file is
  `docs/videos/embeddedos-org_github_io_marketing.mp4` (15,244,520 bytes).
- Playwright and Python simulation output directories (`test-results/`,
  `playwright-report/`, `test-screenshots/`) are ignored by
  [.gitignore](../../.gitignore).

## Provenance and evidence records produced

None. The repository produces no ADR-205 provenance or signing record and no
ADR-208 typed evidence record. Test results exist only in CI logs, and the
`ci.yml` job reports success whatever the test outcome (see
[ERROR-HANDLING.md](ERROR-HANDLING.md#pass-fail-and-not-run)). The README
"Status" and "Quick start" tables record results of local runs by hand.

## Current state

Inbound data is copied by hand, as shown above. The stacks pages pin
`eai-edge` components at v0.1.0
([stacks/eai-edge.html](../../stacks/eai-edge.html)), while open decision 2
records that the composer itself has two disagreeing pins (v0.1.0 and
v3.0.0). Version strings for the site differ between files: `v1.0.0` in
the navigation ([js/site-chrome.js](../../js/site-chrome.js) line 137),
`v4.0` in the same file's banner, 3.0.1 in
[package.json](../../package.json) and 3.0.0 in
[CITATION.cff](../../CITATION.cff) (EI35).

## Target state (v10.2.1)

- Stack and compatibility pages are generated from embeddedos-stack
  manifests, with links to `embeddedos-stack/blob/master` (ADR-203
  ratification table, row for this repository; EC08).
- Hardware facts shown publicly come from target capability records (EC02)
  once EI29 gives portal use of hardware facts a contract row.
- Repository lists derive from the single inventory (open decision 1,
  EI01).
- Public status statements use the organisation maturity scale and link
  evidence (EI16 acceptance criteria; register V1032).
- Committed large media are removed with owner approval (EI18 acceptance
  criteria, which name other repositories today).

## Gaps

| ID | Gap | Evidence | Tracked by |
| --- | --- | --- | --- |
| ORG-GAP-08 | Stacks pages hand-write stack composition and pins instead of generating them from embeddedos-stack (EC08) | `stacks/eai-edge.html`, `stacks/index.html`; ADR-203 consequences and ratification table | EI01 |
| ORG-GAP-16 | The design does not say whether this repository is a "portal" consumer of EC02, EC06 and EC08, or only content pending merge or retirement | `contract-index.csv` consumer "portals"; organisation architecture ownership row for embeddedos-org | [embeddedos-org#29](https://github.com/embeddedos-org/embeddedos-org/issues/29) |
| ORG-GAP-31 | About 81 MB of committed media (99 percent of the tree) is not in the EI18 list of repositories whose large media must be removed with owner approval | `git ls-tree -r -l 01ec5a5` (36 media files, 81,195,457 bytes); EI18 acceptance criteria name eos-health, EoStudio and eDB only | tracked in [embeddedos-org#29](https://github.com/embeddedos-org/embeddedos-org/issues/29) |

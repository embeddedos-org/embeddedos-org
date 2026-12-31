# embeddedos-org: system overview

- Status: Proposed
- Last verified against: master at 01ec5a5
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Purpose and scope

`embeddedos-org` is the organisation landing index and a static copy of the
developer-portal pages ([README.md](../../README.md), sections "Status" and
"What this repository does"; [AGENTS.md](../../AGENTS.md)). In scope:

- the repository index in [README.md](../../README.md);
- static HTML pages at the root (for example [index.html](../../index.html)
  and [flow.html](../../flow.html)), in [docs/](../../docs/),
  [eApps/](../../eApps/) and [stacks/](../../stacks/), with shared scripts
  in [js/](../../js/);
- the GitHub Wiki snapshot in [docs/wiki/](../../docs/wiki/);
- the organisation community entry points it publishes: this repository's
  Wiki, Discussions and Issues, and the organisation Projects board
  (`COMMUNITY_URLS` in
  [tests/governance/test_community_governance.py](../../tests/governance/test_community_governance.py);
  `NAV_ITEMS` "Community" in [js/site-chrome.js](../../js/site-chrome.js));
- repository automation in [.github/workflows/](../../.github/workflows/),
  including a weekly link crawl of the live website and the organisation
  profile ([health-check.yml](../../.github/workflows/health-check.yml)).

## Out of scope

- Product code. AGENTS.md routes product changes to the product
  repositories.
- The organisation profile page, which is rendered from `profile/README.md`
  in `.github` ([README.md](../../README.md), "Where it fits in EoS").
- The organisation inventory. The design states this repository is not the
  inventory; the single inventory authority is open decision 1.
- Stack composition, which belongs to embeddedos-stack (ADR-203).
- Hosting. GitHub Pages is not configured for this repository (README
  "Status"); every URL in [sitemap.xml](../../sitemap.xml) names the
  embeddedos-org.github.io origin.

## Context diagram

```mermaid
flowchart TB
  subgraph ORGREPO["embeddedos-org repository"]
    IDX["README.md (repository index)"]
    SITE["Static pages, js, style.css"]
    WIKI["docs/wiki (wiki snapshot)"]
    CI[".github/workflows"]
  end
  VIS["Visitors on github.com"]
  DEV["Contributors"]
  GHO[".github (reusable linked-issue policy)"]
  WWW["www.embeddedos.org (live site)"]
  PROFILE["github.com/embeddedos-org (org profile)"]
  GHW["GitHub Wiki of this repository"]
  DISC["Discussions and Issues of this repository"]
  PRODS["Product repositories"]
  IO["embeddedos-org.github.io (origin named by sitemap)"]
  STK["embeddedos-stack"]
  VIS --> IDX
  IDX -->|"links"| PRODS
  SITE -->|"community links"| DISC
  SITE -->|"canonical URLs"| IO
  STK -.->|"pins copied by hand"| SITE
  DEV --> CI
  CI -->|"calls, pinned by SHA"| GHO
  CI -->|"weekly link crawl"| WWW
  CI -->|"weekly link crawl"| PROFILE
  GHW -->|"copied by hand"| WIKI
```

Caption: current state. Solid edges are links or automation present at
01ec5a5; the dotted edge is a manual copy.

## Deployment or build targets

There is no build product. [README.md](../../README.md) states that GitHub
Pages is not configured for this repository, so the static files are a
working copy, not a deployed site. `npm run serve` in
[package.json](../../package.json) serves the files locally on port 8080
for tests; the Python simulation scripts expect port 8777
([tests/simulation/test_playwright_simulation.py](../../tests/simulation/test_playwright_simulation.py)).
[scripts/build-deploy.py](../../scripts/build-deploy.py) minifies files in
place for a throwaway deploy branch; no workflow at this commit runs it.
The only automated write is
[sync-release-branch.yml](../../.github/workflows/sync-release-branch.yml),
which moves the `release` branch to a pushed `vX.Y.Z` tag.

## Unplaced roles

The design places this repository only as "website content pending merge or
retirement". Three roles it carries at this commit have no home in the
design:

| Role | Evidence | Design reference |
| --- | --- | --- |
| Organisation community entry point (Wiki, Discussions, Issues of this repository; Projects board) | `js/site-chrome.js` `NAV_ITEMS` "Community"; `README.md` "Community"; governance test `COMMUNITY_URLS` | No ecosystem design file names a community hub; `.github` `COMMUNITY.md` keeps Wiki sources per repository |
| Live-site and organisation-profile link monitoring | `health-check.yml` crawls `https://www.embeddedos.org` and `https://github.com/embeddedos-org` | End-to-end flow Stage 1 evidence lane names only portal generation; ADR-203 Verification names only an inventory drift check |
| Third copy of the book catalogue | `books.html` (13 `releases/latest` download links) | architecture.md "eBooks" row says the books live on the two portals |

The first two are gaps ORG-GAP-24 and ORG-GAP-25; the book copy is part of
the merge-or-retire decision (ORG-GAP-02).

## Current state

- Static site files, a wiki snapshot and a hand-written repository index are
  present (paths above; subsystem detail in
  [COMPONENT-DESIGN.md](COMPONENT-DESIGN.md#subsystems)).
- Python test suites under [tests/](../../tests/) and Playwright specs
  (`tests/*.spec.js`, [playwright.config.js](../../playwright.config.js))
  exist. A local run of `python3 tests/run_all_tests.py` on a clean export
  of 01ec5a5 reported "TOTAL: 328 tests | 31 failures | 0 errors | 0
  skipped"; the README explains the count (the functional suite runs
  twice; 278 distinct tests, 27 distinct failures).
- Seven workflow files exist under
  [.github/workflows/](../../.github/workflows/).
- The README and stacks pages describe embeddedos-stack as private
  ([README.md](../../README.md), "Organization, build and public sites";
  [stacks/index.html](../../stacks/index.html)). `gh repo view` on
  2026-12-15 reported embeddedos-stack as public, matching the EI01
  v10.2.1 amendment.
- The landing README lists the organisation repositories by hand, "as
  listed by GitHub on 2026-12-11".

## Target state (v10.2.1)

- Not an inventory: repository lists are derived from the single inventory
  chosen under open decision 1 (EI01, ADR-203).
- The static portal copy is merged into a portal repository or retired
  (adoption map row; organisation architecture, portals paragraph).
- Stack and compatibility statements are generated from embeddedos-stack
  manifests, not hand-written (ADR-203 consequences).
- Tests pass and CI reports their real result (adoption map row; ADR-208;
  EI28).
- Wording about embeddedos-stack visibility matches the repository (EI01).
- Every role the repository keeps has a recorded home in the design before
  any retirement (ORG-GAP-24, ORG-GAP-25).

## Gaps

| ID | Gap | Evidence | Tracked by |
| --- | --- | --- | --- |
| ORG-GAP-02 | No recorded decision to merge or retire the undeployed portal copy | README "Status" (Pages not configured); adoption map row | [#28](https://github.com/embeddedos-org/embeddedos-org/issues/28) |
| ORG-GAP-03 | README repository index is a hand-written inventory, one of the three competing inventories | README "Repository index"; open decision 1 evidence; ADR-203 context | EI01 |
| ORG-GAP-04 | embeddedos-stack is described as private; GitHub reports it public | README line 128; `stacks/index.html`; `stacks/eai-edge.html`; `gh repo view` | [#28](https://github.com/embeddedos-org/embeddedos-org/issues/28) |
| ORG-GAP-24 | The organisation community entry points published from this repository (its Wiki, Discussions and Issues, and the Projects link) have no home in the design, so a merge-or-retire decision would leave them unplaced | `js/site-chrome.js` `NAV_ITEMS` "Community"; `README.md` "Community"; `tests/governance/test_community_governance.py` `COMMUNITY_URLS`; no mention in `docs/ecosystem/` | tracked in [embeddedos-org#29](https://github.com/embeddedos-org/embeddedos-org/issues/29) |

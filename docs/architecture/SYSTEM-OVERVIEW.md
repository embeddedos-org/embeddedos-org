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
  [eApps/](../../eApps/) and [stacks/](../../stacks/);
- the GitHub Wiki snapshot in [docs/wiki/](../../docs/wiki/);
- repository automation in [.github/workflows/](../../.github/workflows/).

## Out of scope

- Product code. AGENTS.md routes product changes to the product
  repositories.
- The organisation profile page, which is rendered from `profile/README.md`
  in `.github` ([README.md](../../README.md), "Where it fits in EoS").
- The organisation inventory. The design states this repository is not the
  inventory; the single inventory authority is open decision 1.
- Stack composition, which belongs to embeddedos-stack (ADR-203).

## Context diagram

```mermaid
flowchart TB
  subgraph ORGREPO["embeddedos-org repository"]
    IDX["README.md (repository index)"]
    SITE["Static pages (HTML, js, style.css)"]
    WIKI["docs/wiki (wiki snapshot)"]
    CI[".github/workflows"]
  end
  VIS["Visitors on github.com"]
  DEV["Contributors"]
  GHO[".github (reusable linked-issue policy)"]
  WWW["www.embeddedos.org (live site)"]
  GHW["GitHub Wiki of this repository"]
  PRODS["Product repositories"]
  VIS --> IDX
  IDX -->|"links"| PRODS
  DEV --> CI
  CI -->|"calls, pinned by SHA"| GHO
  CI -->|"weekly link crawl"| WWW
  GHW -->|"copied by hand"| WIKI
```

## Deployment or build targets

There is no build product. [README.md](../../README.md) states that GitHub
Pages is not configured for this repository, so the static files are a
working copy, not a deployed site. `npm run serve` in
[package.json](../../package.json) serves the files locally for tests.
[scripts/build-deploy.py](../../scripts/build-deploy.py) minifies files in
place for a throwaway deploy branch; no workflow at this commit runs it.

## Current state

- Static site files, a wiki snapshot and a hand-written repository index are
  present (paths above).
- Python test suites under [tests/](../../tests/) and Playwright specs
  (`tests/*.spec.js`, [playwright.config.js](../../playwright.config.js))
  exist. A local run of `python3 tests/run_all_tests.py` at this commit
  reported 328 tests with 31 failures; the README explains the suite count
  (278 distinct tests, the functional suite runs twice).
- Seven workflow files exist under
  [.github/workflows/](../../.github/workflows/).
- The README and stacks pages describe embeddedos-stack as private
  ([README.md](../../README.md), "Organization, build and public sites";
  [stacks/index.html](../../stacks/index.html)). `gh repo view` on
  2026-12-15 reports embeddedos-stack as public, matching the EI01 v10.2.1
  amendment.
- The landing README lists the organisation repositories by hand, "as
  listed by GitHub on 2026-12-11".

## Target state (v10.2.1)

- Not an inventory: repository lists are derived from the single inventory
  chosen under open decision 1 (EI01, ADR-203).
- The static portal copy is merged into a portal repository or retired
  (adoption map row; organisation architecture, portals paragraph).
- Stack and compatibility statements are generated from embeddedos-stack
  manifests, not hand-written (ADR-203 consequences).
- Tests pass and CI reports their real result (adoption map row; ADR-208).
- Wording about embeddedos-stack visibility matches the repository (EI01).

## Gaps

| ID | Gap | Evidence | Tracked by |
| --- | --- | --- | --- |
| ORG-GAP-02 | No recorded decision to merge or retire the undeployed portal copy | README "Status" (Pages not configured); adoption map row | [#28](https://github.com/embeddedos-org/embeddedos-org/issues/28) |
| ORG-GAP-03 | README repository index is a hand-written inventory, one of the three competing inventories | README "Repository index"; open decision 1 evidence; ADR-203 context | EI01 |
| ORG-GAP-04 | embeddedos-stack is described as private; GitHub reports it public | README line 128; `stacks/index.html`; `stacks/eai-edge.html`; `gh repo view` | [#28](https://github.com/embeddedos-org/embeddedos-org/issues/28) |

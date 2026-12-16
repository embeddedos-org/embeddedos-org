# embeddedos-org: architecture document set

- Status: Proposed
- Last verified against: master at 01ec5a5
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

This directory holds the architecture of the `embeddedos-org` repository in
the eight-file layout of the organisation architecture template. The adoption
map assigns this repository the short variant; under template rule 7 the
depth follows the repository, so every subsystem found at 01ec5a5 has its
own subsection in [COMPONENT-DESIGN.md](COMPONENT-DESIGN.md#subsystems).

## Role in the ecosystem

The adoption map row names the role "Organisation-level repository". The
organisation architecture places it in the EoS Ecosystem product family as
"Website content pending merge or retirement (not the inventory)". The
design assigns it no runtime layer (L1 to L10) and no engineering plane
(EP0 to EP6); backlog item EI30 asks the adoption map to give every
repository a layer or a plane.

The repository describes itself the same way: a landing index plus a static
copy of the developer-portal pages, with no product code
([README.md](../../README.md), section "Status";
[AGENTS.md](../../AGENTS.md)).

```mermaid
flowchart LR
  ORG["embeddedos-org (index and static copy)"]
  GH[".github (org governance, ADR register)"]
  STACK["embeddedos-stack (composer)"]
  IO["embeddedos-org.github.io (portal)"]
  WWW["www.embeddedos.org (website)"]
  PROD["Product repositories"]
  ORG -->|"links to"| PROD
  ORG -->|"calls linked-issue policy"| GH
  ORG -->|"copy of pages from"| IO
  ORG -->|"restates stack data from"| STACK
  ORG -->|"health-check crawls"| WWW
```

Caption: current relationships, taken from [README.md](../../README.md),
[stacks/eai-edge.html](../../stacks/eai-edge.html),
[linked-issue.yml](../../.github/workflows/linked-issue.yml) and
[health-check.yml](../../.github/workflows/health-check.yml).

## Audited maturity

Alpha (Phase 1 audit of 2026-12-15, as printed in the adoption map). This set
makes no other maturity, release or compliance claim.

## Document index

| File | Content |
| --- | --- |
| [SYSTEM-OVERVIEW.md](SYSTEM-OVERVIEW.md) | Purpose, scope, context, targets, unplaced roles |
| [COMPONENT-DESIGN.md](COMPONENT-DESIGN.md) | Nineteen subsystems with interfaces, structure and tests |
| [DATA-FLOW.md](DATA-FLOW.md) | Content objects, formats, stores, flow-matrix rows |
| [DEPENDENCY-GRAPH.md](DEPENDENCY-GRAPH.md) | Pins, external runtime references, neighbours |
| [EXECUTION-FLOW.md](EXECUTION-FLOW.md) | Entry points, workflow jobs, place in diagrams 05, 07, 08 |
| [ERROR-HANDLING.md](ERROR-HANDLING.md) | Exit codes, runner semantics, pass, fail and not run |
| [SECURITY-ARCHITECTURE.md](SECURITY-ARCHITECTURE.md) | Assets, zones, controls, forbidden flows to deny |

### Subsystem coverage

| # | Subsystem | Path | Where described | Status |
| --- | --- | --- | --- | --- |
| 1 | Repository index | `README.md` | [COMPONENT-DESIGN 1](COMPONENT-DESIGN.md#1-repository-index), [DATA-FLOW](DATA-FLOW.md#data-objects-and-formats) | described |
| 2 | Content pages | root `*.html` | [COMPONENT-DESIGN 2](COMPONENT-DESIGN.md#2-content-pages), [EXECUTION-FLOW](EXECUTION-FLOW.md#main-sequence-diagrams) | described |
| 3 | Documentation hub | `docs/index.html`, `docs/e*.html` | [COMPONENT-DESIGN 3](COMPONENT-DESIGN.md#3-documentation-hub) | described |
| 4 | App catalogue page | `eApps/` | [COMPONENT-DESIGN 4](COMPONENT-DESIGN.md#4-app-catalogue-page) | described |
| 5 | Stacks pages | `stacks/` | [COMPONENT-DESIGN 5](COMPONENT-DESIGN.md#5-stacks-pages), [DATA-FLOW](DATA-FLOW.md#data-objects-and-formats) | described |
| 6 | Site chrome and scripts | `js/` | [COMPONENT-DESIGN 6](COMPONENT-DESIGN.md#6-site-chrome-and-scripts), [DATA-FLOW](DATA-FLOW.md#persistence) | described |
| 7 | Styles and media | `style.css`, `images/`, `docs/videos/`, `docs/screenshots/`, `docs/book/` | [COMPONENT-DESIGN 7](COMPONENT-DESIGN.md#7-styles-and-media), [DATA-FLOW](DATA-FLOW.md#persistence) | described |
| 8 | Hosting and search metadata | `sitemap.xml`, `robots.txt`, `_headers` | [COMPONENT-DESIGN 8](COMPONENT-DESIGN.md#8-hosting-and-search-metadata), [SECURITY-ARCHITECTURE](SECURITY-ARCHITECTURE.md#controls-present-today) | described |
| 9 | Wiki snapshot | `docs/wiki/` | [COMPONENT-DESIGN 9](COMPONENT-DESIGN.md#9-wiki-snapshot) | described |
| 10 | Canon check | `scripts/check-product-canon.py` | [COMPONENT-DESIGN 10](COMPONENT-DESIGN.md#10-canon-check), [ERROR-HANDLING](ERROR-HANDLING.md#error-model-and-codes) | described |
| 11 | Deploy minifier | `scripts/build-deploy.py` | [COMPONENT-DESIGN 11](COMPONENT-DESIGN.md#11-deploy-minifier) | described |
| 12 | Python test suites | `tests/*/`, `tests/run_all_tests.py`, `run_all_tests.py` | [COMPONENT-DESIGN 12](COMPONENT-DESIGN.md#12-python-test-suites), [ERROR-HANDLING](ERROR-HANDLING.md#pass-fail-and-not-run) | described |
| 13 | Browser test suites | `tests/*.spec.js`, `playwright.config.js`, `package.json` | [COMPONENT-DESIGN 13](COMPONENT-DESIGN.md#13-browser-test-suites) | described |
| 14 | CI workflows | `.github/workflows/` | [COMPONENT-DESIGN 14](COMPONENT-DESIGN.md#14-ci-workflows), [EXECUTION-FLOW](EXECUTION-FLOW.md#build-test-and-release-flow) | described |
| 15 | Contribution intake templates | `.github/PULL_REQUEST_TEMPLATE.md`, `.github/ISSUE_TEMPLATE/`, `.github/dependabot.yml` | [COMPONENT-DESIGN 15](COMPONENT-DESIGN.md#15-contribution-intake-templates) | described |
| 16 | Community and policy files | `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `LICENSE`, `CITATION.cff`, `CHANGELOG.md` | [COMPONENT-DESIGN 16](COMPONENT-DESIGN.md#16-community-and-policy-files) | described |
| 17 | Contributor and agent rules | `AGENTS.md`, `CLAUDE.md`, `.ai/`, eight root rule files | [COMPONENT-DESIGN 17](COMPONENT-DESIGN.md#17-contributor-and-agent-rules), [reconciliation](#in-repository-design-documents-reconciled) | described |
| 18 | Quality configuration | `codecov.yml`, `.coveragerc`, `.markdownlint.yml`, `.gitignore` | [COMPONENT-DESIGN 18](COMPONENT-DESIGN.md#18-quality-configuration) | described |
| 19 | Architecture set | `docs/architecture/` | [COMPONENT-DESIGN 19](COMPONENT-DESIGN.md#19-architecture-set) | described |

No vendored or third-party source tree is committed; `node_modules/` is
ignored ([.gitignore](../../.gitignore)) and npm packages are named in
[DEPENDENCY-GRAPH.md](DEPENDENCY-GRAPH.md).

## Design-flow traceability

Sources: component catalog, capability register (292 entries), flow matrix
(flows F01 to F34), ecosystem diagrams `diagrams/00` to `09` and
`baseline/diagrams/01` to `08`, end-to-end flow stages, contract index. A
keyword search of those files found one diagram (02) and one contract
(EC10) for this repository; diagram 02 is confirmed below, EC10 is a false
match (the EC10 row names `embeddedos-org/.github` only as the place the
contract index is published).

No catalog cluster, no register entry and no contract row names
`embeddedos-org` as owner, producer or consumer. Its rows below are
therefore mostly "not applicable" or responsibilities it touches through
content that belongs to another owner.

| Kind | Design element | Node or role | Status | Evidence or reason |
| --- | --- | --- | --- | --- |
| Catalog cluster | Specifications/composer (embeddedos-stack) | Stacks pages restate composer output | not implemented | `stacks/eai-edge.html` lines 117 to 119 copy pins by hand; ADR-203 ratification row asks for generation |
| Catalog cluster | Build/SDK/CI (ebuild, .github, EoStudio) | none | not applicable | No artifact is built; `.github/workflows/` runs only self-checks |
| Catalog cluster | Operator UX (gateway UI, eApps) | none | not applicable | `eApps/index.html` is a marketing and download page, not an operator interface |
| Catalog cluster | Portals, documentation and discovery | no cluster exists | not applicable | The catalog has no row for portals or documentation although register F12 and V1032 exist (gap ORG-GAP-23) |
| Register | F12 eDocs (owner eBooks/developer portal) | Documentation hub copy | not implemented | `docs/index.html` "API Reference" buttons lead to redirect stubs (gap ORG-GAP-29); not the owner |
| Register | S2-29 eDocs, S2-28 eSDK | none | not applicable | No API documentation or SDK is generated here |
| Register | V1032 Public claims and repository maturity truth (owner .github/public portals) | Public copy and README status | partial | `scripts/check-product-canon.py` blocks twelve forbidden names and counts; README "Status" states 27 failing tests; counts are constants, not generated from pinned tests (ORG-GAP-05) |
| Register | CP12 Release compatibility matrix, L03 eCompat | Stacks pages | not implemented | Pins and compatibility are hand-written in `stacks/` (ORG-GAP-08) |
| Register | B01, K04, L09 (registries and inventories) | README index | not applicable | These are device and asset inventories; the repository inventory question is open decision 1 (EI01) |
| Flow | flow F24 (Z5 CI to Z5 independent signer) | none | not applicable | No release candidate is produced; no workflow signs or publishes |
| Flow | flow F25 (Z5 signer to Z6 artifact service) | none | not applicable | No artifact is published by any workflow |
| Flow | flow F31 (Z5 coding agent or CI identity to Z5 production signing key) | CI identity of this repository | deny required; no key present | No signing key or signing step exists in `.github/workflows/`; see [SECURITY-ARCHITECTURE.md](SECURITY-ARCHITECTURE.md#forbidden-flows-to-deny) |
| Flow | flows F01 to F23, F26 to F30, F32 to F34 | none | not applicable | Runtime zones Z0 to Z4 and Z6; the repository has no runtime component |
| Diagram | `diagrams/02-ownership-and-dependencies.mmd` | `PORTAL` "eApps, docs and portals: verified catalog" | partial | Hand-written copy of portal pages, not fed from `DEP` "Selected stack artifact" |
| Diagram | `diagrams/02-ownership-and-dependencies.mmd` | `ADR` "Org ADR register" ratified per repo | not implemented | No `decisions/RATIFY-ADR-203.md` at 01ec5a5 (ORG-GAP-01) |
| Diagram | `diagrams/01-ecosystem.mmd` | `CAT` "Developer portals: scoped compatibility and releases" | not implemented | Pages are not fed from `REL`; `stacks/`, `hardware-lab.html` and `flow.html` state scope by hand |
| Diagram | `diagrams/00-end-to-end-flow.mmd` | `G0` "G0 truth gate: inventory ..." | partial | README index is one of three competing inventories (blocker 1; EI01) |
| Diagram | `diagrams/07-update-feedback.mmd` | `ISSUE` "Triage + issue + org ADR ..." and `TEST` "... in allowlisted workflows" | partial | `linked-issue.yml` enforces a closing issue; workflow files are outside the allowlist (issue #26) |
| Diagram | `diagrams/08-qualification-lanes.mmd` | `E0` "G0: inventory, contracts, ownership, security track EI15, claims EI16" | partial | Inventory (EI01) and claims (EI16) items touch this repository |
| Diagram | `baseline/diagrams/07-engineering.mmd` | `V` "Review and CI tests" | partial | Review via linked-issue policy; CI test result masked (ORG-GAP-15) |
| Diagram | `baseline/diagrams/08-gates.mmd` | `G0` "Truth G0" | partial | Same as diagram 00 `G0` |
| Diagram | `diagrams/03`, `04`, `05`, `06`, `09`; `baseline/diagrams/01` to `06` | none | not applicable | Journeys, hardware, build DAG, runtime, storage and silicon; nothing here is built, deployed or run on a device |
| Stage | Stage 1 Intent and discovery | Adjacent: portal copy and index | not applicable as owner | Owning repos are the two portals, ebuild, EoStudio and eBooks (end-to-end flow, Stage 1) |
| Stage | Stage 12 Feedback and change | Issue intake and linked-issue policy | partial | `.github/ISSUE_TEMPLATE/config.yml` routes reports to owning repositories; `linked-issue.yml` |
| Stage | Stages 2 to 11 | none | not applicable | No plan, build, verification, composition, release, factory, deploy, operate or update step runs here |
| Contract | EC08 Stack lock / coherent release (consumer "portals") | Stacks pages | not implemented | Hand-written restatement; whether this repository is a portal consumer is undecided (ORG-GAP-16) |
| Contract | EC02 Target capability record (consumer "portals") | `hardware-lab.html`, `flow.html` "Hardware Targets" | not implemented | Board facts are hand-written (ORG-GAP-20; EI29 "portal use of hardware facts") |
| Contract | EC06 Test receipt (consumer "portals") | README "Status" test counts | not implemented | Counts come from a local run, not from typed receipts |
| Contract | EC07 Component release | Tags `v3.0.0`, `v3.0.1` | not applicable | No component manifest or artifact; the repository is not a component |
| Contract | EC10 Observation / request / result | none | not applicable | Seed false match, see above |

```mermaid
flowchart LR
  subgraph REPO["embeddedos-org at 01ec5a5"]
    IDX["README index"]
    STK["stacks pages"]
    HUB["docs hub copy"]
    HW["hardware-lab, flow pages"]
    CI["workflows (Z5)"]
  end
  subgraph DESIGN["v10.2.1 design"]
    G0N["diagram 00: G0 truth gate"]
    PORTAL["diagram 02: PORTAL verified catalog"]
    EC08["EC08 stack lock"]
    EC02["EC02 target capability"]
    F12["register F12 eDocs"]
    V1032["register V1032 claims truth"]
    F31["flow F31 DENY"]
  end
  IDX -.->|"competing inventory"| G0N
  STK -.->|"hand copy, not generated"| EC08
  HW -.->|"hand copy"| EC02
  HUB -.->|"no API reference"| F12
  IDX -->|"canon check: partial"| V1032
  STK -.-> PORTAL
  CI -->|"no signing key"| F31
```

Caption: current traceability. Dotted edges are design responsibilities the
repository touches without implementing them.

## Organisation ADRs

| ADR | Relation | Ratification status in this repository |
| --- | --- | --- |
| ADR-203 | Reference (ref) | Not recorded: no `decisions/` directory exists at this commit |
| ADR-208 | Applies to its checks (typed results; a stub is never a pass) | Not a ratifying repository; tracked through EI28 |
| ADR-205, ADR-207 | Apply to its CI identity in zone Z5 | Not a ratifying repository |

ADR-203 asks this repository to add `decisions/RATIFY-ADR-203.md` as a
reference record and to generate stack and compatibility pages from
embeddedos-stack. The ADR itself is Proposed in the organisation register.
Its Verification table has a portal-generation check for
embeddedos-org.github.io only (gap ORG-GAP-27).

## Contracts produced and consumed

No row of the organisation contract index (`contract-index.csv`) names
`embeddedos-org` as producer or consumer. EC02, EC06 and EC08 name
"portals" as consumers, and the stacks and hardware pages restate EC08 and
EC02 subject matter by hand
([stacks/eai-edge.html](../../stacks/eai-edge.html),
[hardware-lab.html](../../hardware-lab.html)). Whether this repository
counts as a portal consumer is not decided by the design (gap ORG-GAP-16 in
[DATA-FLOW.md](DATA-FLOW.md#gaps)).

## Backlog items owned

| Item | Title | GitHub issue |
| --- | --- | --- |
| EI01 | Authoritative repo/stack identity and aliases (co-owner) | [embeddedos-stack#66](https://github.com/embeddedos-org/embeddedos-stack/issues/66) |
| EI28 | Typed results and not-run reporting in component repositories (co-owner) | [.github#61](https://github.com/embeddedos-org/.github/issues/61) |
| EI35 | Licence and version metadata consistency (co-owner) | [eOffice#142](https://github.com/embeddedos-org/eOffice/issues/142) |

The `owner_repo` lists of EI01, EI28 and EI35 in `ecosystem-backlog.yaml`
name this repository. The adoption map row lists EI01 only (gap
ORG-GAP-26).

Other open issues in this repository that the gaps refer to:

- [embeddedos-org#28](https://github.com/embeddedos-org/embeddedos-org/issues/28):
  adoption of EoS v10.2.1 in this repository.
- [embeddedos-org#29](https://github.com/embeddedos-org/embeddedos-org/issues/29):
  checklist of design-flow gaps from the first pass of this set.
- [embeddedos-org#26](https://github.com/embeddedos-org/embeddedos-org/issues/26):
  consolidate CI workflows and run pull-request CI/CD only after approval.

## Repository-local ADRs

None. The repository has no `decisions/` or `docs/adr/` directory at this
commit. [MEMORY.md](../../MEMORY.md) is the only decision log, and its
"Decisions" table reads "None recorded yet."

## In-repository design documents reconciled

| Document | What it says | Verdict |
| --- | --- | --- |
| [README.md](../../README.md) | Index role, status, layout, release model | agrees, except the "private" wording for embeddedos-stack (conflict, ORG-GAP-04) |
| [AGENTS.md](../../AGENTS.md) | Purpose, source layout, change rules, validation commands | agrees; its validation list names the root `run_all_tests.py`, as `ci.yml` does |
| [CLAUDE.md](../../CLAUDE.md) | Evidence labels, "never report a check as passing unless you ran it", routing, precedence | agrees with ADR-208 on not-run reporting; conflicts with architecture.md section 14 (one standards set in `.github`), gap ORG-GAP-22; its "Node" section describes a WSL toolchain path, and its routing line "Roles: AGENTS.md" points at a file that defines no roles |
| [VERIFY.md](../../VERIFY.md) | States `PASS`, `FAIL`, `NOT RUN`, `UNKNOWN` | agrees with ADR-208 in intent; the EI28 typed set (pass, fail, blocked, not run, unsupported, cancelled) is wider; part of ORG-GAP-22 |
| [TESTING.md](../../TESTING.md) | Break-the-code rule; 95 percent coverage on new code where measured | agrees with ADR-208; its 95 percent differs from the 100 percent in `codecov.yml` and `.coveragerc` (ORG-GAP-18); part of ORG-GAP-22 |
| [ORCHESTRATION.md](../../ORCHESTRATION.md), [MODES.md](../../MODES.md), [HANDOFF.md](../../HANDOFF.md), [QUALITY.md](../../QUALITY.md), [SECURITY-STANDARDS.md](../../SECURITY-STANDARDS.md), [.ai/](../../.ai/) | Generated role and process rules | superseded for organisation standards by the `.github` set (architecture.md section 14); gap ORG-GAP-22 |
| [MEMORY.md](../../MEMORY.md), [TASKS.md](../../TASKS.md) | Decision log and task ledger, both empty | agrees; architecture.md section 14 keeps these per repository |
| [docs/wiki/](../../docs/wiki/) | Generated navigation layer; Development page lists commands | conflict with the repository (ORG-GAP-28) |
| [flow.html](../../flow.html) "EoS Platform Flow" | Eight-step build-to-deploy flow, "583 tests passed" | conflict with the end-to-end flow (ORG-GAP-14) |
| [flow.html](../../flow.html) "Runtime Architecture", "CI/CD Pipeline"; [index.html](../../index.html) "System Architecture" | Component stack and gates G1 to G3 | conflict with ADR-201, ADR-207 and the gate IDs G0 to G9 (ORG-GAP-21) |
| [CHANGELOG.md](../../CHANGELOG.md) | "Production Release" entries naming absent workflows | conflict with ADR-208 and EI16 (ORG-GAP-19) |

## Organisation design

- Package: <https://github.com/embeddedos-org/.github/tree/master/docs/ecosystem>
- End-to-end flow: <https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/end-to-end-flow.md>
- Adoption map: <https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/adoption-map.md>
- Architecture template: <https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/architecture-template.md>
- ADR-203: <https://github.com/embeddedos-org/.github/blob/master/decisions/ADR-203-one-composer-one-contract-index-domain-owned-schemas.md>
- Open decisions: <https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/open-decisions.md>
- Adoption issue: <https://github.com/embeddedos-org/embeddedos-org/issues/28>
- Backlog issues: EI01
  <https://github.com/embeddedos-org/embeddedos-stack/issues/66>, EI28
  <https://github.com/embeddedos-org/.github/issues/61>, EI35
  <https://github.com/embeddedos-org/eOffice/issues/142>

## How to keep the set current

1. When a pull request changes a cited path, update the file that cites it in
   the same pull request.
2. Update "Last verified against" to the new commit when a file is re-checked
   against the default branch.
3. Re-run the repository Markdown lint (`.markdownlint.yml`) on this
   directory.
4. When a gap closes, move its row out of the Gaps table and cite the change
   that closed it.
5. When open decision 1 (inventory authority) or the merge-or-retire decision
   lands, revise [SYSTEM-OVERVIEW.md](SYSTEM-OVERVIEW.md) first, then the
   coverage and traceability tables above.

## Current state

The repository has an index README, static site files, Python and
Playwright tests, seven workflow files and a generated contributor rule
set. Paths are cited in the other files.

## Target state (v10.2.1)

A reference record for ADR-203, no hand-written inventory or compatibility
claims (ADR-203, EI01, open decision 1), typed check results (ADR-208,
EI28), one licence and version source (EI35), and a recorded decision to
merge or retire the static portal copy (adoption map row).

## Gap tracking

The gaps from the first pass that no existing backlog item covered are
tracked in
[embeddedos-org#29](https://github.com/embeddedos-org/embeddedos-org/issues/29).
Gaps found in the second pass (2026-12-16) are in the "Second pass" section
of the same checklist; design-level ones are tracked there by EI36 to EI40
or open decisions OD-13 to OD-16. Organisation-level gaps found in the first
pass became backlog items EI27 to EI35 in the [ecosystem
backlog](https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/backlog/ecosystem-backlog.yaml).

## Gaps

| ID | Gap | Evidence | Tracked by |
| --- | --- | --- | --- |
| ORG-GAP-01 | No ADR-203 reference record and no `decisions/` directory | `decisions/` absent at 01ec5a5; ADR-203 "Ratification" table | [#28](https://github.com/embeddedos-org/embeddedos-org/issues/28) |
| ORG-GAP-23 | The component catalog has no cluster for public portals, documentation and discovery, although register entries F12, S2-29 and V1032 name portal owners; this repository and both portals have no catalog row | `baseline/component-catalog.md` (30 clusters, none for portals); `capability-register.md` rows F12, S2-29, V1032; diagram 02 node `PORTAL` is the only placement | tracked in [embeddedos-org#29](https://github.com/embeddedos-org/embeddedos-org/issues/29) |
| ORG-GAP-26 | The adoption map row lists EI01 as the only backlog item owned, while EI28 and EI35 name this repository in `owner_repo`; the map lists none of EI27 to EI35 for any repository | `adoption-map.md` embeddedos-org row; `ecosystem-backlog.yaml` EI28 and EI35 `owner_repo` | tracked in [embeddedos-org#29](https://github.com/embeddedos-org/embeddedos-org/issues/29) |
| ORG-GAP-27 | ADR-203 asks this repository to generate stack and compatibility pages, but its Verification table checks portal generation only in embeddedos-org.github.io | ADR-203 "Ratification" row for embeddedos-org; "Verification" row "Portal generation"; `stacks/eai-edge.html` | tracked in [embeddedos-org#29](https://github.com/embeddedos-org/embeddedos-org/issues/29) |

All gaps of this set are listed in the Gaps section of the file that owns
them; ORG-GAP numbers are unique across the eight files.

# embeddedos-org: architecture document set

- Status: Proposed
- Last verified against: master at 01ec5a5
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

This directory holds the architecture of the `embeddedos-org` repository in
the eight-file layout of the organisation architecture template. The adoption
map assigns this repository the short variant: every file is brief, but every
required heading is kept.

## Role in the ecosystem

The adoption map row names the role "Organisation-level repository". The
organisation architecture places it in the EoS Ecosystem product family as
"Website content pending merge or retirement (not the inventory)". The design
assigns it no runtime layer (L1 to L10) and no engineering plane (EP0 to EP6).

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
  ORG -->|"links to"| GH
  ORG -->|"copy of pages from"| IO
  ORG -->|"names, does not consume"| STACK
  ORG -->|"health-check crawls"| WWW
```

Caption: current relationships, taken from [README.md](../../README.md) and
[health-check.yml](../../.github/workflows/health-check.yml).

## Audited maturity

Alpha (Phase 1 audit of 2026-12-15, as printed in the adoption map). This set
makes no other maturity, release or compliance claim.

## Document index

| File | Content |
| --- | --- |
| [SYSTEM-OVERVIEW.md](SYSTEM-OVERVIEW.md) | Purpose, scope, context, targets |
| [COMPONENT-DESIGN.md](COMPONENT-DESIGN.md) | Parts of the repository |
| [DATA-FLOW.md](DATA-FLOW.md) | Content objects and where they flow |
| [DEPENDENCY-GRAPH.md](DEPENDENCY-GRAPH.md) | Tools, pins and neighbours |
| [EXECUTION-FLOW.md](EXECUTION-FLOW.md) | Entry points, CI and release flow |
| [ERROR-HANDLING.md](ERROR-HANDLING.md) | Pass, fail and not-run semantics |
| [SECURITY-ARCHITECTURE.md](SECURITY-ARCHITECTURE.md) | Assets and controls |

## Organisation ADRs

| ADR | Relation | Ratification status in this repository |
| --- | --- | --- |
| ADR-203 | Reference (ref) | Not recorded: no `decisions/` directory exists at this commit |

ADR-203 asks this repository to add `decisions/RATIFY-ADR-203.md` as a
reference record and to stop hand-writing stack and compatibility claims. The
ADR itself is Proposed in the organisation register.

## Contracts produced and consumed

No row of the organisation contract index (`contract-index.csv`) names
`embeddedos-org` as producer or consumer. EC08 (stack lock and coherent
release) names "portals" as consumers. The stacks pages in this repository
restate EC08 data by hand ([stacks/eai-edge.html](../../stacks/eai-edge.html)).
Whether this repository counts as a portal consumer is not decided by the
design (gap ORG-GAP-16 in [DATA-FLOW.md](DATA-FLOW.md#gaps)).

## Backlog items owned

| Item | Title | GitHub issue |
| --- | --- | --- |
| EI01 | Authoritative repo/stack identity and aliases (co-owner) | [embeddedos-stack#66](https://github.com/embeddedos-org/embeddedos-stack/issues/66) |

Other open issues in this repository that the gaps below refer to:

- [embeddedos-org#28](https://github.com/embeddedos-org/embeddedos-org/issues/28):
  adoption of EoS v10.2.1 in this repository.
- [embeddedos-org#26](https://github.com/embeddedos-org/embeddedos-org/issues/26):
  consolidate CI workflows and run pull-request CI/CD only after approval.

## Repository-local ADRs

None. The repository has no `decisions/` or `docs/adr/` directory at this
commit.

## Organisation design

- Package: <https://github.com/embeddedos-org/.github/tree/master/docs/ecosystem>
- End-to-end flow: <https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/end-to-end-flow.md>
- Adoption map: <https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/adoption-map.md>
- Architecture template: <https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/architecture-template.md>
- ADR-203: <https://github.com/embeddedos-org/.github/blob/master/decisions/ADR-203-one-composer-one-contract-index-domain-owned-schemas.md>
- Open decisions: <https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/open-decisions.md>
- Adoption issue: <https://github.com/embeddedos-org/embeddedos-org/issues/28>
- Backlog issues: EI01,
  <https://github.com/embeddedos-org/embeddedos-stack/issues/66>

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
   lands, revise [SYSTEM-OVERVIEW.md](SYSTEM-OVERVIEW.md) first.

## Current state

The repository has an index README, static site files, Python and Playwright
tests and seven workflow files. Paths are cited in the other files.

## Target state (v10.2.1)

A reference record for ADR-203, no hand-written inventory or compatibility
claims (ADR-203, EI01, open decision 1), and a recorded decision to merge or
retire the static portal copy (adoption map row).

## Gap tracking

The gaps in this set that no existing backlog item covered are tracked in
[embeddedos-org#29](https://github.com/embeddedos-org/embeddedos-org/issues/29)
(one checklist; P1 gaps have their own linked issues). Organisation-level gaps
found in the same pass became backlog items EI27 to EI35 in the [ecosystem
backlog](https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/backlog/ecosystem-backlog.yaml).

## Gaps

| ID | Gap | Evidence | Tracked by |
| --- | --- | --- | --- |
| ORG-GAP-01 | No ADR-203 reference record and no `decisions/` directory | `decisions/` absent at 01ec5a5; ADR-203 "Ratification" table | [#28](https://github.com/embeddedos-org/embeddedos-org/issues/28) |

All gaps of this set are listed in the Gaps section of the file that owns
them; ORG-GAP numbers are unique across the eight files.

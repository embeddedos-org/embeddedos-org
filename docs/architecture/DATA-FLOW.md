# embeddedos-org: data flow

- Status: Proposed
- Last verified against: master at 01ec5a5
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Data objects and formats

| Object | Format | Where | Source of the data |
| --- | --- | --- | --- |
| Repository index | Markdown table | [README.md](../../README.md) | Hand-written from a GitHub listing of 2026-12-11 |
| Site pages | HTML, CSS, JavaScript | Root `*.html`, [docs/](../../docs/), [stacks/](../../stacks/), [eApps/](../../eApps/) | Hand-written |
| Stack description | HTML text with version pins | [stacks/eai-edge.html](../../stacks/eai-edge.html) | Hand-written restatement of embeddedos-stack data (EC08 subject matter) |
| Wiki snapshot | Markdown | [docs/wiki/](../../docs/wiki/) | Copied from the GitHub Wiki; hashes checked by [tests/governance/test_community_governance.py](../../tests/governance/test_community_governance.py) |
| Search index | JavaScript array | [js/search.js](../../js/search.js) | Hand-written |
| Answer table | JavaScript array | [js/ebot-chat.js](../../js/ebot-chat.js) | Hand-written |
| Test output | Console text | stdout of [tests/run_all_tests.py](../../tests/run_all_tests.py) | Generated per run; not stored |

No cross-repository contract format (EC01 to EC19) is produced or parsed by
this repository.

## Flow diagram

```mermaid
flowchart LR
  GHL["GitHub repository listing"]
  WIKI["GitHub Wiki"]
  STK["embeddedos-stack manifests"]
  IDX["README.md index"]
  SNAP["docs/wiki snapshot"]
  STP["stacks pages"]
  TEST["tests and canon check"]
  OUT["CI log (not stored)"]
  GHL -->|"copied by hand"| IDX
  WIKI -->|"copied by hand"| SNAP
  STK -->|"restated by hand"| STP
  IDX --> TEST
  SNAP --> TEST
  STP --> TEST
  TEST --> OUT
```

Caption: current state. Every inbound arrow is a manual copy; no generator
exists in this repository.

## Persistence

All content is persisted as files in git. No database, cache or artifact
store is used. No workflow uploads artifacts at this commit
([.github/workflows/](../../.github/workflows/)).

## Provenance and evidence records produced

None. The repository produces no ADR-205 provenance or signing record and no
ADR-208 typed evidence record. Test results exist only in CI logs, and the
`ci.yml` job reports success whatever the test outcome (see
[ERROR-HANDLING.md](ERROR-HANDLING.md#current-state)).

## Current state

Inbound data is copied by hand, as shown above. The stacks pages pin
`eai-edge` components at v0.1.0
([stacks/eai-edge.html](../../stacks/eai-edge.html)), while open decision 2
records that the composer itself has two disagreeing pins (v0.1.0 and
v3.0.0).

## Target state (v10.2.1)

- Stack and compatibility pages are generated from embeddedos-stack
  manifests, with links to `embeddedos-stack/blob/master` (ADR-203
  ratification table, row for this repository; EC08).
- Repository lists derive from the single inventory (open decision 1,
  EI01).
- Public status statements use the organisation maturity scale and link
  evidence (EI16 acceptance criteria).

## Gaps

| ID | Gap | Evidence | Tracked by |
| --- | --- | --- | --- |
| ORG-GAP-08 | Stacks pages hand-write stack composition and pins instead of generating them from embeddedos-stack (EC08) | `stacks/eai-edge.html`, `stacks/index.html`; ADR-203 consequences and ratification table | EI01 |
| ORG-GAP-16 | The design does not say whether this repository is a "portal" consumer of EC02, EC06 and EC08, or only content pending merge or retirement | `contract-index.csv` consumer "portals"; organisation architecture ownership row for embeddedos-org | [embeddedos-org#29](https://github.com/embeddedos-org/embeddedos-org/issues/29) |

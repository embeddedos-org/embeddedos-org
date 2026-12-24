# embeddedos-org: security architecture

- Status: Proposed
- Last verified against: master at 01ec5a5
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Assets

| Asset | Where | Why it matters |
| --- | --- | --- |
| Public content | [README.md](../../README.md), static pages, [docs/wiki/](../../docs/wiki/) | Visitors follow its links to other repositories and download pages |
| Repository integrity | `master` branch, tags, `release` branch | Readers rely on the index and pages matching review |
| CI identity | `GITHUB_TOKEN` per workflow | Scoped by each workflow's `permissions` block |
| Pinned policy reference | `9c70a2440f2cfca5551523fc0a18d7e77bf31ab3` in [linked-issue.yml](../../.github/workflows/linked-issue.yml) | Decides which pull requests satisfy the linked-issue rule |
| Disclosure channel | [SECURITY.md](../../SECURITY.md) | Route for private vulnerability reports |

The repository holds no product code, signing keys, device data or user
data ([README.md](../../README.md), "Status"; [AGENTS.md](../../AGENTS.md)).
The only visitor data the pages store is the recent-search list in the
visitor's own browser ([js/search.js](../../js/search.js),
`eos_recent_searches`).

## Trust boundaries and zones

ADR-207 defines trust zones Z0 to Z6. This repository takes part in one:

| Zone | What runs here | Evidence |
| --- | --- | --- |
| Z5 engineering and CI | The seven workflows and local test runs | [.github/workflows/](../../.github/workflows/); diagram 00 subgraph "Engineering plane EP0-EP6, zone Z5" |
| Z0 to Z4, Z6 | nothing | No device, gateway, maintenance, factory or fleet component |
| no zone | The static pages as served by a portal host | Website and portals have no zone in ADR-207 (end-to-end flow blocker 28; EI30) |

Diagram 04 (hardware authorization) and diagram 06 (runtime) place no node
for this repository; both are not applicable. The boundaries that do exist
are between outside contributors and the pull-request workflows, between
those workflows and the pinned `.github` policy, and between the tag
workflow and the repository refs.

```mermaid
flowchart LR
  subgraph EXT["Outside the organisation"]
    V["Visitors and contributors"]
  end
  subgraph Z5["Z5: engineering and CI"]
    PR["Pull-request workflows, read-only"]
    TAG["Tag workflow, contents write"]
    CRON["Scheduled crawl, read-only"]
  end
  subgraph ORG["embeddedos-org/.github"]
    POL["linked-issue-policy at pinned SHA"]
  end
  KEY["Production signing key"]
  V -->|"pull request"| PR
  PR -->|"calls"| POL
  TAG -->|"writes release branch"| REPO["Repository refs"]
  PR -.-x|"flow F31 DENY"| KEY
  TAG -.-x|"flow F31 DENY"| KEY
```

Caption: current zones and boundaries; the crossed edges are forbidden
flows that the design requires to stay denied. No signing key exists in
this repository.

## Identities, keys and signing

- No signing key or signing step exists in this repository. No artifact is
  signed or published by a workflow at this commit.
- ADR-205 requires signing to happen only in `release.yml` on tag push and
  never in a pull-request run; this repository has no artifact that needs
  signing today.
- The tag workflow uses only `github.token` with `contents: write`
  ([sync-release-branch.yml](../../.github/workflows/sync-release-branch.yml)).

## Supply-chain controls

Controls present at this commit:

- Node test dependencies are locked in
  [package-lock.json](../../package-lock.json).
- The reusable linked-issue policy is called at a full commit SHA, and the
  governance test checks that pin and that the file declares no
  `permissions: write` or `write-all`
  ([linked-issue.yml](../../.github/workflows/linked-issue.yml),
  [tests/governance/test_community_governance.py](../../tests/governance/test_community_governance.py)).
- Dependabot opens weekly update pull requests for GitHub Actions
  ([.github/dependabot.yml](../../.github/dependabot.yml)).

## Controls present today

| Control | Path |
| --- | --- |
| Read-only `contents` permission at workflow level | [check-canon.yml](../../.github/workflows/check-canon.yml), [health-check.yml](../../.github/workflows/health-check.yml), [lint-readme.yml](../../.github/workflows/lint-readme.yml), [linked-issue.yml](../../.github/workflows/linked-issue.yml), [codeql.yml](../../.github/workflows/codeql.yml) |
| `contents: write` declared only for the tag-triggered release-branch job | [sync-release-branch.yml](../../.github/workflows/sync-release-branch.yml) |
| Linked-issue policy on `pull_request`, read-only, no secrets, policy pinned by SHA | [linked-issue.yml](../../.github/workflows/linked-issue.yml) (header comment) |
| CodeQL scanning for JavaScript and TypeScript, weekly and on push and pull request | [codeql.yml](../../.github/workflows/codeql.yml) |
| Same-repository closing issue required on pull requests | [linked-issue.yml](../../.github/workflows/linked-issue.yml), [.github/PULL_REQUEST_TEMPLATE.md](../../.github/PULL_REQUEST_TEMPLATE.md) |
| Coordinated disclosure policy; security issue intake routed away from public issues | [SECURITY.md](../../SECURITY.md), [.github/ISSUE_TEMPLATE/config.yml](../../.github/ISSUE_TEMPLATE/config.yml) |
| Secure engineering rules for contributors | [SECURITY-STANDARDS.md](../../SECURITY-STANDARDS.md), [.ai/security.md](../../.ai/security.md), [AGENTS.md](../../AGENTS.md) change rules |
| HTTP response header declarations (`X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, `Content-Security-Policy`, `Strict-Transport-Security`) for hosts that read this file format | [_headers](../../_headers) |
| Static checks of external-link attributes and header declarations | [tests/security/test_security.py](../../tests/security/test_security.py) (`TestExternalLinkSafety`, `TestSecurityHeaders`) |

This repository is not deployed (README "Status"), so whether any host
applies `_headers` is not verified.

## Forbidden flows to deny

The flow matrix lists seven forbidden flows. As required controls for this
repository:

| Flow | Rule | Required control here | Status |
| --- | --- | --- | --- |
| flow F31 | Z5 coding agent or CI identity must not reach a Z5 production signing key; self-sign and self-approve are rejected | Pull-request and scheduled workflows never receive signing keys or release tokens; any future signing runs only in `release.yml` under ADR-205 with an independent approver | applies; no key or signing step exists in [.github/workflows/](../../.github/workflows/) |
| flow F28 | Z3 to Z0 output or driver | none: no Z3 or Z0 component | not applicable |
| flow F29 | Z3 to Z1 key export or audit delete | none: no Z1 component | not applicable |
| flow F30 | Z2 or Z3 to Z4 activation or slot write | none: no maintenance path | not applicable |
| flow F32 | Z6 cloud or fleet to Z0 actuator | none: no fleet or actuator | not applicable |
| flow F33 | Z3 model worker to arbitrary network or device node | none: no model worker; `js/ebot-chat.js` answers from a fixed table without network requests | not applicable |
| flow F34 | MQTT topic to Z0 raw actuation | none: no broker or actuator | not applicable |

## Controls the design requires

- Pull-request CI runs only from allowlisted workflow files, behind the
  `.github` reusable workflow guard and approval gate (org CI policy,
  `governance/workflows.json`; issue #26; EI18).
- Signing and release credentials stay outside pull-request CI identity
  (ADR-205; ADR-207 zone Z5; flow F31).
- Public claims link evidence, and compliance or maturity claims without
  evidence are removed (EI16, ADR-208, register V1032).
- Named owners with at least two CODEOWNERS before a repository enters a
  profile (open decision 7, recorded under EI01).
- The website and portal content gets a zone, or is stated to be outside
  every profile (EI30).

<!-- markdownlint-disable-next-line MD013 -->
Open security findings are tracked through private security advisories (backlog item EI15); this document does not describe them.

## Current state

The controls tabled above exist at the cited paths. No signing, release
publishing or secret-bearing workflow exists in the repository.

## Target state (v10.2.1)

The design-required controls listed above are in place, and the repository
either retires its static portal copy or adopts the same rules as the
portal repositories (adoption map row; ADR-203).

## Gaps that are not security findings

| ID | Gap | Evidence | Tracked by |
| --- | --- | --- | --- |
| ORG-GAP-19 | Release and changelog titles claim "Production Release" or "Production Ready" without evidence; the changelog lists workflows and artifacts absent at this commit | `CHANGELOG.md` (3.0.0, 3.0.1 entries name `release.yml`, `book-build.yml`, `video-build.yml`, `deploy-pages.yml`); GitHub release `v1.4.0` title; `package.json` description | EI16 |
| ORG-GAP-20 | Site copy states product capabilities by hand without evidence links (for example ebuild "18 CLI commands", while the adoption map records 35) | `js/ebot-chat.js` answer table; `flow.html`; `index.html` "System Architecture"; adoption map ebuild row | EI16 |

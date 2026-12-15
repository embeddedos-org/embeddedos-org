# embeddedos-org: security architecture

- Status: Proposed
- Last verified against: master at 01ec5a5
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Assets

| Asset | Where | Why it matters |
| --- | --- | --- |
| Public content | [README.md](../../README.md), static pages, [docs/wiki/](../../docs/wiki/) | Visitors follow its links to other repositories |
| Repository integrity | `master` branch, tags, `release` branch | Readers rely on the index and pages matching review |
| CI identity | `GITHUB_TOKEN` per workflow | Scoped by each workflow's `permissions` block |
| Disclosure channel | [SECURITY.md](../../SECURITY.md) | Route for private vulnerability reports |

The repository holds no product code, signing keys, device data or user
data ([README.md](../../README.md), "Status"; [AGENTS.md](../../AGENTS.md)).

## Trust boundaries and zones

ADR-207 defines trust zones Z0 to Z6 for runtime and engineering. Static
site content has no runtime zone. This repository's CI runs in Z5
(engineering, CI, simulation and offline signing). Under ADR-205 and
ADR-207, pull-request CI identity in Z5 must not access signing keys or
release tokens.

```mermaid
flowchart LR
  subgraph EXT["Outside the organisation"]
    V["Visitors and contributors"]
  end
  subgraph Z5["Z5: engineering and CI"]
    PR["Pull-request workflows"]
    TAG["Tag workflow (release branch update)"]
  end
  subgraph ORG["embeddedos-org/.github"]
    POL["linked-issue-policy at pinned SHA"]
  end
  V -->|"pull request"| PR
  PR -->|"calls"| POL
  TAG -->|"writes release branch"| REPO["Repository refs"]
```

## Identities, keys and signing

- No signing key or signing step exists in this repository. No artifact is
  signed or published by a workflow at this commit.
- ADR-205 requires signing to happen only in `release.yml` on tag push and
  never in a pull-request run; this repository has no artifact that needs
  signing today.

## Supply-chain controls

Controls present at this commit:

- Node test dependencies are locked in
  [package-lock.json](../../package-lock.json).
- The reusable linked-issue policy is called at a full commit SHA, and the
  governance test checks that pin
  ([linked-issue.yml](../../.github/workflows/linked-issue.yml),
  [tests/governance/test_community_governance.py](../../tests/governance/test_community_governance.py)).
- Dependabot opens weekly update pull requests for GitHub Actions
  ([.github/dependabot.yml](../../.github/dependabot.yml)).

## Controls present today

| Control | Path |
| --- | --- |
| Read-only `contents` permission at workflow level | [check-canon.yml](../../.github/workflows/check-canon.yml), [health-check.yml](../../.github/workflows/health-check.yml), [lint-readme.yml](../../.github/workflows/lint-readme.yml), [linked-issue.yml](../../.github/workflows/linked-issue.yml), [codeql.yml](../../.github/workflows/codeql.yml) |
| `contents: write` declared only for the tag-triggered release-branch job | [sync-release-branch.yml](../../.github/workflows/sync-release-branch.yml) |
| CodeQL scanning for JavaScript, weekly and on push and pull request | [codeql.yml](../../.github/workflows/codeql.yml) |
| Same-repository closing issue required on pull requests | [linked-issue.yml](../../.github/workflows/linked-issue.yml) |
| Coordinated disclosure policy | [SECURITY.md](../../SECURITY.md) |
| Secure engineering rules for contributors | [SECURITY-STANDARDS.md](../../SECURITY-STANDARDS.md), [.ai/security.md](../../.ai/security.md) |
| HTTP response header declarations for hosts that read this file format | [_headers](../../_headers) |

This repository is not deployed (README "Status"), so whether any host
applies `_headers` is not verified.

## Controls the design requires

- Pull-request CI runs only from allowlisted workflow files, behind the
  `.github` reusable workflow guard and approval gate (org CI policy,
  `governance/workflows.json`; issue #26).
- Signing and release credentials stay outside pull-request CI identity
  (ADR-205, ADR-207 zone Z5).
- Public claims link evidence, and compliance or maturity claims without
  evidence are removed (EI16, ADR-208).
- Named owners with at least two CODEOWNERS before a repository enters a
  profile (open decision 7, recorded under EI01).
- Security findings are handled through the EI15 private-advisory track.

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
| ORG-GAP-20 | Site copy states product capabilities by hand without evidence links (for example ebuild "18 CLI commands", while the adoption map records 35) | `js/ebot-chat.js` answer table; `flow.html`; adoption map ebuild row | EI16 |

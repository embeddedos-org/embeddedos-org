<!-- markdownlint-disable-file MD033 MD041 -->
<!-- This landing README deliberately uses a centered-div header with a logo
     and badges, and opens with the banner, not an H1 (MD033/MD041 disabled
     above). -->
<div align="center">

<img
  src="https://raw.githubusercontent.com/embeddedos-org/eos/master/docs/book/cover.png"
  width="180" alt="EmbeddedOS">

# embeddedos-org

<!-- begin: org-uniform badges (audit-2026-05) -->
[![CI](https://github.com/embeddedos-org/embeddedos-org/actions/workflows/ci.yml/badge.svg)](https://github.com/embeddedos-org/embeddedos-org/actions/workflows/ci.yml)
[![CodeQL](https://github.com/embeddedos-org/embeddedos-org/actions/workflows/codeql.yml/badge.svg)](https://github.com/embeddedos-org/embeddedos-org/actions/workflows/codeql.yml)
[![Release](https://img.shields.io/github/v/tag/embeddedos-org/embeddedos-org?label=release&sort=semver)](https://github.com/embeddedos-org/embeddedos-org/releases)
[![License](https://img.shields.io/github/license/embeddedos-org/embeddedos-org)](LICENSE)
<!-- end: org-uniform badges (audit-2026-05) -->

**Landing index for the EmbeddedOS (EoS) GitHub organization, plus a static
copy of the EmbeddedOS developer-portal pages.**

</div>

## Status

| Area | State |
| --- | --- |
| Role | Index and link tree. This repository contains no product code. |
| Static site files | Present (`index.html`, `docs/`, `eApps/`, `stacks/` and other pages). GitHub Pages is not configured for this repository, so the files here are a working copy, not the deployed site. They differ from what is served at `embeddedos-org.github.io`. |
| Python checks | `python3 tests/run_all_tests.py` ran 278 distinct tests on 2026-12-11; 27 failed. The runner prints 328 tests and 31 failures because it runs the functional suite twice (as "Functional" and "E2E"). Most failures are checks for page markup and CSS that has since changed. |
| CI | `.github/workflows/ci.yml` runs `run_all_tests.py` but ends with `\|\| echo "Tests configured"`, so the CI badge stays green even when tests fail. Treat the badge as "the job ran", not "the tests passed". |

## What this repository does

- Sends visitors to the right EmbeddedOS repository, website, book or
  documentation page (see the [repository index](#repository-index) below).
- Holds a static copy of the developer-portal pages: home page, getting
  started, books, hardware lab, kids page, product documentation pages under
  [`docs/`](docs/), the app-store page under [`eApps/`](eApps/), and the stacks
  page under [`stacks/`](stacks/).
- Keeps a versioned snapshot of the six
  [GitHub Wiki](https://github.com/embeddedos-org/embeddedos-org/wiki) pages
  in [`docs/wiki/`](docs/wiki/).
- Runs repository automation: Markdown lint and offline link check,
  a canonical-count check, CodeQL, a weekly broken-link crawl of the live
  website and org profile, a linked-issue policy for pull requests, and a
  workflow that moves the `release` branch to the latest `vX.Y.Z` tag.

## Where it fits in EoS

This repository belongs to the organization and public layer, alongside
[`.github`](https://github.com/embeddedos-org/.github) and the websites. Its
job is to be an index only: it points to the product repositories, which are
the source of technical truth. The organization profile page at
[github.com/embeddedos-org](https://github.com/embeddedos-org) is rendered from
`profile/README.md` in the `.github` repository, not from this file.

## Websites and books

| Property | URL | Notes |
| --- | --- | --- |
| Website | <https://www.embeddedos.org> | The live site that the weekly health check (`linkinator` job in `.github/workflows/scheduled.yml`) crawls. |
| Developer portal | <https://embeddedos-org.github.io> | Older portal. The weekly health check describes it as parked and frozen. |
| Books | <https://embeddedos-org.github.io/books.html> | Lists 14 titles. |
| App store page | <https://embeddedos-org.github.io/eApps/> | |
| Documentation hub | <https://embeddedos-org.github.io/docs/> | This repo's copy has 12 product pages plus an index. |
| Stacks page | <https://embeddedos-org.github.io/stacks/> | |
| Getting started | <https://embeddedos-org.github.io/getting-started.html> | |
| Hardware lab | <https://embeddedos-org.github.io/hardware-lab.html> | |
| Kids page | <https://embeddedos-org.github.io/kids.html> | |

## Repository index

These are the organization's repositories as listed by GitHub on 2026-12-11.
Descriptions are short summaries. Read each repository's README for its
current status. "Planned" means the repository's own description says the
work has not been implemented yet.

### Platform

| Repo | Visibility | Description |
| --- | --- | --- |
| [eos](https://github.com/embeddedos-org/eos) | public | EoS embedded operating system: kernel/RTOS, HAL, drivers, networking, services and product profiles. |
| [eBoot](https://github.com/embeddedos-org/eBoot) | public | Bootloader with verified boot, A/B slots, recovery and per-board ports. |
| [eFirmware](https://github.com/embeddedos-org/eFirmware) | public | Firmware image toolkit (C11 library and `efwtool`) for the container that eBoot loads. Early stage. |
| [ebuild](https://github.com/embeddedos-org/ebuild) | public | Build orchestration tool for EoS images and SDKs. |

### Services

| Repo | Visibility | Description |
| --- | --- | --- |
| [eIPC](https://github.com/embeddedos-org/eIPC) | public | Secure inter-process communication: transports, broker, policy and C SDK. |
| [eSec](https://github.com/embeddedos-org/eSec) | public | Security framework: crypto abstraction, key management, device identity, attestation. Planned; current implementation lives in `eos/services/security`. |
| [eNet](https://github.com/embeddedos-org/eNet) | public | Networking subsystem design. Planned; current implementation lives in `eos/net`. |
| [eAI](https://github.com/embeddedos-org/eAI) | public | AI layer: model and tensor runtime that can be integrated into EoS. |
| [eLLM](https://github.com/embeddedos-org/eLLM) | public | On-device LLM inference engine ("eAI LLM"). Formerly `eosllm`; GitHub redirects the old name. |
| [eDB](https://github.com/embeddedos-org/eDB) | public | Embedded multi-model database built on SQLite (Python). |
| [eFlow](https://github.com/embeddedos-org/eFlow) | public | Visual programming and dataflow authoring. Planned. |
| [eVera](https://github.com/embeddedos-org/eVera) | public | Autonomous personal AI agent. |

### Domains and applications

| Repo | Visibility | Description |
| --- | --- | --- |
| [eNI](https://github.com/embeddedos-org/eNI) | public | Neural interface adapter. |
| [eos-health](https://github.com/embeddedos-org/eos-health) | public | Mono-repo for wearable health devices and their companion app. |
| [eos-aero](https://github.com/embeddedos-org/eos-aero) | public | Aerospace domain repository. Research and concept stage; nothing has been built or flown. |
| [eApps](https://github.com/embeddedos-org/eApps) | public | Application marketplace and app store. |
| [eBrowser](https://github.com/embeddedos-org/eBrowser) | public | Embedded web browser. |
| [eOffice](https://github.com/embeddedos-org/eOffice) | public | Office suite (documents, sheets, slides, notes, mail and more). |
| [eSyncBridge-Agents](https://github.com/embeddedos-org/eSyncBridge-Agents) | public | Self-hostable workplace chat sync plus AI agents over REST and MCP. |

### Engineering and hardware

| Repo | Visibility | Description |
| --- | --- | --- |
| [EoSim](https://github.com/embeddedos-org/EoSim) | public | Hardware and platform simulator (native engine, QEMU and Renode back ends, GUI dashboard, MCP server). |
| [EoStudio](https://github.com/embeddedos-org/EoStudio) | public | Visual design IDE: UI, 3D, CAD, hardware and code generation. |
| [ePhysicalAI-PCB-Hardware-Designs](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs) | public | Hardware designs, EE documents and board datasheets. |
| [epu](https://github.com/embeddedos-org/epu) | public | Architecture planning for the EPU, a proposed heterogeneous processor. |
| [eFPGA](https://github.com/embeddedos-org/eFPGA) | public | Research on a vendor-neutral, parameterized FPGA/eFPGA fabric. |

### Organization, build and public sites

| Repo | Visibility | Description |
| --- | --- | --- |
| [embeddedos-stack](https://github.com/embeddedos-org/embeddedos-stack) | private | Unified build, test and release manifest for the organization's repos. Formerly `eFab`. |
| [.github](https://github.com/embeddedos-org/.github) | public | Org-wide community files, reusable CI workflows, standards and the org profile page. |
| [embeddedos-org](https://github.com/embeddedos-org/embeddedos-org) | public | This repository: landing index and static site copy. |
| [www.embeddedos.org](https://github.com/embeddedos-org/www.embeddedos.org) | private | Source of the live website. |
| [embeddedos-org.github.io](https://github.com/embeddedos-org/embeddedos-org.github.io) | public | Older developer portal (parked). |
| [eBooks](https://github.com/embeddedos-org/eBooks) | public | Books from the EmbeddedOS Research Foundation. |

The [stacks page](stacks/index.html) in this repository describes the
`eai-edge` profile. eFab was renamed to `embeddedos-stack`, so
`github.com/embeddedos-org/eFab` now redirects to that private repository,
which holds the `eai-edge` manifest. Public visitors cannot open it, so the
stacks page names the repository without linking to it.

## Quick start

### Work on this repository

```bash
# Canonical product/book count check (no dependencies)
python3 scripts/check-product-canon.py

# Python test suites (standard library only)
python3 tests/run_all_tests.py

# Community and governance checks (needs PyYAML)
python3 -m unittest tests.governance.test_community_governance

# Serve the static pages and run the Playwright browser checks
npm ci
npm run serve            # http://localhost:8080
npm run test:chromium
```

Results from a local run on 2026-12-11 (macOS):

| Command | Exit | Result |
| --- | --- | --- |
| `python3 scripts/check-product-canon.py` | 0 | Scanned 56 files, no violations. |
| `python3 tests/run_all_tests.py` | 1 | 278 distinct tests, 27 failures (see [Status](#status)). |
| `python3 -m unittest tests.governance.test_community_governance` | 1 | 6 tests, 2 failures: the pinned policy SHA in `linked-issue.yml` (now `pr-policy.yml`) and the wiki snapshot hashes no longer match the test's expected values. |
| `npm ci`, `npm run serve`, `npm run test:chromium` | not run | Need a network install and a Chromium browser. |

`playwright.config.js` explains that `tests/links.spec.js` reports sibling
project paths such as `/eos/` as 404 when served locally; point `BASE_URL` at a
deployment to check links properly.

Do not run `scripts/build-deploy.py` in your working tree. It minifies every
HTML, CSS and JS file in place and deletes `tests/` and `.github/`; it is meant
for a throwaway deploy branch.

### Build the main products

These commands come from the product repositories' own READMEs. They were not
run as part of this repository; see each README for prerequisites and
toolchains.

```bash
# eos: host build with unit tests
git clone https://github.com/embeddedos-org/eos.git && cd eos
cmake -B build/host -DEOS_BUILD_TESTS=ON -DEOS_PRODUCT=vbox_test
cmake --build build/host --parallel
ctest --test-dir build/host --output-on-failure

# eBoot: host unit tests (Release board builds need a cross toolchain and
# an Ed25519 production key)
git clone https://github.com/embeddedos-org/eBoot.git && cd eBoot
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DEBLDR_BUILD_TESTS=ON
cmake --build build --parallel
ctest --test-dir build --output-on-failure

# EoSim: install from GitHub, then list and run platforms
pip install git+https://github.com/embeddedos-org/eosim.git
eosim list
eosim run arm64-linux
```

## Repository layout

```text
index.html, *.html     Static site pages (home, books, getting started, ...)
docs/                  Product documentation pages, wiki snapshot, media
eApps/, stacks/        App-store and stacks pages
js/, style.css         Shared site chrome (navigation/footer), scripts, styles
images/                Brand, hero and product images
tests/*.spec.js        Playwright browser checks
tests/*/test_*.py      Python checks (most run by tests/run_all_tests.py)
scripts/               Canon check and deploy minifier
.github/               Workflows, PR template, issue config, Dependabot
.ai/, *.md             Contributor and AI-agent working rules
```

## Documentation

- [AGENTS.md](AGENTS.md): repository purpose, layout and change rules.
- [CONTRIBUTING.md](CONTRIBUTING.md): where to send changes.
- [TESTING.md](TESTING.md) and [VERIFY.md](VERIFY.md): testing and
  verification standards.
- [docs/wiki/](docs/wiki/): snapshot of the GitHub Wiki pages.
- [CHANGELOG.md](CHANGELOG.md) and [CITATION.cff](CITATION.cff).

## Community

| Link | URL |
| --- | --- |
| Wiki | <https://github.com/embeddedos-org/embeddedos-org/wiki> |
| Discussions | <https://github.com/embeddedos-org/embeddedos-org/discussions> |
| Issues | <https://github.com/embeddedos-org/embeddedos-org/issues> |
| Projects | <https://github.com/orgs/embeddedos-org/projects> |
| Contributor guidance | <https://github.com/embeddedos-org/embeddedos-org/blob/master/AGENTS.md> |
| Org profile | <https://github.com/embeddedos-org> |

## Security

Report vulnerabilities through [SECURITY.md](SECURITY.md) (coordinated
disclosure), not public issues. Org-wide security policy lives in
[eSec](https://github.com/embeddedos-org/eSec).

The [`.github`](https://github.com/embeddedos-org/.github) repository provides
two opt-in reusable workflows, written with the EU Cyber Resilience Act in
mind: `reusable-sbom.yml` (CycloneDX and SPDX SBOMs) and
`reusable-kev-scan.yml` (fails a build when a dependency in the SBOM matches a
CISA Known Exploited Vulnerability). Repositories adopt them individually; they
run only where a repository calls them.

<!-- begin: release-model (audit-2026-05) -->
## Release model

`master` is the line of development; every PR lands here. `release` is a
rolling pointer to the latest released `vX.Y.Z` tag, updated automatically
by the `sync` job in [`.github/workflows/release.yml`](.github/workflows/release.yml).
Tags are immutable. The latest tag in this repository is `v3.0.1`.

See [embeddedos-org/.github/STANDARDS.md](https://github.com/embeddedos-org/.github/blob/master/STANDARDS.md)
for the org-wide tag scheme and release model.
<!-- end: release-model (audit-2026-05) -->

## Contributing

This repository is a landing index, so most code contributions belong in the
product repositories listed above. For changes here:

1. Read [CONTRIBUTING.md](CONTRIBUTING.md) and [AGENTS.md](AGENTS.md). Most
   product repositories have their own `CONTRIBUTING.md` with their coding
   standards and review process.
2. Open an issue first. Human-authored pull requests must close a real issue
   in this repository with a keyword such as `Fixes #123` (the linked-issue
   workflow checks for a same-repository closing reference), and follow
   [.github/PULL_REQUEST_TEMPLATE.md](.github/PULL_REQUEST_TEMPLATE.md).
3. Follow the [Code of Conduct](CODE_OF_CONDUCT.md) (Contributor Covenant 2.1)
   and use [Conventional Commits](https://www.conventionalcommits.org/).

## License

[MIT](LICENSE). Copyright (c) 2024-2026 EmbeddedOS (EoS) Research Foundation.

Made by [Srikanth Patchava](https://github.com/embeddedos-org) and contributors.

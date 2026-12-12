---
title: Software Composition Analysis
description: How Shorebird scans the third-party dependencies in what it ships
template: doc
---

Last updated 2026-12-11. We update this page at least once a year, and on
request.

Shorebird scans the open source dependencies in what it ships for known
vulnerabilities. Our
[Vulnerability Management Policy](/compliance/vulnerability-management-policy/)
sets how findings are rated and how quickly they are fixed.

## What we scan

- **Dependabot alerts** check the dependencies in each repository's manifests
  and lock files against the GitHub Advisory Database, continuously, as new
  advisories are published.
- **Dependabot version updates** propose dependency updates weekly for the
  Shorebird CLI and the updater.
- **cargo-deny** checks the updater's Rust dependencies against the RustSec
  advisory database on every pull request and every commit.
- **osv-scanner** checks the git dependencies pinned in the Flutter engine's
  DEPS file, and the fork's own lock files, against OSV.dev weekly and whenever
  they change.
- **OpenSSF Scorecard** scores the supply-chain practices of the CLI, the
  updater and the Flutter fork weekly.

## Live results

These repositories are public, so their dependencies and when each scan last ran
are always current at the links below. Findings are tracked privately and
handled under the Vulnerability Management Policy; reports are available on
request.

- **Shorebird CLI**:
  [dependencies](https://github.com/shorebirdtech/shorebird/network/dependencies),
  [Scorecard](https://scorecard.dev/viewer/?uri=github.com/shorebirdtech/shorebird)
- **Updater**, linked into every Shorebird app:
  [dependencies](https://github.com/shorebirdtech/updater/network/dependencies),
  [CI runs, including cargo-deny](https://github.com/shorebirdtech/updater/actions/workflows/main.yaml),
  [Scorecard](https://scorecard.dev/viewer/?uri=github.com/shorebirdtech/updater)
- **Flutter fork**:
  [dependencies](https://github.com/shorebirdtech/flutter/network/dependencies),
  [osv-scanner runs over the engine built into every Shorebird app](https://github.com/shorebirdtech/flutter/actions/workflows/shorebird_third_party_scan.yml),
  [Scorecard](https://scorecard.dev/viewer/?uri=github.com/shorebirdtech/flutter)

## Backend services

Reports for our backend services are available on request through our
[Trust Center](https://trust.shorebird.dev) or your Shorebird contact.

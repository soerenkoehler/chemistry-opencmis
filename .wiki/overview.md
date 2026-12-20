---
title: Project Operational Overview
category: meta
scope: baseline
status: draft
last_updated: 2026-12-20
sources:
  - pom.xml
  - .gitlab/.gitlab-ci.yml
  - README.md
---

# Project Operational Overview

This page summarizes verified high-level build, release, and maintenance facts for `chemistry-opencmis`. Detailed pages will be added incrementally during Phase 2 and Phase 3 ingestions (see [index.md](./index.md)).

## Verified Repository Coordinates & Build Baseline

| Item | Verified Value | Source |
| :--- | :--- | :--- |
| Maven Coordinates | `com.kgs-software:chemistry-opencmis` (packaging: `pom`) | `pom.xml:33-37` |
| Version Property | `<global.version>1.2.3</global.version>` | `pom.xml:36`, `pom.xml:109` |
| Parent POM | `org.apache:apache:29` | `pom.xml:25-29` |
| Java Baseline | Source/Target `17`; Enforcer requires `[17,)` | `pom.xml:111-112`, `pom.xml:373` |
| Maven Baseline | Enforcer requires `[3.5,)` (no `mvnw` wrapper present) | `pom.xml:376`, `README.md:19` |
| Reactor Modules | 19 modules declared in `<modules>` (+ 2 archetype template POMs under `archetype-resources`) | `pom.xml:86-106` |
| Custom `<repositories>` | None declared across all 22 `pom.xml` files | Repo-wide POM search |
| `<distributionManagement>` | Parameterized via `${env.DISTRIBUTION_ID}`, `${env.DISTRIBUTION_URL}`, `${env.DISTRIBUTION_SNAPSHOT_ID}`, `${env.DISTRIBUTION_SNAPSHOT_URL}` | `pom.xml:69-78` |
| Release Signing Profile | `ossrh` profile configures `maven-gpg-plugin:3.1.0` (`--pinentry-mode loopback`) | `pom.xml:128-153` |

## Verified Current CI/CD Snapshot

- **Active CI file in repo:** `.gitlab/.gitlab-ci.yml` defines three stages (`check`, `build`, `deploy`) executed in `$INTERNAL_DOCKER_REGISTRY/$INTERNAL_IMAGE_NAME`.
- **Checks:** Pipeline var/settings dump (`cat ~/.m2/settings.xml`), CycloneDX SBOM (`2.7.9`) + Dependency-Track upload/metrics (`1.6.0`), SonarQube (`allow_failure: true`), Surefire unit tests (`mvn clean test`).
- **Deployments:**
  - Git tags -> Maven Central (`ossrh` profile + GPG signing).
  - Branches `dev-main` / `DEV*` -> KGS Nexus (`SNAPSHOT` versions only).
- **Metadata discrepancy:** `pom.xml` declares `<ciManagement>` pointing to GitHub Workflows (`kgs-software/chemistry-opencmis`) and `<scm>` pointing to GitHub (`pom.xml:46-49`, `pom.xml:63-67`), while no `.github/workflows/` files exist in the repository.

## Verified Local Maintenance Environment (Maintainer Machine)

- Local baseline tests (`mvn validate`, `mvn clean test-compile`, `mvn clean test`) were confirmed passing by the maintainer using JDK 17 (Amazon Corretto 17.0.21.1) and Apache Maven 3.10.3 with EnBW Nexus (`nexus.enbw.com`) configured as a Maven mirror outside the repository.
- Target-specific EnBW Nexus routing and deployment details will be documented separately under `migrations/targets/` once Phase 2/4 begins, keeping credentials strictly outside git.

## Open Questions & Pending Ingestion

- **External CI assumptions:** Contents of `$BUILD_IMAGE` and the pre-populated `~/.m2/settings.xml` referenced in `.gitlab/.gitlab-ci.yml:22` are not present in this repository.
- **License-check plugin interaction:** `pom.xml:387` declares `apache-rat-plugin:0.13`; whether `apache-rat:check` is ever executed in release/verification workflows and whether `.wiki/` or agent pointer files require exclusions will be checked during Slice 2b.
- **Not yet ingested:** Detailed analysis of `.gitlab/.gitlab-ci.yml` (Slice 2a), full root `pom.xml` plugin/parent analysis (Slice 2b), 19 module POMs (Slice 2c), git release history (Slice 2d), and live dependency/CVE baseline (Phase 3).

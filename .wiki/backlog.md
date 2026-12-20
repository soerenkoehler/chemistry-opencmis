---
title: Maintenance and Wiki Backlog
category: meta
scope: baseline
status: active
last_updated: 2026-12-20
sources:
  - .wiki/SCHEMA.md
  - .wiki/overview.md
  - pom.xml
  - .gitlab/.gitlab-ci.yml
---

# Maintenance and Wiki Backlog

This page tracks planned wiki ingestions, maintenance work, and deferred investigations with full operational context (more detail than fits in code comments or issue titles). See [SCHEMA.md](./SCHEMA.md) for backlog conventions.

## Summary Table

| ID | Priority | Status | Title | Target Wiki Area |
| :--- | :--- | :--- | :--- | :--- |
| [BL-001](#bl-001) | high | open | Ingest `.gitlab/.gitlab-ci.yml` (Slice 2a) | `build-and-ci/` |
| [BL-002](#bl-002) | high | open | Document Maven registry portability (generic) and EnBW Nexus (target-specific) | `migrations/generic/`, `migrations/targets/` |
| [BL-003](#bl-003) | high | open | Ingest root `pom.xml` build, release, and plugin mechanics (Slice 2b) | `build-and-ci/`, `release-and-registries/` |
| [BL-004](#bl-004) | high | open | Ingest module POMs and distribution assembly (Slice 2c) | `build-and-ci/`, `release-and-registries/` |
| [BL-005](#bl-005) | high | open | Ingest git tag and release history (Slice 2d) | `release-and-registries/` |
| [BL-006](#bl-006) | high | open | Capture and distill dependency and security baseline (Phase 3) | `raw/`, `dependencies-and-security/` |
| [BL-007](#bl-007) | high | open | Synthesize CI platform and package registry migration playbooks (Phase 4) | `migrations/generic/`, `migrations/targets/` |
| [BL-008](#bl-008) | high | open | Run initial wiki lint pass and establish ongoing maintenance cadence (Phase 5) | `.wiki/` |
| [BL-009](#bl-009) | low | open | Evaluate parallel GitHub forks for potential consolidation | `migrations/`, `dependencies-and-security/` |

---

## Items

### <a id="bl-001"></a>BL-001 — Ingest `.gitlab/.gitlab-ci.yml` (Slice 2a)

- **Priority:** high
- **Status:** open
- **Added:** 2026-12-20
- **Context:** `.gitlab/.gitlab-ci.yml` is the only CI definition present in the repository. It relies on an internal Docker image (`$INTERNAL_DOCKER_REGISTRY/$INTERNAL_IMAGE_NAME`), pre-populated `~/.m2/settings.xml`, CycloneDX + Dependency-Track, SonarQube, GPG key decoding/signing, Maven Central (`ossrh`), and KGS Nexus (`SNAPSHOT` deploys). Understanding every trigger, variable, secret, and external runner assumption is a prerequisite for migrating off GitLab CI.
- **Goal / Expected Output:**
  - Create `.wiki/build-and-ci/gitlab-ci-pipeline.md` cataloging all stages, jobs, branch/tag rules, commands, and required variables/secrets.
  - Create `.wiki/build-and-ci/external-dependencies.md` explicitly separating verified in-repo requirements from external unknowns (`$BUILD_IMAGE`, `~/.m2/settings.xml` server IDs, runner certificates/network access).
- **Dependencies:** None (ready to execute next).
- **References:** `.gitlab/.gitlab-ci.yml`, [overview.md](./overview.md).

---

### <a id="bl-002"></a>BL-002 — Document Maven registry portability (generic) and EnBW Nexus (target-specific)

- **Priority:** high
- **Status:** open
- **Added:** 2026-12-20
- **Context:** During local tooling verification, Maven resolution via `https://nexus.enbw.com/repository/maven-public/` was validated without modifying `pom.xml`. Separating portable Maven mirror/deployment mechanics from EnBW-specific endpoints establishes the wiki's generica vs. specifica pattern early and documents how builds stay portable between EnBW and external environments.
- **Goal / Expected Output:**
  - Create `.wiki/migrations/generic/maven-registry-portability.md` covering `settings.xml` `<mirror>` mechanics (mirror `<id>` credential lookup, snapshot profile override, non-fallback behavior, `-s` / `MAVEN_ARGS` toggling) and the `${env.DISTRIBUTION_*}` `<distributionManagement>` contract.
  - Create `.wiki/migrations/targets/enbw-nexus.md` capturing EnBW Nexus endpoints (`maven-public`, `maven-releases`, `maven-snapshots`), server IDs, and deployment env vars without any credentials.
- **Dependencies:** None (can be executed alongside [BL-001](#bl-001)).
- **References:** `pom.xml:69-78`, [SCHEMA.md](./SCHEMA.md).

---

### <a id="bl-003"></a>BL-003 — Ingest root `pom.xml` build, release, and plugin mechanics (Slice 2b)

- **Priority:** high
- **Status:** open
- **Added:** 2026-12-20
- **Context:** Root `pom.xml` inherits from `org.apache:apache:29` and configures numerous build, quality, packaging, and release plugins (`flatten-maven-plugin`, `maven-enforcer-plugin`, `maven-gpg-plugin`, `maven-deploy-plugin:2.8.2` with `maven-svn-wagon:1.4`, `buildnumber-maven-plugin`, `apache-rat-plugin:0.13`, `maven-javadoc-plugin:3.1.0`, `maven-checkstyle-plugin:3.0.0`). It also contains metadata pointing to GitHub (`<scm>`, `<ciManagement>`) despite active GitLab CI. Several older plugins may constrain JDK/Maven upgrades or CI portability.
- **Goal / Expected Output:**
  - Create `.wiki/build-and-ci/maven-build-topology.md` (root build section) and `.wiki/release-and-registries/release-and-signing.md`.
  - Verify whether `apache-rat-plugin` or `flatten-maven-plugin` interacts with `.wiki/` or agent pointer files and whether `maven-svn-wagon` / `maven-deploy-plugin:2.8.2` poses migration constraints.
- **Dependencies:** Best done after [BL-001](#bl-001) so CI invocations can be cross-referenced directly with POM configurations.
- **References:** `pom.xml`, [overview.md](./overview.md).

---

### <a id="bl-004"></a>BL-004 — Ingest module POMs and distribution assembly (Slice 2c)

- **Priority:** high
- **Status:** open
- **Added:** 2026-12-20
- **Context:** The reactor declares 19 modules plus 2 archetype template POMs (`chemistry-opencmis-server-archetype`, `chemistry-opencmis-server-extension-archetype`) and a distribution module (`chemistry-opencmis-dist`). Module POMs may hardcode dependency or plugin versions outside root `<properties>`, configure special packaging (WAR, OSGi bundle via Felix, ANTLR code generation, assemblies), or affect which artifacts are published to registries.
- **Goal / Expected Output:**
  - Extend `.wiki/build-and-ci/maven-build-topology.md` with a per-module packaging, deployability, and special-plugin inventory (strictly build/dependency level, excluding CMIS Java framework internals).
  - Identify all module-local dependency/plugin version declarations that must be tracked during security updates.
- **Dependencies:** [BL-003](#bl-003).
- **References:** All 21 non-root `pom.xml` files.

---

### <a id="bl-005"></a>BL-005 — Ingest git tag and release history (Slice 2d)

- **Priority:** high
- **Status:** open
- **Added:** 2026-12-20
- **Context:** Git history and tags show how KGS Software previously bumped `<global.version>`, tagged releases, handled `SNAPSHOT` vs. release commits, and applied past dependency/CVE updates. Recording these conventions prevents accidental breakage of downstream consumers or versioning expectations.
- **Goal / Expected Output:**
  - Update `.wiki/release-and-registries/release-and-signing.md` with observed version-bump, tagging, and branching conventions (with commit/tag citations).
  - Record historical patterns for security/dependency updates if present in git log.
- **Dependencies:** [BL-003](#bl-003).
- **References:** Local git history (`git tag`, `git log`).

---

### <a id="bl-006"></a>BL-006 — Capture and distill dependency and security baseline (Phase 3)

- **Priority:** high
- **Status:** open
- **Added:** 2026-12-20
- **Context:** Primary project goal is maintaining `chemistry-opencmis` and remediating security bugs by replacing outdated dependencies. Local Maven 3.10.3 + JDK 17 + EnBW Nexus mirror are now operational, enabling read-only generation of dependency trees, CycloneDX SBOMs (`cyclonedx-maven-plugin:2.7.9`), and outdated-version reports.
- **Goal / Expected Output:**
  - Capture dated raw snapshots into `.wiki/raw/` (e.g., CycloneDX SBOM, `mvn dependency:tree`, `versions:display-dependency-updates`, `versions:display-plugin-updates`).
  - Create `.wiki/dependencies-and-security/dependency-inventory.md`, `.wiki/dependencies-and-security/security-tooling.md`, and `.wiki/dependencies-and-security/upgrade-constraints.md` (documenting major compatibility boundaries such as Java 17, CXF 4 / Jakarta vs. javax, OSGi, SLF4J/Log4j, HttpClient 4 -> 5, OkHttp).
- **Dependencies:** [BL-003](#bl-003), [BL-004](#bl-004).
- **References:** `pom.xml:108-126`, `.gitlab/.gitlab-ci.yml:24-38`.

---

### <a id="bl-007"></a>BL-007 — Synthesize CI platform and package registry migration playbooks (Phase 4)

- **Priority:** high
- **Status:** open
- **Added:** 2026-12-20
- **Context:** Once current GitLab CI, Maven build/release mechanics, and external assumptions are documented, the distilled facts need to be synthesized into actionable migration guides for moving to source code platforms other than GitLab and package registries other than KGS Maven/Nexus.
- **Goal / Expected Output:**
  - Create generic portability pages under `.wiki/migrations/generic/` (CI pipeline primitives, secret & GPG signing portability, SBOM/CVE gate portability).
  - Create separate target-specific pages under `.wiki/migrations/targets/` for current and candidate targets (e.g., KGS Nexus, Maven Central / Central Portal vs. legacy OSSRH, GitLab CI, GitHub Actions, and any additional platforms selected by the maintainer).
- **Dependencies:** [BL-001](#bl-001), [BL-002](#bl-002), [BL-003](#bl-003), [BL-004](#bl-004), [BL-005](#bl-005).
- **References:** [SCHEMA.md](./SCHEMA.md).

---

### <a id="bl-008"></a>BL-008 — Run initial wiki lint pass and establish ongoing maintenance cadence (Phase 5)

- **Priority:** high
- **Status:** open
- **Added:** 2026-12-20
- **Context:** After Phases 2–4 populate the core wiki pages, a full consistency check is needed to verify cross-references, reconcile open external unknowns, ensure strict generica/specifica separation, and establish repeatable triggers for future `Ingest` / `Query` / `Lint` cycles during dependency/CVE fixes.
- **Goal / Expected Output:**
  - Audit all `.wiki/` pages against live `pom.xml` and CI files for drift, contradictions, orphan pages, and broken relative links.
  - Refine `.wiki/SCHEMA.md` based on lessons learned during Phases 2–4 and log the lint pass in `.wiki/log.md`.
- **Dependencies:** [BL-006](#bl-006), [BL-007](#bl-007).
- **References:** [SCHEMA.md](./SCHEMA.md), [index.md](./index.md), [log.md](./log.md).

---

### <a id="bl-009"></a>BL-009 — Evaluate parallel GitHub forks for potential consolidation

- **Priority:** low
- **Status:** open
- **Added:** 2026-12-20
- **Context:** *(Maintainer observation from browsing GitHub — not yet systematically verified against GitHub fork graphs/commits.)* Alongside the KGS fork (`kgs-software/chemistry-opencmis`), several parallel forks of `chemistry-opencmis` exist on GitHub. Some appear to pursue their own agendas or technology choices, but at least one fork has pulled changes from the KGS fork. Reviewing those forks later may reveal already-solved dependency upgrades, security fixes, build modernizations, or opportunities to consolidate maintenance effort instead of diverging further.
- **Goal / Expected Output:**
  - Inventory notable active parallel forks (URL, base commit / divergence point relative to KGS fork, last activity, Java/Jakarta/CXF/dependency alignment, CI/publishing setup).
  - Assess whether specific fixes or build improvements can be consolidated, cherry-picked, or coordinated upstream/cross-fork.
  - File findings into `.wiki/` (e.g., a fork comparison note under `.wiki/dependencies-and-security/` or `.wiki/migrations/`) once investigated.
- **Dependencies:** None strictly required; more informative after [BL-006](#bl-006) establishes our own dependency/security baseline so forks can be compared against concrete needs.
- **Open Questions:** Which specific GitHub forks have pulled from `kgs-software/chemistry-opencmis`, how active are they, and do their license/technology choices align with our maintenance goals?

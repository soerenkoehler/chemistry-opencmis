---
title: Wiki Index
category: meta
scope: baseline
status: active
last_updated: 2026-12-20
---

# Wiki Index

Read this catalog first when querying or updating `.wiki/`.

## Meta

- [SCHEMA.md](./SCHEMA.md) — Wiki operating contract: scope boundary, generica/specifica separation, epistemic rules, backlog rules, and Ingest/Query/Lint workflows.
- [backlog.md](./backlog.md) — Prioritized maintenance and wiki backlog with operational context (`BL-001`–`BL-009`).
- [log.md](./log.md) — Append-only chronological record of wiki bootstrap, ingestions, queries, and lint passes.
- [raw/README.md](./raw/README.md) — Rules for storing immutable external/generated raw sources without credentials.

## Baseline

- [overview.md](./overview.md) — Verified high-level project coordinates, Java/Maven baseline, CI overview, and current ingestion status.

## Planned Sections (Not Yet Ingested)

Pages will be added iteratively as their corresponding slices are ingested:

- `build-and-ci/` — Slice 2a (`.gitlab/.gitlab-ci.yml`), Slice 2b (root `pom.xml`), Slice 2c (19 module POMs + distribution/archetypes).
- `release-and-registries/` — Release versioning, GPG signing, `<distributionManagement>`, and current registry mechanics.
- `dependencies-and-security/` — Phase 3 dependency/plugin inventory, SBOM/CVE tooling, and upgrade constraints.
- `migrations/generic/` — Target-agnostic CI portability, Maven mirror/registry portability, and signing portability.
- `migrations/targets/` — Target-specific pages (starting with EnBW Nexus, KGS Nexus, Maven Central / OSSRH, GitLab CI, and candidate CI targets).

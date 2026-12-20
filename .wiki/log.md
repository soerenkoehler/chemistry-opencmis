---
title: Wiki Activity Log
category: meta
scope: baseline
status: active
last_updated: 2026-12-20
---

# Wiki Activity Log

Append-only chronological record of wiki operations. Use `grep "^## \[" .wiki/log.md` to inspect recent entries.

## [2026-12-20] bootstrap | Initialize .wiki scaffold and agent pointers

- **Decisions applied:** Tracked `.wiki/` in repository; added agent instruction pointers (`AGENTS.md`, `.github/copilot-instructions.md`, `CLAUDE.md`); enforced separate pages for generic vs. target-specific migration knowledge.
- **Files created:** `.wiki/SCHEMA.md`, `.wiki/index.md`, `.wiki/log.md`, `.wiki/overview.md`, `.wiki/raw/README.md`, `AGENTS.md`, `.github/copilot-instructions.md`, `CLAUDE.md`.
- **Sources inspected:** `pom.xml` (root), `.gitlab/.gitlab-ci.yml`, `README.md`, `.gitignore`.
- **Local environment note:** Local JDK 17 (Amazon Corretto 17.0.21.1) and Maven 3.10.3 verified by maintainer; baseline Maven validation/test commands confirmed passing via `nexus.enbw.com` mirror.
- **Next planned step:** Review Phase 1 schema/scaffold, then start Phase 2 Slice 2a (ingest `.gitlab/.gitlab-ci.yml`).

## [2026-12-20] ingest | Add wiki backlog and seed planned tasks

- **Files created:** `.wiki/backlog.md`.
- **Files updated:** `.wiki/SCHEMA.md` (added Section 6 Backlog Conventions and taxonomy entry), `.wiki/index.md` (cataloged `backlog.md`).
- **Backlog initialized:** Seeded `BL-001`–`BL-008` (`high`) covering all remaining Phase 2–5 plan tasks, plus `BL-009` (`low`) to later evaluate parallel GitHub forks of `chemistry-opencmis` (including forks that pulled from the KGS fork) for potential consolidation.
- **Next planned step:** Execute `BL-001` and `BL-002` (Slice 2a).

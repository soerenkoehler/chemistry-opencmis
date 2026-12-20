# Agent Instructions

This repository maintains a distilled project knowledge base in `.wiki/` focused on project maintenance, dependency/security remediation, build and release processes, and CI/registry migrations.

## Working With `.wiki/`

- **Start here:** Read `.wiki/SCHEMA.md` for scope rules and maintenance workflows, and read `.wiki/index.md` before investigating build, CI, release, dependency, or migration questions.
- **Scope boundary:** Do not invest effort analyzing or modifying OpenCMIS CMIS framework internals unless a specific dependency or build change requires it.
- **Generica vs. Specifica:** Keep target-agnostic migration/portability knowledge and target-specific platform/registry details on separate pages (see `.wiki/SCHEMA.md`).
- **Keep it current:** When ingesting new sources, completing dependency/security updates, or discovering reusable build/migration facts, update the relevant `.wiki/` pages, refresh `.wiki/index.md`, and append an entry to `.wiki/log.md`.
- **No secrets:** Never commit credentials, tokens, or private keys into `.wiki/` or `.wiki/raw/`.

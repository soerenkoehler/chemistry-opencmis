---
title: Wiki Schema and Operating Contract
category: meta
scope: generic
status: active
last_updated: 2026-12-20
---

# LLM Wiki Schema

This document defines the structure, scope, conventions, and maintenance workflows for the distilled project knowledge base in `.wiki/`.

## 1. Purpose and Scope Boundary

- **Primary goal:** Support ongoing maintenance of `chemistry-opencmis`, security remediation (replacing outdated or vulnerable dependencies), and migration of build, CI/CD, and release workflows away from GitLab CI and KGS Maven/Nexus to alternative platforms and package registries.
- **Explicit non-goal:** Do **not** invest effort documenting or modifying OpenCMIS CMIS protocol mechanics or Java framework internals, except where a specific dependency upgrade or build change imposes a concrete API or runtime compatibility constraint.

## 2. Three-Layer Architecture

1. **Raw sources (immutable):**
   - **Live in-repo sources:** Referenced in place rather than duplicated (e.g., `pom.xml`, module POMs, `.gitlab/.gitlab-ci.yml`, `README.md`, git history).
   - **Captured snapshots (`.wiki/raw/`):** Immutable external or generated artifacts such as SBOMs, `mvn dependency:tree` outputs, CVE advisories, and **credential-sanitized** configuration notes. Never modify captured raw files after ingestion, and never commit secrets, tokens, or private keys.
2. **Wiki pages (`.wiki/`):** LLM-maintained Markdown pages distilling raw sources into structured, cross-linked operational knowledge.
3. **Schema (`.wiki/SCHEMA.md`):** This operating contract, co-evolved iteratively with the maintainer.

## 3. Directory Taxonomy and Generica vs. Specifica Rule

Information that applies across platforms/registries (**generica**) must live on separate pages from environment-, vendor-, or platform-specific details (**specifica**). Cross-link between them rather than mixing both concerns on one page.

```text
.wiki/
├── SCHEMA.md                      # This operating contract
├── index.md                       # Content catalog (read first)
├── log.md                         # Append-only chronological record
├── backlog.md                     # Prioritized maintenance/wiki todos with full context
├── overview.md                    # High-level project & operational baseline
├── raw/                           # Immutable captured snapshots (no secrets)
├── build-and-ci/                  # Current build topology, CI stages, external assumptions
├── release-and-registries/        # Current release/signing flow and distribution mechanics
├── dependencies-and-security/     # Dependency/plugin inventory, security tooling, upgrade constraints
└── migrations/
    ├── generic/                   # Target-agnostic portability requirements and checklists (generica)
    └── targets/                   # Vendor/environment-specific pages (specifica)
```

Create subdirectories lazily when their first page is ingested; do not add empty placeholder pages. If a backlog item grows large enough to need extended investigation notes, promote it to `.wiki/backlog/<id>-<slug>.md` and link it from `.wiki/backlog.md`.

## 4. Page Conventions

- **Frontmatter:** Every wiki content page starts with lightweight YAML frontmatter:
  ```yaml
  ---
  title: Short Page Title
  category: build-and-ci | release-and-registries | dependencies-and-security | migrations | meta
  scope: baseline | generic | target-specific
  status: draft | active | superseded
  last_updated: YYYY-MM-DD
  sources:
    - path/to/source
  ---
  ```
- **Epistemic tagging:** Clearly separate:
  - **Verified:** Directly observed in inspected files, command output, or captured raw artifacts (include repo-relative citations such as `pom.xml:69`).
  - **Inferred:** Conclusions derived from verified evidence.
  - **Open / Unknown:** External details not present in the repository (e.g., contents of internal CI images or external `settings.xml`). Track these explicitly until confirmed.
- **Links:** Use relative Markdown links between wiki pages (e.g., `[overview](./overview.md)`). Keep pages concise and scannable.
- **Security hygiene:** Never record passwords, API tokens, private keys, or internal credentials in `.wiki/` or `.wiki/raw/`. Use placeholder names or environment variable names only.

## 5. Standard Operations

Work iteratively in small, reviewable slices rather than one-shot bulk generation.

### Ingest
1. Read the target source(s) (live repo file, command output, or newly added `.wiki/raw/` file).
2. Summarize key findings and open unknowns for maintainer review when significant ambiguities exist.
3. Create or update the relevant wiki pages, preserving the generica/specifica split.
4. Update `.wiki/index.md` so every page is cataloged with a one-line summary.
5. Append a timestamped entry to `.wiki/log.md`.

### Query
1. Read `.wiki/index.md` first to locate relevant pages.
2. Read the targeted wiki pages (and verify against live sources if drift is suspected).
3. Answer with citations.
4. If the query produces reusable synthesis (e.g., a comparison, migration playbook, or upgrade constraint), file it back into `.wiki/`, update `.wiki/index.md`, and log it in `.wiki/log.md`.

### Lint
Periodically audit `.wiki/` against live repository files:
- Flag stale versions or claims superseded by newer commits in `pom.xml` or CI files.
- Identify contradictions across pages, orphan pages (no inbound links from `index.md` or peers), broken relative links, and newly resolved unknowns.
- Update affected pages and append a `lint` entry to `.wiki/log.md`.

## 6. Backlog Conventions (`.wiki/backlog.md`)

Use `.wiki/backlog.md` to track planned ingestions, maintenance tasks, and deferred investigations that need richer context than a code comment:

- **IDs:** Sequential `BL-NNN` identifiers (`BL-001`, `BL-002`, ...) with stable anchors; never reuse an ID.
- **Fields per item:** `Priority` (`high | medium | low`), `Status` (`open | in-progress | blocked | done | dropped`), `Added` (`YYYY-MM-DD`), `Context`, `Goal / Expected Output`, `Dependencies`, and `References` / `Open Questions`.
- **Completion:** When an item is completed, update its status to `done` (in both the summary table and entry), link to the resulting wiki page(s) or commits, and record the completion in `.wiki/log.md`.

## 7. Log Entry Format

`.wiki/log.md` is append-only. Every entry starts with a parseable heading:

```markdown
## [YYYY-MM-DD] <bootstrap|ingest|query|lint> | <Short Title>
```

Followed by brief bullets listing sources read, pages created/updated, and open questions.

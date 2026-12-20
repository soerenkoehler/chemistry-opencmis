# Raw Sources Directory

This directory stores **immutable** captured artifacts that are not live repository source files, for example:

- Generated Maven inspection outputs (`mvn dependency:tree`, CycloneDX SBOMs, effective POM excerpts, outdated dependency reports)
- External CVE advisories or Dependency-Track exports
- Sanitized descriptions of external build environments (e.g., CI runner images or `~/.m2/settings.xml` structure)

## Rules

1. **Immutable:** Treat files placed here as read-only source snapshots. When a newer snapshot is captured (e.g., a new SBOM after dependency upgrades), save it as a new dated file (e.g., `2026-12-20-cyclonedx-bom.json`) rather than overwriting historical evidence unless explicitly instructed.
2. **No secrets:** Never place access tokens, passwords, private GPG keys, or internal credentials in this directory. Redact all sensitive values before saving.
3. **Ingest into `.wiki/`:** Placing a file here is only the first step; distill its relevant findings into wiki pages, update `../index.md`, and record the ingestion in `../log.md`.

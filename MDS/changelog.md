# Changelog (`changelog.md`)

All notable changes to **DaemonONE** are documented in this file. Format follows [Keep a Changelog](https://keepachangelog.com/) conventions.

---

## [0.2.0-pre-dev] - 2026-12-30

### Added
- `PRD.md` (v0.2 Pre-Dev Audited Baseline): Version-controlled Markdown PRD resolving priority contradictions, defining device-authoritative metadata sync, local IPC boundaries, clock-skew handling, and security gates.
- `decisions.md`: Initial Architecture Decision Records (`ADR-001` through `ADR-005`) and tracked `OPEN` Phase 0 decisions.
- `rules.md`: Engineering, Rust/Tokio/SQLite coding standards, naming conventions, security invariants, and Git commit rules.
- `memory.md`: Persistent project memory covering vision, stack, conceptual schema, domain invariants, and pre-dev gaps.
- `changelog.md`: Initialized project changelog.
- Four verified architecture & UML diagrams (Mermaid System/Deployment, PlantUML Use Case, PlantUML Object, Mermaid Activity) aligned with PRD v0.2.

### Changed
- Replaced invalid Multi-Tenant SaaS architecture prompt in `archi.txt` with verified DaemonONE local-first architecture and UML diagram specifications.
- Clarified milestone separation: moved Restricted Task Execution unambiguously to Phase 2 (P1, security-gated) while keeping Discovery, Trust, Opt-In Indexing, Registry, and Offline-Aware Search in Phase 1 (P0 MVP).

### Fixed
- Eliminated SaaS/commercial template residue (multi-tenancy, billing, AARRR revenue metrics, cloud control plane assumptions) that contradicted DaemonONE's local-first north-star.
- Resolved `FR-SVC-03` vs. `FR-SVC-01/02` priority mismatch and added explicit failure-mode handling for local IPC auth, process-group timeouts, clock skew, and SQLite WAL recovery.

### Removed
- Removed unrelated Multi-Tenant SaaS architecture prompt requirements from `archi.txt`.

---

## [0.1.0-pre-dev] - 2026-12-30

### Added
- Initial repository pre-development prompts and baseline documentation: `PRD.txt`, `DaemonONE_Product_Requirements_Document_v0.1.pdf`, `archi.txt`, and `mds.txt`.
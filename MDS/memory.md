# DaemonONE — Long-Term Project Memory (`memory.md`)

**Last Updated:** 2026-12-30  
**Active Branch:** `pre-dev`  
**Current Phase:** Phase 0 — Pre-Development Documentation & Architecture Audit

---

## 1. Project Overview
**DaemonONE** is a local-first distributed computing environment for individual developers who work across multiple personal machines (e.g., laptop, desktop, home server). Each device runs an independent background daemon that provides a single logical view and controlled interaction layer across three decoupled capabilities:
1. **Unified Discovery:** Local-network device discovery (mDNS) and service discovery (DNS-SD).
2. **Unified Resource Management:** Local SQLite registry of devices, resources, services, and system metrics with honest offline/stale last-known state.
3. **Restricted Task Execution (Security-Gated):** Allowlisted, parameter-validated remote task execution returning bounded `stdout`, `stderr`, and exit codes—strictly without unrestricted remote shell access.

---

## 2. Tech Stack
| Layer | Intended Technology | Status |
|---|---|---|
| Core Language & Runtime | Rust + Tokio | Confirmed direction (no `Cargo.toml` yet) |
| Local Persistence | SQLite (WAL mode) | Confirmed direction |
| LAN Discovery | mDNS + DNS-SD | Confirmed direction |
| Peer Transport & Identity | Direct encrypted, mutually authenticated P2P | `OPEN` (`OQ-03`: mTLS Ed25519 vs. Noise) |
| Local Control Interface | Local IPC (UDS / Named Pipe) + CLI | `OPEN` (`OQ-02`: confirm CLI-first) |

---

## 3. Features Completed
- **Source Code:** None yet (repository is in pre-development documentation stage).
- **Documentation Completed (`pre-dev`):**
  - Initial PRD draft (`DaemonONE_Product_Requirements_Document_v0.1.pdf`).
  - Critical PRD audit and aligned Markdown baseline (`PRD.md` v0.2).
  - Corrected system deployment, UML use case, UML object, and activity diagrams (`archi.txt`).
  - Persistent project context files (`decisions.md`, `rules.md`, `memory.md`, `changelog.md`).

---

## 4. Pending Features
- **Phase 0 (Blockers):**
  - Freeze OS matrix (`OQ-01`), CLI/IPC contract (`OQ-02`), cryptographic identity & P2P transport (`OQ-03`), sync model (`OQ-05`), and SQLite physical schema.
- **Phase 1 (MVP — P0):**
  - Daemon lifecycle, config validation, and cryptographic identity generation.
  - mDNS device advertisement & untrusted candidate discovery.
  - Explicit owner approval (key fingerprint verification) & peer revocation.
  - Authenticated encrypted P2P metadata sync & heartbeat state machine (`online`/`stale`/`offline`/`unknown`).
  - Opt-in indexing roots with exclusions, symlink boundary checks, and metadata-only scanning.
  - Local SQLite registry & cross-device search with honest stale/partial states.
  - Local health & redacted diagnostics.
- **Phase 2 (Controlled Operations — P1, Security-Gated):**
  - Target-owned task allowlist config & strict argument/path/env validation.
  - Direct process spawning (no shell), idempotency-key deduplication, timeouts with process-group kill, bounded `stdout`/`stderr`, cancellation, and task history.
  - DNS-SD service discovery (separate service state vs. device state).
  - OS CPU/memory/storage monitoring (`unavailable` when unsupported, never `0`).
  - Manual static peer fallback (for blocked mDNS / VPN overlays) and search filters.

---

## 5. API / IPC & P2P Protocol Summary (`TODO / OPEN`)
Exact wire framing and serialization (e.g., JSON/CBOR/Protobuf over framed TLS/Noise) are **OPEN (`OQ-02`, `OQ-03`)**. Logical operations required:
- **Local IPC (CLI ↔ Local Daemon):**
  - `daemon.health` / `daemon.config.get|set`
  - `peers.list` / `peers.approve` / `peers.reject` / `peers.revoke` / `peers.add_manual` (P1)
  - `roots.add|list|pause|resume|remove`
  - `registry.search` / `device.inspect` / `services.list` (P1)
  - `tasks.catalog` / `tasks.run` / `tasks.status` / `tasks.cancel` / `tasks.history` (P1)
- **Authenticated P2P Protocol (Daemon ↔ Trusted Peer):**
  - `peer.heartbeat` (returns availability + latest `source_seq`)
  - `metadata.sync` (delta/snapshot pull by `source_seq`)
  - `metrics.snapshot` (P1)
  - `task.submit` / `task.status` / `task.cancel` (P1, security-gated)

---

## 6. Database Schema Summary (Conceptual — Physical DDL `TODO` in Phase 0)
Each device maintains its own local SQLite database (`WAL` mode):
- `local_identity`: local `device_id`, public key, display name, config metadata.
- `devices`: `device_id` (PK), `display_name`, `os`, `trust_state` (`pending|trusted|revoked`), `availability_state` (`online|stale|offline|unknown`), `last_seen_local`, `last_source_seq`.
- `indexing_roots`: `root_id` (PK), `device_id`, `path`, `status`, `exclusions_json`.
- `resources`: `resource_id` (PK), `device_id` (FK), `root_id` (FK), `name`, `rel_path`, `resource_type`, `size_bytes`, `mtime_source`, `source_seq`, `observed_local`, `deleted_tombstone`.
- `services` (P1): `service_id` (PK), `device_id` (FK), `service_type`, `host`, `port`, `service_state`, `observed_local`.
- `resource_observations` (P1): `device_id` (FK), `cpu_pct`, `mem_used_mb`, `disk_free_gb` (nullable for unsupported), `source_seq`, `observed_local`.
- `task_definitions` (P1, local target only): `task_id` (PK), `executable`, `arg_schema_json`, `working_dir`, `env_allowlist_json`, `timeout_sec`, `max_output_bytes`, `enabled`.
- `task_executions` (P1): `execution_id` (PK), `idempotency_key` (UNIQUE with `requester_id`), `requester_id`, `target_id`, `task_id`, `status`, `exit_code`, `stdout_bounded`, `stderr_bounded`, `truncated`, `started_at`, `finished_at`.
- `audit_events`: append-only security/operations events (`event_id`, `actor`, `action`, `entity_id`, `outcome`, `timestamp_local`, `details_redacted`).

---

## 7. Important Domain & Business Logic
1. **Discovery ≠ Trust:** mDNS/DNS-SD candidates can never read protected metadata or invoke tasks until explicitly approved via key fingerprint verification.
2. **Device-Authoritative Writes:** Only a resource's owning device mutates its source records (incrementing `source_seq`); peers store read-only cached copies to avoid write conflicts.
3. **Clock-Skew Immunity:** Never compare wall clocks across machines; compute staleness using local `observed_at` and version ordering using source `generation_seq`.
4. **Honest Offline UX:** Offline devices retain cached metadata in SQLite, clearly tagged `offline`/`stale`, with live operations disabled.
5. **Double Authorization Check for Tasks:** Re-verify peer trust/authorization both at request receipt and immediately prior to process spawn; deduplicate via `(requester_id, idempotency_key)`.

---

## 8. Known Issues & Pre-Dev Gaps
- **`archi.txt` Was Wrong:** Original repo `archi.txt` contained a generic Multi-Tenant SaaS architecture prompt; replaced during 2026-12-30 audit.
- **`PRD.txt` & PDF Drift:** Original `DaemonONE_Product_Requirements_Document_v0.1.pdf` had priority contradictions (`P0*` vs. Phase 2), SaaS/AARRR residue, and PDF formatting artifacts; superseded by `PRD.md` v0.2.
- **No Source Code Yet:** Workspace layout, Rust crates, and SQLite migrations remain `TODO` pending Phase 0 sign-off.
- **Open Phase 0 Decisions:** `OQ-01` through `OQ-10` in `PRD.md` and `OPEN-01` through `OPEN-06` in `decisions.md` require team agreement before coding.

---

## 9. Future Roadmap
- **Phase 0 (Foundations):** Freeze architecture, identity/transport protocol, OS matrix, and SQLite DDL.
- **Phase 1 (MVP):** LAN discovery, explicit trust/revocation, opt-in indexing, local SQLite registry, cross-device search, honest offline state, local diagnostics.
- **Phase 2 (Controlled Operations):** Security-gated restricted task execution, DNS-SD services, OS resource metrics, manual peer fallback, search filters.
- **Phase 3 (Hardening & Ecosystem):** OS packaging/installers, redacted diagnostic export, optional container/VM adapters, optional GUI/TUI.
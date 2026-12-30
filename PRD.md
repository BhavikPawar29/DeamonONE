# DaemonONE — Product Requirements Document (PRD)

| Field | Value |
|---|---|
| **Product Name** | DaemonONE |
| **Version** | 0.2 (Pre-Dev Audited Baseline) |
| **Status** | Draft — Pending Phase 0 Architecture & Security Sign-Off |
| **Date** | 2026-12-30 |
| **Branch** | `pre-dev` |
| **Product Category** | Local-first distributed developer environment (personal devices) |
| **Supersedes** | `DaemonONE_Product_Requirements_Document_v0.1.pdf` (audited for contradictions, SaaS boilerplate, and missing security/offline boundaries) |

> **Priority Definitions:**
> - **P0 (Phase 1 — MVP Core):** Required for the first working local-first release (discovery, explicit trust, registry, search, honest offline state).
> - **P1 (Phase 2 — Controlled Operations & Visibility):** Security-gated restricted task execution, DNS-SD service discovery, resource monitoring, and manual peer fallback.
> - **P2 (Future / Post-Validation):** Optional integrations (containers, hypervisors, GUI, cross-network helpers). Never required for MVP.

---

## 1. Vision & North-Star Statement

**North-Star Statement:**
> "DaemonONE provides a unified logical environment for discovering, understanding and interacting with resources distributed across a developer's personal computing devices, while preserving the independence and local capabilities of each device."

### Core Principles
1. **Local-First by Default:** Core discovery, metadata storage, and queries operate locally with zero cloud backend dependency.
2. **Device Independence:** Devices are not pooled into one physical computer. Each machine owns its local state, config, and execution policies.
3. **Explicit Trust:** mDNS/DNS-SD discovery never establishes trust or authorization. Untrusted peers receive zero protected data or execution access.
4. **Least Privilege:** Remote execution is strictly limited to locally allowlisted, parameter-validated task definitions. Unrestricted remote shell is permanently out of scope.
5. **Honest State:** `online`, `stale`, `offline`, and `unknown` states are strictly distinct. Cached metadata must remain accessible offline but never masquerade as live state.
6. **Composable Ecosystem:** DaemonONE complements—and never replaces—Git, Docker, SSH, Tailscale/WireGuard, or Syncthing.

---

## 2. Scope & Explicit Non-Goals

### 2.1 Three Independent Core Capabilities
These capabilities solve related multi-device problems and are decoupled so each can be built, tested, and enabled independently:
1. **Unified Discovery (P0 / P1):** Discover participating personal devices on the local network (mDNS) and advertised development services (DNS-SD).
2. **Unified Resource Management (P0 / P1):** Maintain a local SQLite metadata registry per device, track device availability and system resource metrics, and retain honest last-known metadata offline.
3. **Restricted Task Execution (P1 — Security-Gated):** Execute locally allowlisted, parameter-validated tasks (e.g., build/test) on explicitly authorized peers and return bounded `stdout`, `stderr`, and exit status.

### 2.2 Explicit Non-Goals
- Distributed operating system or Single System Image (SSI).
- Distributed filesystem or file synchronization engine.
- Physical pooling of CPU, RAM, or storage; automatic workload migration/scheduling.
- Unrestricted remote shell, arbitrary command strings, or remote desktop access.
- Multi-tenant SaaS, organizations, billing, subscriptions, cloud control planes, or enterprise fleet management.
- Mandatory telemetry or cloud accounts.

---

## 3. Target Users

- **Primary — Individual Multi-Device Developer / Systems Engineer:** Operates 2–5 personal machines (e.g., laptop, desktop, home server, local VMs) and needs fast resource discovery, honest availability status, and safe remote build/test triggers.
- **Secondary — Homelab Enthusiast / Student / Researcher:** Maintains personal workstations and servers across mixed OS environments with low overhead and clear local diagnostics.
- **Out of Scope for MVP:** Multi-user organizations, team role hierarchies, and delegated fleet administration.

---

## 4. Technical Direction & Architectural Invariants

| Area | Direction | Status |
|---|---|---|
| Core Daemon | Rust + Tokio async runtime | Confirmed direction |
| Local Registry | SQLite (single-writer daemon, WAL mode) | Confirmed direction |
| Local Discovery | mDNS (devices) + DNS-SD (services) | Confirmed direction |
| Peer Communication | Direct encrypted & mutually authenticated P2P | **OPEN (`OQ-03`):** Protocol selection (e.g., mTLS w/ Ed25519 vs. Noise) |
| Local Client Interface | Local IPC (Unix Domain Socket / Named Pipe) + CLI | **OPEN (`OQ-02`):** Confirm CLI-first; no unauthenticated TCP localhost |
| Sync & Source of Truth | **Device-authoritative model:** Each device is the sole writer for its own local resources, services, and tasks. Peers replicate/cache read-only snapshots with `(device_id, generation_seq)` ordering. | Proposed invariant — requires team sign-off (`OQ-05` resolved if accepted) |

---

## 5. Functional Requirements

### 5.1 Discovery & Peer Trust (`FR-DISC`)
| ID | Requirement | Priority | Acceptance Criteria |
|---|---|---|---|
| `FR-DISC-01` | Advertise local device presence on configured LAN via mDNS. | P0 | Awake compatible peer on same LAN detects candidate within 10s when discovery is enabled. |
| `FR-DISC-02` | Discover candidates without granting any trust or data access. | P0 | Newly discovered peers enter `pending/untrusted` state; all protected metadata and task requests return `denied`. |
| `FR-DISC-03` | Owner explicitly approves or rejects candidate peers using verifiable identity (key fingerprint / pairing code). | P0 | Approval verifies cryptographic peer identity before writing `trusted` state; key mismatch blocks connection and forces re-verification. |
| `FR-DISC-04` | Owner revokes a trusted peer at any time. | P0 | Revoked peer is marked `revoked` locally; active authenticated sessions are dropped and subsequent requests are rejected immediately. |
| `FR-DISC-05` | Expose device stable ID, display name, OS/platform, trust state, and local `last_seen_at`. | P0 | Device detail shows all fields; duplicate display names are disambiguated by stable `device_id`. |
| `FR-DISC-06` | Support manual peer address add/retry when mDNS is blocked or across VPNs. | P1 | Valid reachable `host:port` initiates standard identity verification; unreachable input returns actionable diagnostic error. |

### 5.2 Availability & Resource Monitoring (`FR-RES`)
| ID | Requirement | Priority | Acceptance Criteria |
|---|---|---|---|
| `FR-RES-01` | Track and expose distinct `online`, `stale`, `offline`, and `unknown` states. | P0 | Transitions follow configured heartbeat/timeout thresholds with hysteresis; states are never conflated. |
| `FR-RES-02` | Collect local CPU, memory, and storage utilization metrics. | P1 | Observations include value, unit, source `device_id`, `source_seq`, and timestamp. |
| `FR-RES-03` | Record both source observation sequence/time and local receiver `observed_at`. | P0 | Freshness calculations rely on local `observed_at` to avoid cross-device clock-skew corruption. |
| `FR-RES-04` | Distinguish unsupported OS metrics from zero values. | P1 | Unsupported metrics report `unavailable`/`null`, never `0`. |
| `FR-RES-05` | Configure monitoring interval within bounded min/max limits. | P1 | Out-of-bounds intervals are rejected with validation error; valid values persist across restarts. |

### 5.3 Metadata Indexing & Local Registry (`FR-META`, `FR-REG`)
| ID | Requirement | Priority | Acceptance Criteria |
|---|---|---|---|
| `FR-META-01` | Allow owner to explicitly register opt-in indexing roots. | P0 | Unselected directories are never traversed. |
| `FR-META-02` | Collect approved metadata only (name, relative path, type, size, mtime, project markers); never read file contents by default. | P0 | Automated tests confirm no file body reads or secret extraction occur during scans. |
| `FR-META-03` | Bind every resource record to its authoritative `device_id` and `root_id`. | P0 | Every registry entry resolves unambiguously to one source device and root. |
| `FR-META-04` | Detect create, rename, update, and delete events via rescan/watcher and increment `generation_seq`. | P0 | Local mutations update SQLite atomically and propagate tombstones/updates to trusted peers on sync. |
| `FR-META-05` | Support pause, resume, and removal of indexing roots. | P0 | Paused roots cease scanning; removed roots purge active index records per retention policy. |
| `FR-META-06` | Enforce exclusion rules (including safe defaults like `.git`, `node_modules`, `target`) and do not traverse symlinks escaping approved roots. | P0 | Excluded globs and escaping symlinks are skipped and logged safely without daemon failure. |
| `FR-META-07` | Handle unreadable/deleted paths gracefully. | P0 | Inaccessible path marks only that root/entry degraded; remaining roots continue indexing. |
| `FR-REG-01` | Persist unified logical registry (devices, services, resources, observations) in local SQLite. | P0 | All writes execute inside transactions and survive daemon restart. |
| `FR-REG-02` | Retain last-known metadata when a peer goes offline. | P0 | Cached records remain queryable offline and display `offline`/`stale` + `last_seen_at`. |
| `FR-REG-03` | Search resource metadata across local and cached peer records. | P0 | Returns resource descriptor, `device_id`, path/type, and explicit freshness badge. |
| `FR-REG-04` | Distinguish `empty`, `no-results`, `partial-results`, and `error` states. | P0 | Offline peers cause `partial` coverage indicator rather than silent omission or failure. |
| `FR-REG-05` | Never present stale/offline metadata as live reachability. | P0 | Live actions (e.g., remote task launch) are blocked or warned on offline targets. |
| `FR-REG-06` | Filter search results by device, resource type, and availability status. | P1 | Combinable filters narrow results accurately and reset cleanly. |

### 5.4 Service Discovery (`FR-SVC`)
| ID | Requirement | Priority | Acceptance Criteria |
|---|---|---|---|
| `FR-SVC-01` | Discover and represent DNS-SD advertised development services (type, host, port, metadata). | P1 | Valid DNS-SD records appear in registry linked to host device where resolvable. |
| `FR-SVC-02` | Track service reachability separately from host device state. | P1 | An online host may show an `unavailable` service without corrupting device state. |
| `FR-SVC-03` | Treat all DNS-SD advertisement payloads as untrusted, size-bounded input. | P1 (P0 if DNS-SD enabled early) | Oversized/malformed records are dropped without crash; advertisements never trigger automatic execution or trust. |

### 5.5 Restricted Task Execution (`FR-TASK` — Phase 2, Security-Gated)
> **Security Gate:** Task execution MUST remain compiled/configured **disabled by default** until peer authentication, encrypted transport, allowlist validation, process constraints, and revocation checks pass security review.

| ID | Requirement | Priority | Acceptance Criteria |
|---|---|---|---|
| `FR-TASK-01` | Target device owner defines allowlisted tasks by `task_id` in local configuration. | P1 | Requests for unlisted `task_id`s are rejected before process creation. |
| `FR-TASK-02` | Constrain executable path, typed argument schema, working directory, and explicit env allowlist. | P1 | Direct `execve`/argv execution only (no shell invocation); out-of-policy arguments or path traversal are rejected. |
| `FR-TASK-03` | Authenticate and authorize requesting peer before queuing AND again immediately before spawning. | P1 | Untrusted, revoked, or unauthorized peers receive `denied` and no process is spawned. |
| `FR-TASK-04` | Assign unique `execution_id` and track lifecycle: `queued → running → succeeded | failed | timed_out | cancelled | interrupted`. | P1 | Lifecycle transitions persist in target SQLite before and after execution. |
| `FR-TASK-05` | Return exit code and size-bounded `stdout`/`stderr` with explicit truncation markers. | P1 | Output exceeding configured byte cap is truncated safely with `truncated=true`. |
| `FR-TASK-06` | Enforce wall-clock timeout and kill entire child process group on expiry. | P1 | Timed-out task terminates child tree, records `timed_out`, and returns bounded partial output. |
| `FR-TASK-07` | Deduplicate retried task submissions using caller-provided `idempotency_key`. | P1 | Re-sending the same `(requester_id, idempotency_key)` returns existing `execution_id` without spawning a second process. |
| `FR-TASK-08` | Retain bounded local task history (requester, target, `task_id`, timestamps, status, exit code). | P1 | History is queryable locally and omits secrets/env values. |
| `FR-TASK-09` | Support cancellation for running/queued tasks where task policy permits. | P1 | Authorized cancel request terminates process group and records `cancelled`. |
| `FR-TASK-10` | Permanently prohibit arbitrary remote shell execution. | P1 (Invariant) | Security test suite verifies arbitrary commands, shell metacharacters, and unlisted binaries are rejected. |

### 5.6 Operations & Diagnostics (`FR-OPS`)
| ID | Requirement | Priority | Acceptance Criteria |
|---|---|---|---|
| `FR-OPS-01` | Persist device display name, discovery toggle, and local settings with config validation. | P0 | Invalid config rejects startup/reload with actionable message and preserves last valid config. |
| `FR-OPS-02` | Expose local health/diagnostics (daemon, SQLite status, discovery status, peer states, recent errors). | P0 | Available locally without network; strictly redacts private keys, tokens, and secrets. |
| `FR-OPS-03` | Recover automatically from transient network/mDNS outages with bounded exponential backoff. | P0 | Network drop and restore recovers peer sessions without manual daemon restart. |
| `FR-OPS-04` | Export redacted diagnostic bundle. | P2 | Bundle excludes keys, tokens, file contents, and raw sensitive paths. |

---

## 6. Security & Authorization Model

1. **Local Control Boundary:** Local CLI/client communicates with the daemon over OS-protected local IPC (Unix domain socket with `0600` permissions on Linux/macOS; ACL-restricted Named Pipe on Windows). Unauthenticated localhost TCP is prohibited.
2. **Peer Identity:** Every daemon generates a persistent cryptographic device keypair at initialization. Stable `device_id` is derived from the public key fingerprint.
3. **Trust Lifecycle:** `untrusted/candidate` → (explicit owner fingerprint verification) → `trusted` → (explicit owner action) → `revoked`. Key changes for an existing `device_id` or display name invalidate trust and require explicit re-verification.
4. **Transport Security:** All non-discovery peer messages (metadata sync, health checks, task requests) require mutually authenticated encrypted transport (specific cipher/protocol pending `OQ-03`).
5. **No Shell Execution:** Tasks invoke executables via direct OS argument arrays (`std::process::Command` / `tokio::process::Command`), never via `sh -c` or `cmd /C`.
6. **Audit Logging:** Security events (trust changes, policy edits, task accept/deny, task lifecycle, root changes) are logged distinctly from operational logs with redaction of secrets.

---

## 7. Offline, Sync & Failure-Mode Semantics

### 7.1 Device Availability State Machine
- **`unknown`**: Initial state on startup before first probe or discovery observation.
- **`online`**: Valid authenticated heartbeat/sync received within `T_fresh` (e.g., 60s — configurable).
- **`stale`**: Authenticated heartbeat missed beyond `T_fresh` but within `T_offline`, OR cached data exists while live probe is pending.
- **`offline`**: Peer missed reachability beyond `T_offline` or emitted graceful shutdown; cached SQLite records remain searchable with `offline` badge and `last_seen_at`.

### 7.2 Failure Modes & Recovery
| Failure Mode | Required Behavior |
|---|---|
| **mDNS blocked (VLAN / firewall / AP isolation)** | Surface diagnostic warning; never claim zero peers exist; allow manual peer fallback (P1). |
| **Clock skew between devices** | Never compare wall-clock timestamps across devices for ordering; use per-source monotonic `generation_seq` for metadata freshness and receiver local `observed_at` for age. |
| **Caller disconnects mid-task** | Target completes task and persists terminal result for a bounded TTL (`TODO: define TTL`); caller marks `interrupted/unknown` until reconciled on reconnect. |
| **Daemon crash / restart during write** | SQLite WAL transactions preserve registry consistency; any tasks stuck in `running` at daemon startup are transitioned to `interrupted`. |
| **SQLite locked / disk full / corrupt** | Bounded busy timeout; surface explicit storage error; halt unsafe writes; provide integrity check and local rebuild/recovery instructions. |
| **Large directory / symlink loop** | Enforce max entry depth, bounded worker queues, default ignore patterns, and no out-of-root symlink traversal. |

---

## 8. Non-Functional Requirements (Provisional Reference Targets)

> All numeric targets require a documented reference environment (hardware, OS, LAN, dataset) before sign-off (`OQ-19`).

| ID | Category | Provisional Target |
|---|---|---|
| `NFR-PERF-01` | Local Search Latency | p95 ≤ 1s for 10,000 SQLite metadata records on reference hardware. |
| `NFR-PERF-02` | LAN Discovery | ≥ 95% of awake same-LAN peers detected within 10s. |
| `NFR-PERF-03` | Metadata Propagation | Online peer metadata updates visible within 60s p95. |
| `NFR-PERF-04` | Task Dispatch Overhead | p95 ≤ 500ms LAN dispatch overhead (excluding task runtime). |
| `NFR-RES-01` | Idle CPU | Median < 1% over 15 minutes when idle. |
| `NFR-RES-02` | Idle Memory | < 100 MB RSS when idle (indexing paused/idle). |
| `NFR-REL-01` | Crash Stability | < 1 unexpected crash per 100 device-days in pilot testing. |
| `NFR-SEC-01` | Access Control | 0 unauthorized metadata reads or task executions in security test suite. |
| `NFR-PRIV-01` | Telemetry | Zero remote telemetry by default. |

---

## 9. Phased Roadmap & MVP Definition

### Phase 0 — Foundations (Current Gate)
- **Scope:** Freeze OS matrix (`OQ-01`), CLI/IPC contract (`OQ-02`), cryptographic identity & encrypted P2P transport (`OQ-03`), SQLite schema & sync model, task allowlist schema, and threat model.
- **Exit Criteria:** Architecture, security model, and ADRs in `decisions.md` signed off.

### Phase 1 — MVP (Local Multi-Device Awareness — All `P0`)
- **MVP Complete Statement:** A developer can run DaemonONE on ≥2 supported personal devices on a LAN, explicitly verify and trust peers, index opt-in resource roots (metadata only), search across devices from any trusted peer, and observe accurate `online`/`stale`/`offline` freshness states with zero cloud dependency and untrusted peers blocked.
- **Task Execution Status:** Explicitly disabled unless Phase 2 security gate passes.

### Phase 2 — Controlled Operations & Visibility (All `P1`)
- **Scope:** Security-gated restricted task execution (`FR-TASK-01`–`10`), DNS-SD service discovery (`FR-SVC-01`–`03`), OS CPU/memory/storage monitoring (`FR-RES-02, 04, 05`), search filters (`FR-REG-06`), and manual peer fallback (`FR-DISC-06`).
- **Exit Criteria:** Security test suite passes (no shell injection, revocation enforced, timeouts/process-group kills verified).

### Phase 3 — Hardening & Ecosystem (`P2`)
- **Scope:** Packaging/installers per OS, redacted diagnostic export, optional container/VM metadata adapters, optional GUI/TUI if validated.

---

## 10. Open Questions Register (`OPEN`)

| ID | Question | Owner | Needed By |
|---|---|---|---|
| `OQ-01` | Exact MVP OS & version support matrix (Linux / Windows / macOS)? | Engineering | Phase 0 |
| `OQ-02` | Confirm CLI + local IPC (UDS/Named Pipe) for Phase 1; defer GUI/TUI? | Product / Eng | Phase 0 |
| `OQ-03` | Peer identity & encrypted transport protocol (mTLS Ed25519 vs. Noise)? | Security / Eng | Phase 0 |
| `OQ-04` | Binary peer trust vs. per-peer task ACLs in Phase 2? | Security / Eng | Phase 2 |
| `OQ-05` | Confirm device-authoritative sync model + metadata retention TTL? | Engineering | Phase 0 |
| `OQ-06` | Indexing granularity in MVP: projects + bounded files vs. projects/services only? | Product / Eng | Phase 0 |
| `OQ-07` | Active/queued task policy upon peer revocation (kill immediately vs. reject new)? | Security / Eng | Phase 2 |
| `OQ-08` | Task execution OS isolation level per platform (user perms vs. sandbox)? | Security / Eng | Phase 2 |
| `OQ-09` | Target result retention TTL for tasks where caller disconnected mid-run? | Engineering | Phase 2 |
| `OQ-10` | Reference hardware/OS/LAN specification for NFR benchmarking? | QA / Eng | Phase 1 |
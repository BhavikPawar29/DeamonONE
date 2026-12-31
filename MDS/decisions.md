# Architectural & Product Decisions (`decisions.md`)

This document tracks confirmed and pending (`OPEN`) technical and product decisions for **DaemonONE**.

---

## ADR-001: Logical Unification Without Physical Pooling or Cloud Control Plane
- **Date:** 2026-12-30
- **Status:** Accepted
- **Context / Problem:** Developers working across laptops, desktops, and home servers struggle to locate projects, check availability, and trigger routine builds without manually SSHing into each host.
- **Decision Taken:** Build DaemonONE as a local-first, peer-to-peer logical coordination layer running an independent daemon on each personal device. Exclude distributed OS, distributed filesystem, file synchronization, CPU/RAM pooling, and multi-tenant SaaS capabilities.
- **Reasoning:** Preserves device autonomy, avoids cloud lock-in, keeps the failure blast radius local, and complements existing tools (Git, SSH, Docker, Tailscale, Syncthing).
- **Alternatives Considered:**
  1. Hosted multi-tenant SaaS control plane (rejected — violates local-first principle and adds unnecessary cloud complexity).
  2. Distributed filesystem / Single System Image (rejected — extreme complexity and conflicts with device independence).
- **Impact on Project:** Eliminates SaaS/billing/organization infrastructure; enforces that every feature must work offline or on a local LAN without cloud services.

---

## ADR-002: Core Stack — Rust, Tokio, SQLite, mDNS/DNS-SD
- **Date:** 2026-12-30
- **Status:** Accepted (Direction)
- **Context / Problem:** Each personal machine must run a low-overhead background daemon capable of concurrent networking, filesystem watching, and durable local metadata storage.
- **Decision Taken:** Target **Rust** with **Tokio** (async runtime), **SQLite** (local WAL-mode metadata registry), and **mDNS/DNS-SD** (zero-config LAN discovery).
- **Reasoning:** Rust provides memory safety and low idle CPU/RAM overhead (<1% CPU, <100 MB RAM provisional target); SQLite provides embedded transactional persistence with zero external DB daemon; mDNS/DNS-SD works natively on LANs without central DNS.
- **Alternatives Considered:**
  1. Go + BoltDB/Badger (viable, but Rust + SQLite was selected for strict type/memory safety and rich relational search).
  2. Python/Node.js daemon (rejected — higher idle memory footprint and packaging friction across personal devices).
- **Impact on Project:** Single native binary per OS; requires careful cross-platform abstractions for OS metrics, paths, IPC, and mDNS.

---

## ADR-003: Discovery Never Establishes Trust; Restricted Allowlist Execution Only
- **Date:** 2026-12-30
- **Status:** Accepted
- **Context / Problem:** mDNS/DNS-SD broadcasts are unauthenticated and spoofable on shared LANs (cafes, dorms, offices). Exposing remote execution over discovered peers creates severe RCE risk.
- **Decision Taken:** Strictly separate discovery from trust. Discovered peers start `untrusted` with zero protected access. Remote execution is limited to target-owner-configured `task_id` allowlists using direct executable invocation (no shell interpolation) and is security-gated to Phase 2.
- **Reasoning:** Prevents lateral movement and arbitrary shell exposure while still enabling controlled remote build/test workflows.
- **Alternatives Considered:**
  1. Auto-trust peers on the same subnet (rejected — trivially spoofable).
  2. Wrapping SSH for arbitrary shell commands (rejected — violates least-privilege scope and duplicates SSH).
- **Impact on Project:** Requires cryptographic device identity, explicit owner verification/revocation, and a formal security gate before enabling task execution.

---

## ADR-004: Device-Authoritative Metadata Registry & Freshness Model
- **Date:** 2026-12-30
- **Status:** Proposed (Pending Team Sign-Off — `OQ-05`)
- **Context / Problem:** PRD v0.1 left multi-device metadata sync and conflict resolution unresolved (`OQ-05`, `OQ-06`) and risked clock-skew bugs when comparing timestamps across machines.
- **Decision Taken:** Each device is the sole authoritative writer for its own local resources, services, and metrics, stamped with a per-device monotonic `generation_seq`. Trusted peers replicate read-only snapshots into their local SQLite cache stamped with receiver-local `observed_at`.
- **Reasoning:** Eliminates multi-writer merge conflicts entirely, guarantees offline search over last-known data, and prevents clock skew from corrupting staleness detection.
- **Alternatives Considered:**
  1. Primary/coordinator server device (rejected — single point of failure when coordinator sleeps/disconnects).
  2. Multi-master CRDT sync across all entities (rejected — unnecessary complexity when each resource belongs to one physical host).
- **Impact on Project:** Simplifies SQLite schema and P2P sync protocol; offline devices cleanly preserve stale cached rows without conflicting writes.

---

## ADR-005: Security-Gated Phasing (Phase 1 Awareness MVP → Phase 2 Tasks)
- **Date:** 2026-12-30
- **Status:** Proposed (Resolves PRD v0.1 P0* vs. Phase 2 Contradiction)
- **Context / Problem:** PRD v0.1 labeled task execution as both `P0*` and `Phase 2 / P1`, creating ambiguity for initial implementation.
- **Decision Taken:** Assign Discovery, Trust, Opt-In Indexing, Local Registry, Search, and Honest Offline State to **Phase 1 (P0 MVP)**. Assign Restricted Task Execution, DNS-SD Service Discovery, Resource Monitoring, and Manual Peer Fallback to **Phase 2 (P1)**, gated on Phase 0 security review.
- **Reasoning:** Delivers usable multi-device visibility quickly while ensuring remote code execution is never rushed ahead of identity, transport, and process-isolation hardening.
- **Alternatives Considered:**
  1. Ship task execution in Phase 1 (rejected — blocks MVP on full security audit and cross-platform process isolation).
- **Impact on Project:** Clear milestone exit criteria; task runner stays disabled by default during Phase 1.

---

## Pending Decisions (`OPEN` — Must Resolve in Phase 0)

| ID | Topic | Open Question | Impact |
|---|---|---|---|
| `OPEN-01` | Peer Transport & Identity (`OQ-03`) | Choose between **mTLS with self-signed Ed25519 certs** vs. **Noise Protocol (`snow`) over TCP/QUIC** and define pairing fingerprint UX. | Blocks authenticated P2P transport and Phase 1 sync. |
| `OPEN-02` | Primary Client Surface (`OQ-02`) | Confirm **CLI + Local IPC** (Unix Domain Socket / Windows Named Pipe) for MVP and defer TUI/GUI. | Defines local daemon API contract. |
| `OPEN-03` | OS Support Matrix (`OQ-01`) | Confirm exact MVP OSes (e.g., Linux + Windows 11, or Linux + macOS + Windows). | Drives CI matrix, mDNS crate choice, and path/process adapters. |
| `OPEN-04` | Indexing Granularity (`OQ-06`) | Index declared projects + bounded files vs. projects and services only in Phase 1? | Drives SQLite schema size and scanner complexity. |
| `OPEN-05` | Revocation & Active Tasks (`OQ-07`) | Terminate running tasks immediately upon peer revocation, or only reject new/queued tasks? | Affects task runner cancellation hooks. |
| `OPEN-06` | Task Permission Granularity (`OQ-04`) | Binary device trust vs. per-peer task ACLs in Phase 2? | Affects `peer_trust` and `task_policy` schema. |
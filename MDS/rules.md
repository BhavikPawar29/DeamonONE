# Project Rules & AI Engineering Guardrails (`rules.md`)

All contributors and AI coding assistants working on **DaemonONE** must strictly adhere to these rules.

---

## 1. Architectural & Scope Guardrails
- **Local-First Invariant:** Never introduce mandatory cloud backends, SaaS tenants, organizations, billing, or external analytics.
- **Preserve Device Independence:** Never design features assuming shared physical RAM/CPU pooling or a distributed filesystem.
- **Never Break Existing Functionality:** Do not modify working code, schemas, or CLI contracts outside the requested task unless explicitly instructed.
- **No Unverified Claims:** Never invent benchmarks, test results, or claim unimplemented modules exist. Mark unresolved items explicitly as `TODO` or `OPEN`.

---

## 2. Coding Standards (Rust / Tokio / SQLite)
- **Language & Formatting:** Standard Rust idioms (`rustfmt`, `clippy --all-targets -- -D warnings` with zero warnings tolerated on CI).
- **Error Handling:**
  - Use `thiserror` for structured domain/library errors and `anyhow` only at top-level CLI/binary boundaries (exact crates `TODO: confirm in Cargo.toml`).
  - **No `.unwrap()` or `.expect()` in production daemon paths** (allowed only in unit tests or proven-infallible static invariants with comment).
- **Async Discipline (Tokio):**
  - Never perform blocking filesystem scans, heavy hashing, or synchronous SQLite calls directly on Tokio async worker threads; offload via `tokio::task::spawn_blocking` or dedicated worker channels.
  - Bound all channels (`mpsc::channel(capacity)`), queues, and incoming network message sizes to prevent OOM/DoS.
- **SQLite Discipline:**
  - Enable `WAL` mode and foreign keys on connection init.
  - Use parameterized queries exclusively—never string-interpolate SQL.
  - Wrap multi-step state mutations in explicit transactions.
- **Cross-Platform Safety:**
  - Never hardcode `/` or `\` path separators; use `std::path::Path` / `PathBuf` and normalize stored relative paths consistently.
  - Explicitly represent unsupported OS metrics as `Option::None` (`unavailable`), never `0`.

---

## 3. Folder Structure Rules (`TODO: Confirm exact workspace layout in Phase 0`)
Preserve existing repository files and paths. Proposed Cargo workspace structure once implementation begins:

```text
DaemonONE/
├── PRD.md                    # Audited PRD source of truth
├── archi.txt                 # Verified architecture & UML diagram specs
├── decisions.md              # Architecture Decision Records (ADRs)
├── rules.md                  # AI & engineering rules (this file)
├── memory.md                 # Persistent project context
├── changelog.md              # Chronological change log
├── Cargo.toml                # [TODO: Phase 1] Workspace manifest
├── crates/                   # [TODO: Phase 1]
│   ├── daemon-core/          # Domain models, state machine, traits
│   ├── daemon-net/           # mDNS/DNS-SD discovery & authenticated P2P transport
│   ├── daemon-store/         # SQLite migrations, queries, cache logic
│   ├── daemon-exec/          # [Phase 2] Allowlisted task validator & process runner
│   ├── daemon-bin/           # Background daemon entrypoint (daemononed)
│   └── daemon-cli/           # Local CLI client talking over IPC
└── docs/                     # Supplemental architecture/security/ops docs
```

---

## 4. Naming Conventions
- **Rust:** `snake_case` for modules, functions, variables, and SQLite tables/columns; `PascalCase` for structs, enums, and traits; `SCREAMING_SNAKE_CASE` for constants.
- **Requirement & Doc IDs:** Keep stable prefixes (`FR-DISC-##`, `FR-RES-##`, `FR-META-##`, `FR-REG-##`, `FR-SVC-##`, `FR-TASK-##`, `FR-OPS-##`, `NFR-*`, `ADR-###`, `OQ-##`).
- **State Vocabulary:** Use the exact PRD taxonomy everywhere (code, DB, CLI, docs):
  - Availability: `online`, `stale`, `offline`, `unknown`
  - Trust: `pending`, `trusted`, `revoked`
  - Task Lifecycle: `queued`, `running`, `succeeded`, `failed`, `timed_out`, `cancelled`, `interrupted`

---

## 5. CLI & UX Consistency Rules
- **Honest Freshness:** Every search result or device status output must display its freshness state (`online`, `stale`, `offline`, `unknown`) and `last_seen_local` timestamp. Never render stale data as live.
- **Distinguishable States:** Explicitly differentiate `empty` (no roots/peers configured), `no results`, `partial results` (some peers offline), `unauthorized`, and `error`.
- **Accessibility & Scriptability:** CLI output must not rely on color alone and should support machine-readable output (e.g., `--json`) alongside human-readable tables (`TODO: confirm flags in Phase 0`).

---

## 6. Security & Environment Variable Rules
- **Discovery ≠ Trust:** Never serve protected metadata or accept tasks from unauthenticated or unapproved peers.
- **Zero Shell Execution:** Remote tasks MUST spawn executables directly via argv arrays (`Command::new(exe).args(validated_args)`). Never invoke `sh -c`, `bash -c`, `cmd /C`, or PowerShell strings.
- **Local IPC Only:** Bind local CLI control to OS-permissioned Unix Domain Sockets (`0600`) or ACL-restricted Windows Named Pipes—never unauthenticated `0.0.0.0` or `127.0.0.1` HTTP ports.
- **Secret Hygiene:**
  - Never commit private keys, certificates, `.env` files, or local SQLite databases (`*.db`, `*.db-wal`, `*.db-shm`) to Git.
  - Redact keys, tokens, credentials, and environment values from all logs, task history, and diagnostic exports.
  - Task processes must receive a **minimal allowlisted environment** (`env_clear()` + explicit safe variables), never inheriting the daemon's full environment blindly.
- **Input Bounds:** Validate and cap all mDNS/DNS-SD records, P2P frames, path lengths, argument lengths, and task `stdout`/`stderr` byte sizes.

---

## 7. Git & Commit Rules
- **Branching:** Pre-development docs and architecture work go on `pre-dev`; keep `main` clean until milestones pass review.
- **Commit Format (Conventional Commits):**
  - `docs(prd): audit and align PRD v0.2 with local-first scope`
  - `docs(arch): replace SaaS prompt in archi.txt with DaemonONE UML diagrams`
  - `feat(discovery): implement mDNS candidate listener`
  - `fix(store): enforce WAL mode on SQLite initialization`
  - `sec(exec): reject path traversal in task working directory`
- **Atomic Commits:** Keep documentation, refactoring, and feature changes in separate, reviewable commits. Never force-push shared branches.
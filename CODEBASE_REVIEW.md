# Codebase Review: beads_rust (`br`)

**Reviewed:** 2026-03-05
**Version:** 0.1.21
**Language:** Rust (Edition 2024, requires nightly 1.88+)
**License:** MIT

---

## What It Is

`br` is a local-first, git-friendly issue tracker designed for AI coding agents. It stores issues in SQLite for fast queries and exports to JSONL for git-based collaboration. It's a Rust port of Steve Yegge's [beads](https://github.com/steveyegge/beads), frozen at the "classic" SQLite + JSONL architecture.

**Core use case:** Track issues locally inside a repository without requiring external services, internet, or accounts. Designed so AI agents can read/write issues via `--json` flags.

---

## Verdict: Worth Using?

**Yes, for its intended use case.** If you need a local, offline, dependency-aware issue tracker that plays well with AI agents and git workflows, this is a solid and well-engineered tool. If you need collaborative project management with a GUI, this is not it.

**Recommended if you:**
- Use AI coding agents (Claude Code, Cursor, etc.) and want structured task management they can read/write
- Want issue tracking that lives in the repo and works offline
- Need dependency tracking between issues (blocked/ready analysis)
- Value a single-binary CLI with zero external dependencies at runtime

**Not recommended if you:**
- Need multi-user collaboration features (notifications, assignment workflows)
- Want a web UI or GUI
- Need integration with Jira/Linear/GitHub Issues as your primary tracker
- Are uncomfortable depending on nightly Rust and a non-mainstream SQLite library

---

## Strengths

### 1. Code Quality is High
- **54,564 lines** of Rust across 80 source files -- substantial but not bloated for what it does
- **`unsafe` code is forbidden** (`#![forbid(unsafe_code)]` + `[lints.rust] unsafe_code = "forbid"`)
- **Clippy pedantic + nursery** lints are enforced at deny level
- **Zero TODO/FIXME/HACK comments** in source -- unusually clean
- **Only 4 uses of `panic!`** in the entire source tree (in CLI argument parsing, which is appropriate)
- **Well-structured error handling:** Custom `BeadsError` enum with `thiserror`, structured JSON error output for agents, proper exit codes

### 2. Extensive Test Suite
- **~2,413 test cases** across 180 files
- Multiple testing strategies:
  - Unit tests (inline `#[cfg(test)]` modules)
  - Integration tests (100+ files in `tests/`)
  - End-to-end CLI tests (`e2e_*.rs` files using `assert_cmd`)
  - Property-based tests (`proptest_*.rs`)
  - Conformance tests against original beads behavior
  - Snapshot tests (via `insta`)
  - Benchmark tests (via `criterion`)
  - Regression tests (`repro_*.rs` -- tests for specific bugs)
- Test infrastructure is well-organized: shared harness in `tests/common/`

### 3. Clean Architecture
- Clear module separation: `cli/` -> `storage/` -> `model/` -> `sync/`
- Commands are isolated in individual files (`src/cli/commands/*.rs`)
- Storage layer is abstracted behind `SqliteStorage`
- Sync layer handles JSONL import/export with collision detection
- Configuration is layered (file -> env -> CLI flags)

### 4. Agent-First Design
- Every command supports `--json` for machine-readable output
- `--robot` flag for simplified agent consumption
- Structured error output in JSON for programmatic handling
- `--quiet` and `--no-color` flags for non-interactive use
- Schema command exports JSON Schema for validation

### 5. Robust Feature Set
- Full issue lifecycle: create, update, close, reopen, delete
- Dependency tracking with cycle detection and blocked/ready analysis
- Labels, epics, comments, audit trail
- JSONL sync with conflict detection and history backups
- `doctor` command for self-diagnostics
- `lint` command for issue quality checks
- Graph output (Mermaid format)
- Shell completions
- Self-update mechanism (optional feature)

### 6. Safety-Conscious
- Never touches git automatically -- all git operations are explicit
- Path traversal protection on sync paths
- Git directory write protection
- Atomic file writes for JSONL export
- WAL checkpointing for SQLite durability
- Lock timeout configuration for concurrent access

---

## Concerns

### 1. `fsqlite` (frankensqlite) Dependency -- Medium Risk
The project uses `fsqlite`, a pure-Rust SQLite reimplementation from a GitHub `main` branch (not a stable release). This is the biggest risk:
- **14 transitive crates** all pinned to git HEAD via `[patch.crates-io]`
- The library is from the same author's GitHub (`Dicklesworthstone/frankensqlite`)
- Pure-Rust SQLite implementations are ambitious -- potential for edge cases vs. battle-tested C SQLite
- If `frankensqlite` has bugs or becomes unmaintained, you inherit them
- Build times are affected (3+ minutes for a clean build)

**Mitigation:** The project explicitly forbids unsafe code, so at least there's no memory corruption risk. The extensive test suite also exercises the storage layer heavily.

### 2. Nightly Rust Requirement
- Requires Rust edition 2024 and `rust-version = "1.88"` (nightly)
- Uses unstable features: `clap`'s `unstable-ext`, `let-else` chains in `if let`
- This means you can't build with stable Rust, which may be a friction point

### 3. High `unwrap()` Count -- Low Risk
- **1,121 `unwrap()` calls** and **319 `expect()` calls** across source files
- Many are in formatting/display code and CLI command handlers where panics are acceptable
- The `forbid(unsafe_code)` and structured error types suggest this is a style choice for known-good paths rather than carelessness
- Core storage and sync paths use proper `Result` propagation

### 4. Some Large Files
- `src/storage/sqlite.rs` -- 6,237 lines
- `src/sync/mod.rs` -- 5,098 lines
- `src/cli/mod.rs` -- 2,435 lines
- `src/config/mod.rs` -- 2,239 lines

These could benefit from further decomposition, though the internal organization is reasonable.

### 5. Single Maintainer Project
- Repository and all key dependencies (`frankensqlite`, `rich_rust`, `toon_rust`) appear to come from the same author
- Bus factor of 1 for the entire dependency chain
- Version 0.1.x signals pre-1.0 maturity

---

## Metrics Summary

| Metric | Value |
|--------|-------|
| Source lines (src/) | 54,564 |
| Source files | 80 |
| Test files (tests/) | 100+ |
| Test cases | ~2,413 |
| `unsafe` blocks | 0 (forbidden) |
| `panic!` calls | 4 |
| Dependencies | 30+ direct |
| Clippy lint level | pedantic + nursery (deny) |
| Edition | 2024 (nightly) |

---

## Bottom Line

This is a well-crafted, opinionated tool that does one thing well: local issue tracking for AI-assisted development workflows. The code quality is above average for a 0.1.x project -- forbidden unsafe code, extensive testing, clean error handling, and enforced strict lints.

The main risks are the `frankensqlite` dependency (unproven pure-Rust SQLite) and nightly Rust requirement. If you're comfortable with those trade-offs and the use case fits your workflow, it's worth adopting. If you need production-grade SQLite guarantees or stable Rust, wait for those concerns to be addressed.

**Rating: 7.5/10** -- High quality code with a focused purpose, tempered by dependency risk and pre-1.0 maturity.

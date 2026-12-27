# Agent Instructions

This repository is the `SnmpWrap` C++17 SNMP SDK. Treat it as an SDK and package project, not as a standalone CLI, gateway, or monitoring application.

## Source Of Truth

- Canonical implementation specification: `docs/spec.md` (consolidates wayfinder decision tickets #2–#7).
- Canonical engineering rules: `AGENTS.md`, `README.md`, `DEPENDENCY_POLICY.md`, `docs/adr/`, `docs/conformance_evidence.md`, and `GLOSSARY.md`.
- Wayfinder map: GitHub issue #1 with child decision tickets #2–#7; local mirror at `.scratch/snmp-sdk-spec/`.

## Current Phase

**Specification complete; implementation not started.** Do not write product code until a new implementation effort is opened from `docs/spec.md`. Do not assert conformance numbers or performance claims that have not been measured.

## Public SDK Boundary

- Public headers live only under `sdk/include`, `sdk/core/include`, `sdk/protocol/include`, `sdk/transport/include`, `sdk/manager/include`, `sdk/agent/include`.
- Public API must remain C++17 and exception-free across its boundary: use `core::Result<T>` / `core::Error`.
- Public headers must not include platform socket headers (`<winsock2.h>`, `<sys/socket.h>`, `<netinet/in.h>`), expose transport implementation details, or include third-party headers other than `tl/expected.hpp`. The `sdk_boundary` gate enforces this.
- If you add or change a public header, add an independent compile fixture under `tests/sdk/public_headers/`. The private BER header belongs under `sdk/protocol/src/` and is excluded from public includes and installs.
- If you add or rename package targets, update `CMakeLists.txt`, `tests/fixtures/package_smoke/`, `tests/CMakeLists.txt`, and `DEPENDENCY_POLICY.md` together.

## Build Options And Package Contract

- Optional features stay opt-in. Dependencies are bundled by default (`third_party/tl/expected.hpp`, CC0); `CXXSNMP_USE_SYSTEM_DEPS=ON` switches to `find_package(tl-expected CONFIG REQUIRED)` without installing bundled headers.
- Default builds must not pull in SNMPv3 crypto or any runtime dependency beyond the C++ standard library.
- Run the release gates in a test-enabled full SDK configuration. Once implemented, configure with `cmake -S . -B out/build/release -DCXXSNMP_BUILD_TESTS=ON -DCMAKE_BUILD_TYPE=Release`, build with `cmake --build out/build/release --config Release`, and run `ctest --test-dir out/build/release -C Release --output-on-failure`.
- Required release-blocking gates: `protocol`, `protocol_coverage`, `manager_agent_loopback`, `agent_registry`, `public_targets`, `public_header_*`, `sdk_boundary`, `package_smoke`, `release_gate_manifest`. Register each through `snmpwrap_mark_release_blocking()`.

## Protocol And Conformance Work

- `*_encode*` and `*_decode*` coverage must stay symmetric; run `python scripts/check_protocol_model_coverage.py --source .`.
- Do not update conformance percentages in README/docs unless `docs/conformance_evidence.md` has been regenerated from actual test runs.
- Never fabricate interop results; mark unavailable third-party tools as not executed.

## Editing Discipline

- Keep changes scoped. Preserve user or other-agent changes in the worktree; never reset or check out files to discard changes unless explicitly asked.
- Add tests proportional to risk; shared SDK behaviour, public headers, transport semantics, and BER encoding need regression coverage.
- Sparse, useful comments only; explain non-obvious concurrency, lifetime, or protocol-boundary logic.

## Agent skills

### Issue tracker

GitHub Issues on `catjustgo/SnmpWrap` (uses the `gh` CLI). See `docs/agents/issue-tracker.md`.

### Triage labels

Five canonical triage roles: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.

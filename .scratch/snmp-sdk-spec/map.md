# Wayfinder map: SnmpWrap C++17 SNMP SDK specification

Status: closed (destination reached)
Issue: https://github.com/catjustgo/SnmpWrap/issues/1

Mirrored from the body of map #1. Local ticket files `issues/01`–`06` correspond to GitHub #2–#7. The current implementation contract is in [docs/spec.md](../../docs/spec.md).

## Destination

A hand-off specification and architectural decision record for a C++17 SNMP SDK in `SnmpWrap`, sufficient to start implementation without further requirement discovery. No product code is built in this effort.

## Notes

- Domain: SNMPv1/v2c protocol SDK with Manager and Agent roles; v3 deferred to an opt-in feature.
- Engineering pattern: `参考项目/cxxmcp/` (read-only reference) — layered CMake targets, `Result<T>`/`Error`, role-aware `Peer<Role>`, opt-in features, release gates, package consumption smoke tests.
- Skills every session should consult: `grilling`, `domain-modeling`, `research`, `prototype`, `writing-for-agents`.
- Standing preferences: pure C++17 self-developed BER engine with zero runtime dependencies; public API stability matters; no code until the spec is agreed.
- Tracker: GitHub Issues #1 with child tickets #2–#7 (all resolved); local mirror at `.scratch/snmp-sdk-spec/`.

## Decisions so far

- [Pure C++17 self-developed BER/SNMP engine](../../docs/adr/0001-pure-cpp17-ber-engine.md): zero runtime dependencies, no net-snmp wrapper; v3 crypto backend deferred.
- ~~Wayfinder destination: a hand-off specification (ADR-0002)~~: withdrawn 2026-12-27; it fails the ADR criteria. The destination is recorded in the Destination section above.
- [Public API surface](../../docs/adr/0003-public-api-surface.md) (#2): `snmpwrap` namespace, Builder + `Service<Role>`, synchronous `Result<std::vector<VarBind>>` + `raw_request`, standalone `NotificationReceiver`, typed Agent handlers, 2s/1-retry/cancellable defaults, 7 error categories.
- [Transport boundary](../../docs/adr/0004-transport-boundary.md) (#3): Service-owned `UdpTransport` with injectable `Transport<Role>`, IPv4/IPv6, ports 161/162, request-id + community + source checks, bad packets never kill loop.
- [BER and SNMP message coverage](../../docs/adr/0005-ber-and-message-coverage.md) (#4): bounded ASN.1/PDU tag set, UDP payload ceiling (65507 IPv4 / 65527 IPv6), RFC-compatible definite-length decode, symmetric coverage script, `snmpwrap/protocol.hpp` value types.
- [Agent registry semantics](../../docs/adr/0006-agent-registry-semantics.md) (#5): reject overlapping registrations, lexicographic GetNext/GetBulk, graceful truncation, single-VarBind Set, RW-lock with lock-free callbacks.
- [CMake target layout and release gates](../../docs/adr/0007-cmake-targets-and-release-gates.md) (#6): six `snmpwrap::*` targets, `CXXSNMP_*` options, bundled CC0 `tl::expected`, 9 release-blocking gates, honest conformance evidence.
- [v3 extension seam and documentation set](../../docs/adr/0008-v3-extension-seam.md) (#7): `Version::V3` + optional `SecurityModel` + version-branched dispatch, `docs/spec.md` as hand-off spec, no fabricated evidence.
- Grilling round 1 baseline: general-purpose protocol library; `Oid` + `VarBind` level (MIB deferred); synchronous + cancellation (async deferred); Manager Get/GetNext/GetBulk/Set/Walk/BulkWalk + Trap; ordered OID registry; layered CMake + full engineering gates; BER fixtures + loopback + net-snmp interoperability.

## Not yet specified

Nothing remains open for this destination. The hand-off specification is `docs/spec.md`; implementation decisions belong to a new effort.

## Out of scope

- SNMPv3 USM, engine discovery, auth/priv, and its crypto backend selection (deferred to a later effort; only the extension seam is in scope).
- MIB compiler / SMI parser and symbolic OID names (deferred to an effort after v3).
- Conan 2 / vcpkg overlay / xmake recipes and CI workflows (deferred until the SDK stabilises; no local tooling to verify).
- Async `RequestHandle` / Executor layer (deferred; synchronous API plus cancellation is the baseline).
- Agent Set transaction rollback (explicitly excluded from first milestone).

## Corrections

- 2026-12-27: [correction on #1](https://github.com/catjustgo/SnmpWrap/issues/1#issuecomment-8114418819), [#3](https://github.com/catjustgo/SnmpWrap/issues/3#issuecomment-8114419308), [#4](https://github.com/catjustgo/SnmpWrap/issues/4#issuecomment-8114419755), [#5](https://github.com/catjustgo/SnmpWrap/issues/5#issuecomment-8114420223), [#5 v2c Set](https://github.com/catjustgo/SnmpWrap/issues/5#issuecomment-8115328192). Message size, v1 and v2c Set error codes, Counter64 under v1, authenticationFailure, GetBulk cap, ADR-0002 withdrawal.

## Implementation hand-off corrections

The [current specification](../../docs/spec.md) and the linked ADRs record the corrected receive, BER and GetBulk rules, the lifecycle and registry API, and the build and release gates. Local decision tickets preserve the original resolutions and identify the implementation hand-off corrections.

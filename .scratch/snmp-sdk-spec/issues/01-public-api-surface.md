Type: grilling
Status: resolved
Issue: https://github.com/catjustgo/SnmpWrap/issues/2

# Define the public API surface

## Question

What is the exact public API shape for SnmpWrap's Manager and Agent peers, built on the settled constraints (C++17, `Result<T>`/`Error`, synchronous + `CancellationToken`, `Oid` + `VarBind` level, Manager+Agent dual roles, v1/v2c first)?

Specifically:
- How closely should the `ManagerPeer` / `AgentPeer` Builder mirror cxxmcp's `Peer<RoleClient>` / `Peer<RoleServer>` and `Service<Role>` boundaries, and what should the top-level headers be named?
- What are the exact method signatures for Get, GetNext, GetBulk, Set, Walk, BulkWalk, and trap reception?
- What structured `Error` categories and codes should be defined, and how do SNMP error-status values map onto them?
- What are the default timeout, retry, and max-repetitions values, and how does `CancellationToken` interact with a synchronous UDP request?

## Answer

Mirrored from the [resolution comment on #2](https://github.com/catjustgo/SnmpWrap/issues/2#issuecomment-8069059681).

All recommended answers accepted. Decisions:

1. **Namespace and headers**: `snmpwrap`; top-level facade headers `snmpwrap/peer.hpp`, `run.hpp`, `error.hpp`, `config.hpp`, `protocol.hpp` (aligned with cxxmcp).
2. **Builder and lifecycle**: `ManagerPeer::builder()` / `AgentPeer::builder()` returning fluent builders; `.run([](auto& svc){ ... })` passes a `Service<Role>` owning transport, timeout, cancellation and shutdown.
3. **Single-request API**: `core::Result<std::vector<VarBind>>` for Get / GetNext / GetBulk / Set. Non-`NoError` `error-status` maps to `core::Error{category=snmp, code=static_cast<int>(ErrorStatus), message=..., detail=error_index}`; `raw_request()` escape hatch returns the full `Message`.
4. **Walk / BulkWalk**: `core::Result<std::vector<VarBind>>` collecting results in memory; `EndOfMibView` (v2c) and `NoSuchName` (v1) terminate normally; repeated or non-advancing OID is an error. Streaming iteration deferred.
5. **Trap reception**: standalone `NotificationReceiver` with its own builder, port, and `on_trap` callback, matching the GLOSSARY term, kept separate from Manager request transactions.
6. **Agent handlers**: per-operation typed handlers `on_get` / `on_get_next` / `on_set` plus a unified `on_request` escape hatch.
7. **Timeout / retries / cancellation**: 2000ms timeout, 1 retry (2 sends total), configurable via Builder; `CancellationToken` wakes the synchronous wait and returns `core::Error{category=cancellation}`.
8. **Error categories**: fixed vocabulary `ber`, `protocol`, `snmp`, `transport`, `timeout`, `cancellation`, `agent`; `snmp` uses RFC 1905 `ErrorStatus` numeric values as `code`.

Recorded in ADR `docs/adr/0003-public-api-surface.md`.

## Implementation hand-off correction

Both roles use `.run(callback)` and the Agent loop is live during its callback. Cancellation immediately wakes the blocked synchronous request. The Agent exposes the typed `on_get_next` hook and the Manager bounds Walk/BulkWalk by the requested OID prefix. Raw requests with a version or community different from the Manager's fixed configuration fail locally with a `protocol` error. See [spec §§4–5](../../../docs/spec.md#4-peer-生命周期与-manager-api).

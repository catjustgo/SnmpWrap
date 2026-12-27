# Public API surface: role-aware peers with Result-based synchronous calls

SnmpWrap exposes `snmpwrap::ManagerPeer` and `snmpwrap::AgentPeer` through fluent builders and `Service<Role>` scopes, mirroring cxxmcp's `Peer<Role>` boundary, with synchronous `core::Result<T>` methods plus `CancellationToken`. Trap reception is a separate `NotificationReceiver`, and Agent handlers are registered per operation with a raw escape hatch.

Considered options: direct peer objects without Builder/Service (rejected: diverges from the cxxmcp engineering pattern and leaves transport/timeout lifetime ad hoc); returning full `Message` from every request (rejected: pushes SNMP error-status handling onto every caller; retained via `raw_request`). The synchronous baseline with cancellation keeps the first milestone small while preserving an async layer seam.

Decision record: [#2 Define the public API surface](https://github.com/catjustgo/SnmpWrap/issues/2#issuecomment-8069059681).

## Implementation hand-off

Both builders use `.run(callback)` with a `Service<Role>&`. The Agent service starts its receive loop before the callback and owns shutdown. Cancellation wakes a blocked Manager request immediately. A raw request with a version or community that differs from its Manager service configuration fails locally with a `protocol` error before encoding or sending. See [spec §§4–5](../spec.md#4-peer-生命周期与-manager-api).

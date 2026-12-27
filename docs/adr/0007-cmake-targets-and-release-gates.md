# CMake target layout, dependency policy, and release gates

SnmpWrap exports six layered `snmpwrap::*` CMake targets (core, protocol, transport, manager, agent, sdk), mirrors cxxmcp's opt-in CMake option and dependency conventions with bundled CC0 `tl::expected`, and enforces a fixed release-blocking gate list covering protocol coverage, loopback interop, public header boundaries, and external package consumption.

Considered options: a single monolithic `snmpwrap` target (rejected: prevents consumers from depending on protocol types without pulling in UDP sockets); adopting cxxmcp's option names verbatim (rejected: `CXXMCP_*` prefix would misname this SDK). Layered targets mirror the transport/protocol boundary already decided in ADR-0004 and ADR-0005.

Decision record: [#6 Define CMake target layout and release gates](https://github.com/catjustgo/SnmpWrap/issues/6#issuecomment-8071167554).

## Default build and package acceptance

The enabled-by-default aggregate SDK brings in both roles and their protocol, transport and core dependencies. Each role can also be selected independently with the aggregate disabled. NotificationReceiver belongs to `snmpwrap::manager`. Each install exports only the enabled targets. Package smoke tests cover bundled and system dependencies and an external configure/build/link. See [spec §§8–9](../spec.md#8-cmake-目标选项与门禁) and the [evidence plan](../conformance_evidence.md).

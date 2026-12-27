Type: grilling
Status: resolved
Issue: https://github.com/catjustgo/SnmpWrap/issues/6
Blocked by: 01, 02, 03, 04

# Define CMake target layout and release gates

## Question

What are the concrete CMake targets, options, dependency policy, and release-blocking gates for SnmpWrap, mirroring cxxmcp's engineering depth?

Specifically:
- Exact target names and `CXXSNMP_*` option names for core, protocol, transport, client (Manager), server (Agent), and aggregate SDK.
- How is bundled `tl::expected` handled under `CXXSNMP_USE_SYSTEM_DEPS`, and what does the install/export contract look like?
- What is the canonical `release-blocking` test list (public header compile, `sdk_boundary`, `public_targets`, `package_smoke`, protocol encode/decode coverage, conformance evidence)?
- What boundary rules keep transport/socket implementation details out of public headers?

## Answer

Mirrored from the [resolution comment on #6](https://github.com/catjustgo/SnmpWrap/issues/6#issuecomment-8071167554).

All recommended answers accepted. Decisions:

1. **Targets**: `snmpwrap::core`, `snmpwrap::protocol`, `snmpwrap::transport`, `snmpwrap::manager`, `snmpwrap::agent`, `snmpwrap::sdk` (aggregate). `NotificationReceiver` belongs to `snmpwrap::manager`.
2. **Options**: `CXXSNMP_BUILD_SDK`, `CXXSNMP_BUILD_PROTOCOL`, `CXXSNMP_BUILD_MANAGER`, `CXXSNMP_BUILD_AGENT`, `CXXSNMP_BUILD_TESTS`, `CXXSNMP_BUILD_EXAMPLES`, `CXXSNMP_USE_SYSTEM_DEPS`, `CXXSNMP_SDK_CXX_STANDARD` (default 17), `CXXSNMP_MSVC_RUNTIME_LIBRARY`, plus `BUILD_SHARED_LIBS`.
3. **Dependencies**: bundled CC0 `third_party/tl/expected.hpp` by default (installed in the install tree); `CXXSNMP_USE_SYSTEM_DEPS=ON` switches to `find_package(tl-expected CONFIG REQUIRED)` and omits the bundled header. No runtime dependencies beyond the C++ standard library.
4. **Public header boundary**: `sdk_boundary` forbids platform socket headers (`<winsock2.h>`, `<sys/socket.h>`, `<netinet/in.h>`), transport implementation details, and third-party headers other than `tl/expected.hpp` under `sdk/*/include`; every public header has an independent compile fixture under `tests/sdk/public_headers/`.
5. **release-blocking gates**: `protocol`, `protocol_coverage`, `manager_agent_loopback`, `agent_registry`, `public_targets`, `public_header_*`, `sdk_boundary`, `package_smoke`, `release_gate_manifest`.
6. **Conformance evidence**: `docs/conformance_evidence.md` records RFC BER fixtures, Manager↔Agent loopback, and optional net-snmp interoperability; unavailable tools are marked as not executed rather than fabricated.

Recorded in ADR `docs/adr/0007-cmake-targets-and-release-gates.md`.

## Implementation hand-off correction

The default aggregate SDK activates both roles and their dependencies. With the aggregate disabled, the role options enable independent components. NotificationReceiver is exported by `snmpwrap::manager`. Both bundled and system dependency modes have package smoke coverage. See [spec §8](../../../docs/spec.md#8-cmake-目标选项与门禁) and the [evidence plan](../../../docs/conformance_evidence.md).

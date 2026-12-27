# Conformance Evidence

Status: **not executed. Implementation has not started.**

## Release gates

Use a test-enabled full SDK release configuration for the inventory and the gates below. Run the additional component builds and dependency modes where the gate requires them. A gate may be reported as passed only when its required configurations and checks have run.

| Gate | Evidence to capture |
|---|---|
| `protocol` | RFC fixtures for each supported ASN.1 tag and PDU type. Include the RFC 3417 §8.1 GetBulk packet and rejection of invalid or out-of-bounds lengths. |
| `protocol_coverage` | Symmetric encode/decode and fixture coverage reported by the coverage script. |
| `manager_agent_loopback` | Phase 2 UDP request/response for Get, GetNext, GetBulk, Set, Walk and BulkWalk, including malformed input, request cancellation and raw request validation. |
| `agent_registry` | Phase 2 overlap rejection, live add/remove, cross-subtree GetNext, GetBulk truncation and empty-response rules, and Set boundaries. |
| `public_targets` | Default full SDK and independent component build/export relationships. Verify that NotificationReceiver is available through `snmpwrap::manager`. |
| `public_header_*` | Individual compilation result for each public header fixture in the release configuration. |
| `sdk_boundary` | Public-header dependency scan, including platform sockets, transport implementation and private BER headers. |
| `package_smoke` | Bundled and system-mode installs, expected header contents, private-header exclusion and a clean external configure/build/link via the exported package. Check component export subsets. |
| `release_gate_manifest` | Compare the required release-gate list with the registered CTest inventory from the full SDK configuration. |

## Additional evidence

- Phase 3 Trap tests cover v1/v2c UDP delivery to NotificationReceiver, `on_trap` dispatch and recovery after a malformed datagram. Record these tests under Phase 3.
- Optional net-snmp interoperability uses `snmpget` and `snmpwalk` against the Agent, and notification interoperability tools in the direction those tools support. Record the tool version and command. Mark an unavailable tool or unrun check as **not executed**.

For each run, record the source revision, exact commands, OS, compiler and CMake versions, configuration and dependency mode, CTest inventory, and per-gate results and counts. Report unexecuted checks explicitly. Update public conformance or performance claims only after recording the corresponding evidence.

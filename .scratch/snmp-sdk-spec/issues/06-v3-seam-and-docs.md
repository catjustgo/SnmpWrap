Type: grilling
Status: resolved
Issue: https://github.com/catjustgo/SnmpWrap/issues/7
Blocked by: 01, 05

# Define the v3 extension seam and documentation set

## Question

What abstraction in the v1/v2c design allows SNMPv3 (USM, engine discovery, auth/priv) to be added later as an opt-in module without breaking the public API, and what documentation set must the specification deliver?

Specifically:
- Where does the version/security-model boundary sit in the message model and transport, so that a future `CXXSNMP_ENABLE_V3` target can slot in?
- What must `README.md`, `AGENTS.md`, `DEPENDENCY_POLICY.md`, `GLOSSARY.md`, and `docs/adr/` contain for the hand-off spec to be complete?
- What is the conformance evidence format (RFC BER fixtures + Manager↔Agent loopback + net-snmp interoperability) and how is it recorded?

## Answer

Mirrored from the [resolution comment on #7](https://github.com/catjustgo/SnmpWrap/issues/7#issuecomment-8114418342).

All recommended answers accepted. Decisions:

1. **v3 extension seam**: `Message` reserves `Version::V3` and an optional `SecurityModel` field; Peer/Transport dispatch branches on `Version`; a future `CXXSNMP_ENABLE_V3` target attaches without changing v1/v2c public APIs. No v3 wire logic or crypto dependency in this milestone.
2. **Hand-off documents**: `README.md`, `AGENTS.md` (extend with engineering rules and gate commands), `DEPENDENCY_POLICY.md`, `GLOSSARY.md` (done), `docs/adr/0001–0008`, `docs/conformance_evidence.md` (placeholder, no fabricated results), and `docs/spec.md` as the primary implementation specification consolidating #2–#7.
3. **Evidence discipline**: no unrun conformance percentages or performance claims in README/docs; `docs/conformance_evidence.md` states "not executed / to be filled after implementation" until real evidence exists.
4. **Implementation hand-off**: next effort consumes the spec via a new wayfinder map or GitHub issues, implemented layer by layer: `core` + `protocol` + `protocol_coverage` gate first, then `transport` + `manager`/`agent` + loopback.

Recorded in ADR `docs/adr/0008-v3-extension-seam.md`.

## Implementation hand-off correction

The [evidence plan](../../../docs/conformance_evidence.md) lists all release-blocking gates. Trap tests belong to the NotificationReceiver phase after Manager/Agent request loopback. The [implementation sequence](../../../docs/spec.md#9-实现顺序与验收) includes the manifest check and the tracker hand-off.

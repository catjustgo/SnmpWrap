Type: grilling
Status: resolved
Issue: https://github.com/catjustgo/SnmpWrap/issues/4
Blocked by: 01

# Define BER and SNMP message coverage

## Question

What exact ASN.1 / SNMP wire surface must the first milestone encode and decode, and what is the malformed-packet policy?

Specifically:
- Which ASN.1 tags are required beyond `Integer`, `OctetString`, `Oid`, `Null`, `IpAddress`, `Counter32`, `Gauge32`, `TimeTicks`, `Opaque`, `Counter64`, and v2c exception tags?
- How are v1 Trap PDU fields (enterprise, agent-addr, generic-trap, specific-trap, timestamp) represented in the public `Message` / `VarBind` model?
- What is the maximum datagram size, and which BER length and tag forms may the SDK accept?
- What is the symmetric encode/decode coverage check equivalent to cxxmcp's `check_protocol_model_coverage.py`?

## Answer

Mirrored from the [resolution comment on #4](https://github.com/catjustgo/SnmpWrap/issues/4#issuecomment-8070401029).

All recommended answers accepted. Decisions:

1. **ASN.1 tag set**: `Null`(0x05), `Integer`(0x02), `OctetString`(0x04), `Oid`(0x06), `IpAddress`(0x40), `Counter32`(0x41), `Gauge32`(0x42), `TimeTicks`(0x43), `Opaque`(0x44), `Counter64`(0x46), v2c exceptions `NoSuchObject`(0x80)/`NoSuchInstance`(0x81)/`EndOfMibView`(0x82), `Sequence`(0x30), PDU tags 0xA0–0xA7. Unsupported tags return `Error{category=ber}`.
2. **v1 Trap PDU**: `std::optional<TrapV1Fields>` on `Message` (enterprise, agent_address, generic_trap, specific_trap, timestamp), valid only for `TrapV1`, encoded before the VarBind list.
3. **Max datagram and length rules**: 65535-byte ceiling; reject indefinite length (0x80), high-tag-number form, non-minimal long-form length, and out-of-bounds content; minimal signed two's-complement integer encoding.
4. **Symmetric coverage check**: `scripts/check_protocol_model_coverage.py` verifies paired encode/decode plus RFC fixture tests for every supported tag and PDU type, registered as a release-blocking gate.
5. **Public protocol model**: `snmpwrap/protocol.hpp` exposes pure value types (`Version`, `PduType`, `ErrorStatus`, `Oid`, `VarBind`, `Value`, `Message`, `TrapV1Fields`) plus `encode_message`/`decode_message`; BER helpers stay in `snmpwrap/protocol/ber.hpp`, out of top-level headers.
6. **Community and version**: no v3 discovery/negotiation in the first milestone; Manager version and community are fixed by Builder; Agent silently drops mismatched community (v2c authenticationFail trap deferred).

Recorded in ADR `docs/adr/0005-ber-and-message-coverage.md`.

## Correction

This issue stays closed. Three corrections:

1. **Message size (item 3)**: "65535-byte ceiling" is wrong. The UDP payload limit is 65507 octets over IPv4 and 65527 octets over IPv6. 65535 is the SMI size limit for OCTET STRING (RFC 2578), not a message limit.
2. **Counter64 under v1 (missing)**: SNMPv1 cannot carry Counter64 (RFC 2576 §1.4, §4.1.2.1). The spec now says what happens:
   - Agent, v1 Get on a Counter64 instance: reply `noSuchName`, error-index set to that VarBind.
   - Agent, v1 GetNext: skip Counter64 instances. Reply `noSuchName` if no later non-Counter64 instance exists.
   - Agent, a v1 request containing a Counter64 value: discard it without a reply. The general discard policy is stated in the implementation hand-off correction below.
   - Manager and Agent, encoding a v1 message that contains Counter64: return `Error{category="protocol"}` and send nothing.
   - Manager and NotificationReceiver, decoding a v1 message that contains Counter64: return `Error{category="protocol"}`.
3. **authenticationFailure (item 6)**: "v2c authenticationFail trap" is wrong. authenticationFailure is a generic trap shared by v1 (RFC 1157 §4.1.6.5, generic-trap 4) and v2c (RFC 3418, snmpTraps 5, 1.3.6.1.6.3.1.1.5.5). The decision itself is unchanged: in the first milestone the Agent silently drops messages with a mismatched community and sends no authenticationFailure trap. Sending it is deferred.

Updated in `docs/spec.md` §6–§7 and in the correction section of ADR-0005.

## Implementation hand-off correction

The decoder accepts valid definite-length BER long forms, including non-minimal length fields permitted by RFC 3417 §8. The encoder uses the shortest form. The private header lives at `sdk/protocol/src/ber.hpp` and is excluded from public includes and installs. All unparseable or protocol-invalid datagrams are dropped consistently under [spec §7](../../../docs/spec.md#7-传输边界). See [spec §6](../../../docs/spec.md#6-协议与-ber-覆盖) for the decode rules.

# BER and SNMP message coverage: strict decode, symmetric encode/decode gates

SnmpWrap's first milestone implements a bounded ASN.1 BER and SNMPv1/v2c message surface (RFC 1157 / RFC 1905 / RFC 2578 scalar tags plus PDU tags 0xA0–0xA7), with strict decoding, a 65535-byte datagram ceiling, and a release-blocking script enforcing symmetric encode/decode coverage per tag and PDU type.

Considered options: accepting BER indefinite lengths and high-tag-number forms (rejected: no legitimate SNMPv1/v2c packet uses them; accepting them complicates bounds checks); exposing BER internals in top-level headers (rejected: violates the public header boundary). Strictness reduces interoperability ambiguity with real devices, and the coverage script prevents half-implemented types.

Decision record: [#4 Define BER and SNMP message coverage](https://github.com/catjustgo/SnmpWrap/issues/4#issuecomment-8070401029).

## Correction (2026-12-27)

- The "65535-byte datagram ceiling" above is wrong. 65535 is the SMI size limit for OCTET STRING (RFC 2578 §7.1.2). The message limit is the UDP payload limit: 65507 octets over IPv4, 65527 over IPv6.
- The original decision did not say what happens to Counter64 under SNMPv1, which cannot carry it (RFC 2576 §1.4, §4.1.2.1). Encoding or decoding a v1 message that contains Counter64 now returns `Error{category="protocol"}`. Agent behaviour is in ADR-0006 and `docs/spec.md` §5.
- The resolution called authenticationFailure a "v2c" trap. It is a generic trap in both v1 (RFC 1157 §4.1.6.5, generic-trap 4) and v2c (RFC 3418, snmpTraps 5). The decision to send no authenticationFailure trap in the first milestone is unchanged.

Corrected in `docs/spec.md` §6–§7. See the [correction comment](https://github.com/catjustgo/SnmpWrap/issues/4#issuecomment-8114419755).

## Definite length and private header

RFC 3417 §8 permits a long-form definite length that uses extra length octets. The decoder accepts valid definite-length forms, and the encoder emits the shortest form. The RFC 3417 §8.1 packet is a regression fixture. The private BER header lives at `sdk/protocol/src/ber.hpp` and is excluded from public include paths and installs. See [spec §§2 and 6](../spec.md#6-协议与-ber-覆盖) and [RFC 3417 §8](https://www.rfc-editor.org/rfc/rfc3417.html#section-8).

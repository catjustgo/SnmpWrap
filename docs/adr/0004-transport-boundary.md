# Transport boundary: Service-owned UDP with injectable Transport<Role>

`Service<Role>` owns a default `UdpTransport` (IPv4 and IPv6), while the `Transport<Role>` contract is injectable for tests and future transport implementations. Request/response correlation uses monotonic request-ids with source and community checks; malformed datagrams never terminate the service loop.

Considered options: hard-coding UDP sockets inside peers (rejected: blocks mock-based unit tests and future transports); IPv4-only (rejected: dual-stack UDP handling is a small increment over IPv4-only). This keeps OS socket code behind the transport boundary so public headers stay free of platform socket types.

Decision record: [#3 Define the transport boundary](https://github.com/catjustgo/SnmpWrap/issues/3#issuecomment-8070103128).

## Correction (2026-12-27)

The resolution on #3 said datagrams over 65535 bytes are dropped. That is wrong: the UDP payload limit is 65507 octets over IPv4 and 65527 octets over IPv6, so the drop threshold depends on the address family. Corrected in `docs/spec.md` §7. See the [correction comment](https://github.com/catjustgo/SnmpWrap/issues/3#issuecomment-8114419308).

## Malformed datagrams and request failures

All receiving roles discard truncated, oversized, unparseable or unexpected datagrams. Recovering a request-id from an invalid message does not make it eligible for a response. The Agent sends an operation-specific SNMP status or exception only after decoding and validating the request. `GenErr` is the fallback for eligible operation processing failures. The Manager continues waiting within the original attempt deadline. See [spec §7](../spec.md#7-传输边界) and [RFC 1157 §4.1](https://www.rfc-editor.org/rfc/rfc1157.html#section-4.1).

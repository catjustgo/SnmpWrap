Type: grilling
Status: resolved
Issue: https://github.com/catjustgo/SnmpWrap/issues/3
Blocked by: 01

# Define the transport boundary

## Question

Given the public API shape from ticket 01, what is the transport contract between `Peer<Role>` and UDP sockets?

Specifically:
- Does `Transport<Role>` own the socket, or is it injected by the caller for testability?
- Is IPv6 required in the first milestone, or IPv4 only with an IPv6 seam?
- How are the Agent's listening port and the Notification Receiver's trap port configured, and what happens on bind conflicts?
- What is the policy for truncated, oversized, or malformed datagrams, and for request/response correlation by request-id?

## Answer

Mirrored from the [resolution comment on #3](https://github.com/catjustgo/SnmpWrap/issues/3#issuecomment-8070103128).

All recommended answers accepted. Decisions:

1. **Socket ownership**: `Service<Role>` owns a default `UdpTransport`; the `Transport<Role>` contract is injectable for tests and future implementations.
2. **IP versions**: IPv4 and IPv6 dual-stack endpoint support in the first milestone.
3. **Ports and binding**: Agent default UDP 161, NotificationReceiver default UDP 162, Manager uses an OS-assigned ephemeral source port; all overridable via Builder. Bind failures return `Error{category=transport}` (no exception).
4. **Request/response correlation**: monotonic `request_id`, validated against community and source address; unknown request-id, wrong source, or duplicate responses are ignored (not delivered to callers).
5. **Malformed/oversized datagrams**: datagrams exceeding the max size (see #4, 65535 bytes) are dropped; BER decode failure or unexpected PDU type produces `ErrorStatus::GenErr` when a request-id can be recovered, otherwise dropped; Manager treats decode failure as `Error{category=ber}` and keeps waiting for a valid response. A single bad packet never terminates the service loop.
6. **Transport error categories**: socket create/bind/send/recv failures -> `transport`; timeouts -> `timeout`; cancellation -> `cancellation`.

Recorded in ADR `docs/adr/0004-transport-boundary.md`.

## Correction

This issue stays closed.

Item 5 says datagrams over "65535 bytes" are dropped. That is wrong. The UDP payload limit is 65507 octets over IPv4 (65535 total length − 20-octet IPv4 header − 8-octet UDP header) and 65527 octets over IPv6 (65535 payload length − 8-octet UDP header, no jumbograms). The drop threshold is the limit for the address family in use. RFC 1157 §4 only requires accepting messages up to 484 octets and recommends supporting larger ones.

Updated in `docs/spec.md` §7 and in the correction section of ADR-0004.

## Implementation hand-off correction

The malformed-datagram rule in the original resolution is superseded. All receiving roles discard unparseable or unexpected datagrams, including when a request-id is recoverable. The Agent may return `GenErr` for a validated request only when operation processing fails and has no more specific status. The Manager waits for a matching response within the existing attempt deadline. See [spec §7](../../../docs/spec.md#7-传输边界).

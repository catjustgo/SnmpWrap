Type: grilling
Status: resolved
Issue: https://github.com/catjustgo/SnmpWrap/issues/5
Blocked by: 01, 03

# Define Agent registry semantics

## Question

Given the settled Agent data model (ordered OID registry with exact + subtree registration, lexicographic GetNext/GetBulk, single-VarBind Set with error-status replies and no rollback), what are the precise semantics at the edges?

Specifically:
- When two registered subtrees overlap, which one wins? Is overlapping registration rejected or resolved by longest-prefix match?
- How does GetNext behave when a requested OID falls inside a registered subtree but has no exact instance, and at the end of the registry (EndOfMibView vs NoSuchName)?
- How are GetBulk `non-repeaters` and `max-repetitions` applied, and what happens when max-repetitions is very large?
- How do read-only registrations map to `ErrorStatus` on Set, and what does a successful Set handler signature look like?

## Answer

Mirrored from the [resolution comment on #5](https://github.com/catjustgo/SnmpWrap/issues/5#issuecomment-8070813334).

All recommended answers accepted. Decisions:

1. **Overlapping subtrees**: reject overlapping registrations (exact or subtree) at registration time with `Error{category=agent}`; the registry stays unambiguous.
2. **GetNext boundary**: an OID inside a registered subtree with no exact instance resolves to the lexicographically smallest next OID in that subtree; an exact hit returns its successor; at/above the largest OID, v2c returns `EndOfMibView` and v1 returns `ErrorStatus::NoSuchName`.
3. **GetBulk**: `non-repeaters` applies to the first N VarBinds using GetNext semantics; `max-repetitions` applies to the rest. Fill up to the datagram ceiling (65535 bytes / 128 VarBinds configurable) and return normally; return `ErrorStatus::TooBig` only when a single VarBind cannot fit.
4. **Set**: `on_set` signature `std::function<Result<VarBind>(const VarBind&)>`. Unregistered/read-only OIDs -> `NoAccess` (v2c) or `ReadOnly` (v1); type mismatch -> `WrongType`; handler errors map to `GenErr` (or `WrongValue` when explicitly signalled). No multi-VarBind transaction or rollback.
5. **Concurrency**: registry supports runtime add/remove under a read-write lock; handlers execute outside the lock.

Recorded in ADR `docs/adr/0006-agent-registry-semantics.md`.

## Correction

This issue stays closed. Two corrections:

1. **GetBulk limit (item 3)**: "65535 bytes / 128 VarBinds default" is wrong. The 128 figure had no source; the only 128 in RFC 1905/3416 is the OID sub-identifier limit, and `max-repetitions` is bounded by `max-bindings` (2147483647). The 65535 figure is also wrong (see the message size correction on "Define the transport boundary"). GetBulk now fills the response up to the UDP payload limit for the address family (65507 IPv4 / 65527 IPv6) and has no default VarBind count cap.
2. **v1 Set errors (item 4)**: "`ReadOnly` (v1)" is wrong. RFC 1157 §4.1.5 says a v1 Set on an object not available for set returns `noSuchName`. RFC 2576 §4.3 maps notWritable, noAccess and noCreation to `noSuchName`, and wrongType to `badValue`. v1 never generates `readOnly`. v1 Set errors are now `noSuchName` for unregistered or non-writable OIDs and `badValue` for type mismatches.

Updated in `docs/spec.md` §5 and in the correction section of ADR-0006.

## Correction (v2c Set)

This issue stays closed.

Item 4 says a v2c Set on an unregistered or read-only OID returns `NoAccess`. That is wrong. In RFC 3416 §4.2.5, `noAccess` (step 1) is only for a variable outside the requester's MIB view. A variable that exists but can never be modified gets `notWritable` (step 9), and so does a name with no writable or creatable variable under its prefix (step 2). The first milestone has no MIB view mechanism, so the Agent never produces `noAccess`.

v2c Set errors are now `NotWritable` for unregistered or read-only OIDs and `WrongType` for type mismatches. The v1 rules from the previous correction are unchanged.

Updated in `docs/spec.md` §5 and in the correction section of ADR-0006.

## Implementation hand-off correction

GetNext selects the global lexicographic successor across registry entries. Runtime mutations use `register_oid`, `register_subtree` and `unregister_oid`. Size-limited GetBulk responses keep the longest ordered prefix that fits, including an empty `NoError` response when necessary. An oversized result is silently discarded after the RFC 3416 §4.2.3 size logic. This supersedes the original GetBulk `TooBig` rule. See [spec §5](../../../docs/spec.md#5-agent-api).

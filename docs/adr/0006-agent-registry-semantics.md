# Agent registry: non-overlapping entries, lexicographic traversal, lock-free callbacks

The Agent's OID registry rejects overlapping registrations at registration time and resolves GetNext/GetBulk strictly by lexicographic OID order, with version-specific end-of-table signals. Handlers execute outside the registry's read-write lock, and Set is single-VarBind with error-status replies and no transaction rollback.

Considered options: allowing overlapping subtrees with longest-prefix matching (rejected: ambiguous precedence for GetNext); failing a GetBulk that exceeds the datagram ceiling (rejected: truncating gracefully matches common agent behaviour and avoids whole-query failure on large tables). Keeping the registry non-overlapping makes traversal deterministic without complex precedence rules.

Decision record: [#5 Define Agent registry semantics](https://github.com/catjustgo/SnmpWrap/issues/5#issuecomment-8070813334).

## Correction (2026-12-27)

- The resolution capped GetBulk at "65535 bytes / 128 VarBinds default". The 128 had no source, and 65535 is not the message limit. GetBulk now fills up to the UDP payload limit for the address family (65507 IPv4 / 65527 IPv6) with no default VarBind count cap.
- The resolution mapped v1 Set on a read-only OID to `readOnly`. RFC 1157 §4.1.5 requires `noSuchName`, and RFC 2576 §4.3 maps notWritable/noAccess/noCreation to `noSuchName` and wrongType to `badValue`. v1 Set now returns `noSuchName` for unregistered or non-writable OIDs and `badValue` for type mismatches.
- Added: under v1, Counter64 instances are treated as outside the view (RFC 2576 §4.1.2.1): Get returns `noSuchName`, GetNext skips them, and a v1 request carrying a Counter64 value is discarded without a reply.
- v2c Set: the resolution mapped unregistered or read-only OIDs to `NoAccess`. RFC 3416 §4.2.5 reserves `noAccess` for MIB-view denial (step 1) and requires `notWritable` for these cases (steps 2 and 9). There is no MIB view in the first milestone, so the Agent returns `NotWritable` and never `NoAccess`.

Corrected in `docs/spec.md` §5. See the correction comments: [v1 Set, GetBulk cap, Counter64](https://github.com/catjustgo/SnmpWrap/issues/5#issuecomment-8114420223) and [v2c Set](https://github.com/catjustgo/SnmpWrap/issues/5#issuecomment-8115328192).

## Traversal and response sizing

GetNext finds the least successor across all visible registrations, including those following an exhausted subtree. Manager Walk and BulkWalk stop at the requested OID prefix boundary. The running Agent exposes `register_oid`, `register_subtree` and `unregister_oid`. A handler already obtained by a request may finish after its registration is removed.

GetBulk preserves the longest ordered prefix that fits the full encoded response budget. An empty successful response is valid when even the first VarBind would exceed the budget. If the resulting message still exceeds the budget, the Agent discards it. The GetBulk path does not generate `TooBig` for size truncation. See [spec §5](../spec.md#5-agent-api) and [RFC 3416 §§4.2.2–4.2.3](https://www.rfc-editor.org/rfc/rfc3416.html#section-4.2.2).

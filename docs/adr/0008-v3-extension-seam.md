# v3 extension seam: explicit Version and SecurityModel with opt-in target

The v1/v2c message model reserves `Version::V3` and an optional `SecurityModel` field, and Peer/Transport dispatch branches on version so a future `CXXSNMP_ENABLE_V3` target can attach without changing v1/v2c public APIs.

Considered options: no version seam (rejected: adding v3 later would force breaking changes to `Message` and dispatch); implementing USM now (rejected: out of scope for this effort and requires choosing a crypto backend prematurely). The seam carries zero v3 wire logic or crypto dependency.

Decision record: [#7 Define the v3 extension seam and documentation set](https://github.com/catjustgo/SnmpWrap/issues/7#issuecomment-8114418342).

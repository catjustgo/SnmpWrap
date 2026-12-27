# Pure C++17 self-developed BER/SNMP engine

SnmpWrap implements ASN.1 BER encoding and SNMPv1/v2c message handling directly in C++17 with no runtime dependencies, instead of wrapping net-snmp or another C library. This keeps the public API consistent with the cxxmcp engineering pattern (`Result<T>`/`Error`, zero runtime dependencies, bundled header-only helpers) and avoids imposing a C library ABI on downstream consumers.

Considered options: wrapping `net-snmp` (faster initial coverage, but adds C runtime and platform installation burden); self-developed BER with OpenSSL for v3 (deferred: v1/v2c has no crypto need). The v3 crypto backend remains an open decision for the opt-in v3 module.

Decision record: [Wayfinder map #1](https://github.com/catjustgo/SnmpWrap/issues/1) (grilling round 1, before the decision tickets were created).

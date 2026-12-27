# Dependency Policy

SnmpWrap keeps the public SDK dependency surface intentionally small and separates SDK package dependencies from examples, tests, and documentation.

## Supported Modes

- Source/archive builds use a bundled header-only dependency (`third_party/tl/expected.hpp`, CC0 public domain, from the same upstream as cxxmcp) so direct CMake, FetchContent, CPM.cmake, and source installs work without a package manager. The install tree includes `tl/expected.hpp`.
- Registry builds should set `CXXSNMP_USE_SYSTEM_DEPS=ON` and provide `tl-expected` through their package manager. In this mode the install tree must not vendor `tl` headers. The installed SnmpWrap package config must locate `tl-expected` when a downstream project calls `find_package(snmpwrap CONFIG REQUIRED)`.
- `package_smoke` must run independent install and external consumption checks in both modes, including the expected presence or absence of `tl/expected.hpp`.

Beyond the C++ standard library, the first milestone has **no runtime dependencies**: no net-snmp, no OpenSSL, no JSON library. SNMPv3 crypto is deferred to an opt-in future target.

## Update Cadence

- Bundled headers are updated deliberately through normal pull requests with `package_smoke` and release-gate evidence.
- Security updates affecting public SDK builds are priority fixes under `SECURITY.md` once created.

## Package Registry Guidance

Package recipes (deferred until the SDK stabilises) should keep the default SDK package narrow: build SDK libraries and public headers only, disable examples and tests by default, and avoid pulling optional v3 dependencies into default installs.

# SnmpWrap

[![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C.svg)](https://isocpp.org/)
[![CMake](https://img.shields.io/badge/build-CMake-064F8C.svg)](https://cmake.org/)
[![Protocol: SNMPv1/v2c](https://img.shields.io/badge/protocol-SNMPv1%2Fv2c-111827.svg)](docs/spec.md)

生产就绪目标的 C++17 SNMP SDK：直接在原生 C++ 应用中嵌入 Manager、Agent 与 NotificationReceiver，自研 ASN.1 BER 引擎，公共 API 除标准库外零运行时依赖。

> **当前状态：规格阶段。** 实现尚未开始；[docs/spec.md](docs/spec.md) 是唯一实现事实源，conformance 数据见 [docs/conformance_evidence.md](docs/conformance_evidence.md)。

## 能力覆盖（目标）

| 领域 | 状态 |
|---|---|
| 协议版本 | SNMPv1 / v2c；v3 预留扩展缝（`Version::V3`、`SecurityModel`、opt-in 目标） |
| BER / 消息模型 | RFC 1157 / 1905 / 2578 标量标签、PDU 0xA0–0xA7、v1 Trap、严格长度与边界校验 |
| Manager | Get / GetNext / GetBulk / Set / Walk / BulkWalk / raw_request，2000ms 超时 + 1 次重试 + 取消 |
| Agent | 非重叠 OID 注册表、typed `on_get` / `on_get_next` / `on_set` + `on_request` escape hatch |
| NotificationReceiver | 独立 Trap 接收器与 `on_trap` 回调，默认 UDP 162 |
| 传输 | IPv4 / IPv6 UDP，`Transport<Role>` 可注入，默认由 `Service<Role>` 拥有 |
| 错误处理 | `core::Result<T>` / `core::Error`，7 类固定 category，无异常跨越公共 API |
| Packaging | CMake `find_package(snmpwrap CONFIG REQUIRED)`；默认 bundle CC0 `tl::expected` |

## 快速开始（目标 API）

默认配置构建完整 SDK。实现 CMake 安装规则后，在 SnmpWrap 源码目录构建并安装：

```sh
cmake -S . -B out/build/sdk -DCMAKE_BUILD_TYPE=Release
cmake --build out/build/sdk --config Release
cmake --install out/build/sdk --config Release --prefix out/install/sdk
```

配置消费方项目时，将安装前缀加入 `CMAKE_PREFIX_PATH`，再链接导出的目标。

```cmake
find_package(snmpwrap CONFIG REQUIRED)
target_link_libraries(my_app PRIVATE snmpwrap::sdk)
```

```cpp
#include <snmpwrap/peer.hpp>
#include <snmpwrap/run.hpp>

int main() {
    auto status = snmpwrap::ManagerPeer::builder()
        .version(snmpwrap::Version::V2c)
        .community("public")
        .endpoint("192.168.1.1:161")
        .run([](auto& svc) {
            auto descr = svc.peer().get("1.3.6.1.2.1.1.1.0");
            auto table = svc.peer().bulk_walk("1.3.6.1.2.1.2.2");
        });
    return status ? 0 : 1;
}
```

## CMake Options

| Option | 说明 |
|---|---|
| `CXXSNMP_BUILD_SDK` | 构建聚合 SDK 并启用两种角色及依赖（默认 ON） |
| `CXXSNMP_BUILD_PROTOCOL` | 构建协议库（默认 ON） |
| `CXXSNMP_BUILD_MANAGER` | 独立启用 Manager 和 NotificationReceiver（默认 OFF，聚合 SDK 自动启用） |
| `CXXSNMP_BUILD_AGENT` | 独立启用 Agent（默认 OFF，聚合 SDK 自动启用） |
| `CXXSNMP_BUILD_TESTS` | 构建测试（跟随 `BUILD_TESTING`） |
| `CXXSNMP_BUILD_EXAMPLES` | 构建示例（默认 OFF） |
| `CXXSNMP_USE_SYSTEM_DEPS` | 使用包管理器依赖，而非 bundled 头（默认 OFF） |
| `CXXSNMP_SDK_CXX_STANDARD` | 导出目标要求的最低 C++ 标准（17/20/23/26，默认 17） |
| `CXXSNMP_MSVC_RUNTIME_LIBRARY` | MSVC runtime library 覆盖（默认空） |
| `BUILD_SHARED_LIBS` | 静态/动态库切换 |

需要单角色安装时，将 `CXXSNMP_BUILD_SDK` 设为 `OFF`，再将所需角色的选项设为 `ON`。该角色自动启用 core、protocol 和 transport。安装树只导出已构建的目标。

## Package Targets

| Target | 用途 |
|---|---|
| `snmpwrap::core` | `Result<T>` / `Error` / `CancellationToken` |
| `snmpwrap::protocol` | SNMP 值类型、BER 编解码 |
| `snmpwrap::transport` | `Transport<Role>` 契约与 UDP 实现 |
| `snmpwrap::manager` | Manager 与 NotificationReceiver |
| `snmpwrap::agent` | Agent |
| `snmpwrap::sdk` | 聚合 public SDK target |

## 文档

- [实现规格](docs/spec.md)
- [Conformance evidence](docs/conformance_evidence.md)
- [依赖策略](DEPENDENCY_POLICY.md)
- [术语表](GLOSSARY.md)
- [架构决策记录](docs/adr/)
- [Agent 指令](AGENTS.md)

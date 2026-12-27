# SnmpWrap 实现规格

本规格汇总 wayfinder 票据 #2–#7 的全部已决事项，是首个实现 effort 的唯一事实源。对应 ADR：`docs/adr/0001`、`0003`–`0008`（`0002` 已撤销）。

> **交接修订**：协议边界见 §5–§7，公共 API 与构建验收见 §2–§5、§8–§9。决策来由及修正见 ADR-0003 至 ADR-0007。

## 1. 定位与范围

- C++17 SNMP SDK，纯自研 ASN.1 BER + SNMPv1/v2c 引擎，**除 C++ 标准库外零运行时依赖**。
- 双角色：Manager（采集端）与 Agent（设备端）；另有独立的 NotificationReceiver（Trap 接收）。
- 抽象层级：`Oid` + `VarBind` 值类型；MIB 解析/SMI 编译器不在本范围。
- 同步 API + `CancellationToken`；异步 `RequestHandle` / Executor 不在本范围。
- v3、MIB、包管理器配方（Conan/vcpkg/xmake）、CI workflow、Agent Set 事务回滚均为**范围外**；但须保留 v3 扩展缝。

## 2. 命名空间与公共头

命名空间 `snmpwrap`。顶层门面头位于 `sdk/include/snmpwrap/`：

| 头文件 | 内容 |
|---|---|
| `config.hpp` | 版本宏、默认超时/重试/报文上限常量 |
| `error.hpp` | `core::Result<T>` / `core::Error` / `core::Unit` / `core::unexpected` |
| `cancellation.hpp` | `CancellationToken` / `CancellationSource` |
| `protocol.hpp` | `Version`、`PduType`、`ErrorStatus`、`SecurityModel`、`Oid`、`Null`、`Integer`、`OctetString`、`IpAddress`、`Counter32`、`Gauge32`、`TimeTicks`、`Opaque`、`Counter64`、`ExceptionTag`、`Value`、`VarBind`、`TrapV1Fields`、`Message`、`encode_message`、`decode_message` |
| `transport.hpp` | `Transport<Role>` 契约与 endpoint 值类型（不含平台 socket 头） |
| `peer.hpp` | `ManagerPeer`、`AgentPeer`、`NotificationReceiver`、`Service<Role>` |
| `run.hpp` | Builder 的 `.run(callback)` 生命周期辅助 |
| `sdk.hpp` | 聚合包含上述公共头 |

BER 内部辅助头 `ber.hpp` 位于 `sdk/protocol/src/ber.hpp`。仅 protocol 实现通过私有包含路径使用它。公开头不得直接或间接包含它，公开包含目录和安装树均不提供这个头。

### v3 扩展缝

`Version` 预留 `V3`；`Message` 含 `std::optional<SecurityModel> security_model`；Peer/Transport 分发按 `Version` 分支。不引入任何 v3 报文逻辑或加密依赖，未来 `CXXSNMP_ENABLE_V3` 目标可挂载而不破坏 v1/v2c 公共 API。

## 3. 错误模型

`core::Error{int code; std::string message; std::string detail; std::string category;}`，公共 API 不抛异常。固定 7 类 `category`：

- `ber`：ASN.1 编解码失败、不支持的 tag、长度/边界违规
- `protocol`：PDU 结构或协议规则违规、`raw_request()` 的版本或 community 与当前服务配置不一致
- `snmp`：`code` 直接使用 RFC 1905 `ErrorStatus` 数值，`detail` 携带 `error_index`
- `transport`：socket 创建、绑定、发送或接收失败
- `timeout`：UDP 事务超时
- `cancellation`：`CancellationToken` 触发
- `agent`：注册表重叠、handler 失败等 Agent 侧错误

## 4. Peer 生命周期与 Manager API

Manager 和 Agent 统一通过各自 Builder 的 `.run(callback)` 启动，返回 `core::Result<core::Unit>`。Builder 先创建并启动 `Service<Role>`，随后在调用线程以 `Service<Role>&` 调用一次返回 `void` 的 callback。初始化失败时直接返回错误。Service 管理 Peer、传输、超时、取消和关闭。`svc.peer()` 返回对应角色的 Peer 引用，其有效期受本次 `run` 限制。

Agent 的接收循环在调用 callback 前启动，并能与 callback 并行运行。`svc.wait()` 阻塞到服务停止，`svc.request_stop()` 请求停止并唤醒等待。callback 返回后，`run` 停止服务并等待内部工作退出，然后释放资源；Agent 的接收循环失败通过 `run` 返回。Manager 的请求错误由各个同步调用返回。

```cpp
auto status = snmpwrap::ManagerPeer::builder()
    .version(snmpwrap::Version::V2c)
    .community("public")
    .endpoint("192.168.1.1:161")
    .timeout(std::chrono::milliseconds(2000))
    .retries(1)
    .token(cancellation.token())
    .run([](auto& svc) {
        auto sys_descr = svc.peer().get("1.3.6.1.2.1.1.1.0");
        auto next = svc.peer().get_next("1.3.6.1.2.1.1");
        auto bulk = svc.peer().get_bulk({"1.3.6.1.2.1.2.2"}, 0, 10);
        auto written = svc.peer().set(varbind);
        auto all = svc.peer().walk("1.3.6.1.2.1.2.2");
        auto rows = svc.peer().bulk_walk("1.3.6.1.2.1.2.2");
        auto raw = svc.peer().raw_request(message);
    });
```

- Get / GetNext / GetBulk / Set 返回 `core::Result<std::vector<VarBind>>`；非 `NoError` 映射为 `category="snmp"` 的 `Error`。
- `raw_request(const Message&)` 返回 `core::Result<Message>`，并保留收到的完整响应及其 SNMP 状态。Manager 的版本和 community 在 Builder 中配置并固定到服务关闭。传入的 `Message` 任一字段不匹配时，在编码和发送前返回 `Error{category="protocol"}`。community 按字节比较，错误文本不包含 community 值。
- `walk(root)` 使用 GetNext，`bulk_walk(root)` 使用单重复游标的 GetBulk，两者从 `root` 开始，返回按 OID 字典序累计的 `core::Result<std::vector<VarBind>>`。v1 的 `bulk_walk` 返回 `protocol` 错误，v1 遍历使用 `walk`。
- 返回首个离开 `root` 的 OID、v2c 返回 `EndOfMibView`、或 v1 返回 `NoSuchName` 时，正常结束并返回已累计的 VarBind。子树边界按 OID 子标识符序列判定，出界项和结束标志不进入结果。在判断上述正常结束条件后，若子树内的普通 OID 重复或倒退，返回 `protocol` 错误。
- 对 `bulk_walk`，有进展的短批次继续从最后接收的 OID 请求下一批。单游标、正 `max-repetitions` 请求收到空的 `NoError` 响应时，返回 `protocol` 错误，防止无限重试或把大小截断误判为遍历完成。`get_bulk` 本身保留合法的空响应。流式迭代留待后续。
- 默认每次等待 2000ms、超时后重试 1 次（共 2 次发送），Builder 可覆盖。`CancellationToken` 必须立即唤醒已阻塞的同步等待，包括遍历中当前请求的等待。取消后返回 `Error{category="cancellation"}`，无需等接收超时或轮询周期，且不发起下一次发送。调用进入或重试前若已取消，直接返回同类错误。

### NotificationReceiver

独立类 + 独立 Builder + `on_trap` 回调，默认监听 UDP 162（可覆盖），与 Manager 请求事务分离。

## 5. Agent API

```cpp
auto status = snmpwrap::AgentPeer::builder()
    .version(snmpwrap::Version::V2c)
    .community("public")
    .bind("0.0.0.0:161")
    .on_get("1.3.6.1.2.1.1.1.0", read_sys_descr)
    .on_get_next("1.3.6.1.2.1.2", find_interface_successor)
    .on_set("1.3.6.1.2.1.1.5.0", write_sys_name)
    .on_request(handle_raw_request)
    .run([&](auto& svc) {
        // 运行期间通过 svc.peer() 增删注册。
        // 业务侧触发关闭时调用 svc.request_stop()。
        svc.wait();
    });
```

| Agent Builder 方法 | 回调契约 |
|---|---|
| `on_get(oid, handler)` | 精确实例读取，`core::Result<VarBind>(const Oid&)` |
| `on_get_next(prefix, handler)` | 子树后继查询，`core::Result<std::optional<VarBind>>(const Oid& after)`。返回该子树中严格大于 `after` 的最小可见实例，子树耗尽返回 `std::nullopt` |
| `on_set(oid, handler)` | 精确实例写入，`core::Result<VarBind>(const VarBind&)` |
| `on_request(handler)` | 原始请求入口，`core::Result<Message>(const Message&)`，接收通过 §7 校验的请求 |

运行期间可通过 `svc.peer()` 原子地添加或删除注册。下列方法均返回 `core::Result<core::Unit>`：

- `register_oid(const Oid& oid, GetHandler on_get, SetHandler on_set = {})` 添加精确实例。允许为空的回调表示该操作未注册，至少提供一个回调。
- `register_subtree(const Oid& prefix, GetNextHandler on_get_next)` 添加子树后继查询。
- `unregister_oid(const Oid& oid_or_prefix)` 按注册时的精确 OID 或子树根删除整条注册。不存在时返回 `Error{category="agent"}`，不会删除层级相关的其他注册。

Builder 对同一精确 OID 的读和写回调合并成一条注册，重复定义同一操作报错。注册之间拒绝任何重叠，包括精确实例落入已注册子树或子树相互包含。Builder 和运行时均返回 `agent` 类错误，失败时注册表保持原状。读写锁只保护注册表，handler 在锁外执行。删除对之后查找的请求生效，已取得回调的请求可执行完成。

- GetNext 在整个注册表中返回严格大于请求 OID 的最小可见实例，按数值子标识符比较。若当前子树耗尽，继续查询字典序后续注册，包括精确实例和其他子树。`on_get_next` 可以收到早于该子树的游标。只注册写回调的精确实例不参与读取和后继查找。返回的候选必须属于注册子树且大于游标；违反契约属于请求处理失败。只有全局无后继时，v2c 返回 `EndOfMibView`（OID 保持为请求 OID），v1 返回 `NoSuchName`（`error-index` 指向对应的请求项）。RFC 1157 §4.1.3、RFC 3416 §4.2.2。
- GetBulk 仅用于 v2c。设请求 VarBind 数为 `L`，取 `N = min(max(non-repeaters, 0), L)`、`M = max(max-repetitions, 0)`、`R = L - N`。先按 GetNext 语义返回前 `N` 项，再按轮次和原请求顺序生成剩余 `R` 列的后继。实现逐项生成，无需按 `N + M × R` 预分配，也不设默认 VarBind 条数上限。某轮所有列均返回 `EndOfMibView` 时可在该轮结束。
- GetBulk 响应的大小预算取地址族 UDP 载荷上限、本地消息大小约束和已知的请求方接收上限中的最小值。按完整编码后的 SNMP 消息计量，包括外层 BER 长度字段。不含处理错误的响应超限时，从 VarBind 列表尾部裁掉整项，保留能装入预算的最长前缀，允许在一轮中间裁断。即使首项放不下，只要空列表的响应能装下，也发送 `NoError`、`error-index=0` 的空列表。生成的响应仍超限时静默丢弃。GetBulk 的大小处理不生成 `TooBig`。v2c Get、GetNext 和 Set 按各自 RFC 规则使用空列表、`error-index=0` 的 `TooBig` 替代响应，替代响应也超限时丢弃。见 RFC 3416 §2.3、§4.2.1–§4.2.3、§4.2.5。
- Set：单 VarBind 写入，无多 VarBind 事务与回滚。v2c（RFC 3416 §4.2.5）：未注册/只读 OID 回 `NotWritable`，类型不符回 `WrongType`；`NoAccess` 仅用于 MIB view 拒绝访问，首期没有 view 机制，因此不产生。v1（RFC 1157 §4.1.5、RFC 2576 §4.3）：未注册或不可写 OID 回 `NoSuchName`，类型不符回 `BadValue`；v1 不产生 `ReadOnly`。handler 失败回 `GenErr`（v2c 显式指定时回 `WrongValue`，v1 对应 `BadValue`）。
- v1 下的 Counter64（RFC 2576 §4.1.2.1）：Counter64 实例在 v1 视图中视为不存在。v1 Get 命中 Counter64 实例回 `NoSuchName`，error-index 指向该 VarBind；v1 GetNext/Walk 跳过 Counter64 实例，其后无非 Counter64 实例时回 `NoSuchName`；v1 请求中携带 Counter64 值视为畸形，直接丢弃、不回包。

## 6. 协议与 BER 覆盖

- ASN.1 标签：`Null`(0x05)、`Integer`(0x02)、`OctetString`(0x04)、`Oid`(0x06)、`IpAddress`(0x40)、`Counter32`(0x41)、`Gauge32`(0x42)、`TimeTicks`(0x43)、`Opaque`(0x44)、`Counter64`(0x46)、`NoSuchObject`(0x80)、`NoSuchInstance`(0x81)、`EndOfMibView`(0x82)、`Sequence`(0x30)。
- PDU 标签：`GetRequest`(0xA0)、`GetNextRequest`(0xA1)、`GetResponse`(0xA2)、`SetRequest`(0xA3)、`TrapV1`(0xA4)、`GetBulkRequest`(0xA5)、`InformRequest`(0xA6)、`TrapV2`(0xA7)。
- `Message` 含 `std::optional<TrapV1Fields>`（enterprise、agent_address、generic_trap、specific_trap、timestamp），仅 `TrapV1` 有效，编码位于 VarBind 列表之前。
- 报文上限为 UDP 载荷上限：IPv4 65507 字节、IPv6 65527 字节（见 §7）。65535 是 RFC 2578 对 OCTET STRING 的 SMI 长度上限，不是报文上限。RFC 1157 §4 只要求接收 484 字节以内的报文，并建议尽量支持更大报文。
- Counter64 只能出现在 v2c 报文中（RFC 2576 §1.4）：编码 v1 报文时遇到 Counter64 返回 `Error{category="protocol"}` 且不发送；解码 v1 报文时遇到 Counter64 返回 `Error{category="protocol"}`。Agent 侧处理见 §5。
- BER 长度采用定长形式。编码器输出最短定长表示；解码器接受合法的短、长定长形式，包括长形式长度字段含前导零，或对小于 128 的内容长度使用长形式（RFC 3417 §8、§8.1）。解码时拒绝不定长 `0x80`、保留长度首字节 `0xFF`、长度字段不完整、长度数值溢出、内容越过父 TLV 或数据报边界，以及外层消息后的多余字节。仍只支持已列出的标签和各类型规定的 primitive/constructed 形式，整数按最小二进制补码表示。BER 错误返回 `Error{category="ber"}`。
- `scripts/check_protocol_model_coverage.py` 强制每个标签与 PDU 类型具备成对 `encode_*` / `decode_*` 及 RFC fixture 测试，作为 release-blocking gate。

## 7. 传输边界

- `Service<Role>` 拥有默认 `UdpTransport`；`Transport<Role>` 契约可注入（单测 mock 与未来实现）。
- IPv4 + IPv6 双栈 endpoint。
- Agent 默认 UDP 161、NotificationReceiver 默认 162、Manager 用 OS 临时源端口，均可由 Builder 覆盖；绑定失败返回 `Error{category="transport"}`。
- Manager 用单调 `request_id` 关联响应，同时校验响应版本、community 和源 endpoint（IP 与 UDP 端口）。未知 id、错误来源、重复响应或不匹配的版本和 community 均丢弃。
- 收包边界：截断的数据报、超过地址族 UDP 载荷上限的数据报（IPv4 65507、IPv6 65527 字节，不支持 jumbogram）、BER 或 PDU 结构无法解析的报文、版本或角色不支持的 PDU 均静默丢弃。Agent 即使读到了 `request-id` 也不回包。Manager 丢弃后继续在原等待期限内接收匹配的 Response，等待耗尽按正常超时与重试规则处理。NotificationReceiver 丢弃时不调用 `on_trap`。单个坏包不终止服务循环。RFC 1157 §4.1；v2c 消息结构见 RFC 1901 §3。
- 请求处理边界：完整解码、版本和 community 匹配且 PDU 可由 Agent 处理后，再执行操作校验。合法请求的内容错误使用该操作定义的状态或异常值，例如 Set 类型不匹配按 §5 返回 `WrongType` 或 `BadValue`。`GenErr` 用于操作处理中没有更具体映射的失败，`error-index` 按该操作指向失败的原请求项。
- community 不匹配时 Agent 静默丢弃，首期不发送 authenticationFailure trap（留待后续）。authenticationFailure 是 v1 与 v2c 共有的通用 trap：v1 为 generic-trap 4（RFC 1157 §4.1.6.5），v2c 为 `snmpTraps 5`，即 1.3.6.1.6.3.1.1.5.5（RFC 3418）。不做 v3 版本协商。

## 8. CMake 目标、选项与门禁

启用的目标均提供 `snmpwrap::*` 构建树别名与安装导出。依赖随目标传递。

| 目标 | 直接依赖 | 启用条件 |
|---|---|---|
| `snmpwrap::core` | 无 SnmpWrap 层依赖 | 始终启用 |
| `snmpwrap::protocol` | `snmpwrap::core` | 显式启用 protocol，或启用任一角色 |
| `snmpwrap::transport` | `snmpwrap::core` | 启用任一角色 |
| `snmpwrap::manager` | `snmpwrap::protocol`、`snmpwrap::transport` | 启用 Manager 或聚合 SDK。提供 `ManagerPeer` 和 `NotificationReceiver` |
| `snmpwrap::agent` | `snmpwrap::protocol`、`snmpwrap::transport` | 启用 Agent 或聚合 SDK |
| `snmpwrap::sdk` | `snmpwrap::manager`、`snmpwrap::agent` | `CXXSNMP_BUILD_SDK=ON` |

`CXXSNMP_BUILD_SDK` 和 `CXXSNMP_BUILD_PROTOCOL` 默认 `ON`，`CXXSNMP_BUILD_MANAGER` 和 `CXXSNMP_BUILD_AGENT` 的独立选项默认 `OFF`。聚合 SDK 打开时自动启用两种角色及其依赖，默认完整构建导出全部六个目标。关闭聚合 SDK 后可独立选择角色。若两种角色均关闭，则按 protocol 选项导出 core + protocol 或仅导出 core。每种安装配置只发放已启用组件的公开头和目标；完整 SDK 提供 §2 的聚合门面，单角色包通过对应角色组件的公开头提供其 API。

其他选项为 `CXXSNMP_BUILD_TESTS`（跟随 `BUILD_TESTING`）、`CXXSNMP_BUILD_EXAMPLES`（默认 `OFF`）、`CXXSNMP_USE_SYSTEM_DEPS`（默认 `OFF`）、`CXXSNMP_SDK_CXX_STANDARD`（默认 17）、`CXXSNMP_MSVC_RUNTIME_LIBRARY` 和 `BUILD_SHARED_LIBS`。

依赖策略为默认 bundle `third_party/tl/expected.hpp`（CC0，与 cxxmcp 同源），安装树包含该头。`CXXSNMP_USE_SYSTEM_DEPS=ON` 时用 `find_package(tl-expected CONFIG REQUIRED)`，安装树不包含 bundled 头，导出的 snmpwrap 包配置负责查找该依赖。详见 [DEPENDENCY_POLICY.md](../DEPENDENCY_POLICY.md)。

`sdk_boundary` 禁止公共头包含平台 socket 头、暴露 Transport 实现细节、依赖私有头或包含除 `tl/expected.hpp` 外的第三方头。每个公共头在 `tests/sdk/public_headers/` 有独立编译 fixture。

Release-blocking 门禁如下，每项通过 `snmpwrap_mark_release_blocking()` 注册：

1. `protocol` — BER/消息编解码及 RFC fixture，覆盖 RFC 3417 §8.1 的合法非最短定长编码及损坏长度字段。
2. `protocol_coverage` — 对称覆盖脚本。
3. `manager_agent_loopback` — 同进程 UDP 请求/响应，覆盖坏包静默丢弃、同步取消唤醒、raw request 配置不匹配和遍历终止。
4. `agent_registry` — 重叠拒绝、运行时增删、跨子树 GetNext、GetBulk 截断及空响应、Set 边界。
5. `public_targets` — 目标关系、默认聚合和独立组件配置，以及 `NotificationReceiver` 的 Manager 目标归属。
6. `public_header_*` — 每个公共头的独立编译 fixture。
7. `sdk_boundary` — 公开头依赖边界，包括从公开头到私有 BER 头的间接包含。
8. `package_smoke` — bundled 和 system 两种模式各自安装到独立前缀，校验 `tl/expected.hpp` 的安装差异及 `ber.hpp` 不在安装树。外部工程仅用 `find_package(snmpwrap CONFIG REQUIRED)` 发现包，并编译、链接到导出目标；完整 SDK 验证聚合包和 Manager 库的 NotificationReceiver 归属，独立组件配置验证只导出启用的目标。
9. `release_gate_manifest` — 校验完整 SDK 发布配置的门禁清单与实际 CTest 注册一致。

## 9. 实现顺序与验收

从新的实现 Wayfinder 或 GitHub 实施议题按依赖顺序推进，每层以对应测试验收：

1. `core` + `protocol`，运行 `protocol` 和 `protocol_coverage`。
2. `transport` + `manager` / `agent` 的请求路径，运行 `manager_agent_loopback` 和 `agent_registry`。
3. `NotificationReceiver`，运行独立 Trap 单测及 UDP 回环测试，覆盖 v1/v2c Trap 投递和坏包后继续接收。
4. CMake install/export，在完整 SDK 发布配置运行 `public_targets`、`public_header_*`、`sdk_boundary`、`package_smoke` 和 `release_gate_manifest`。
5. 汇总已执行的门禁和阶段测试结果到 `docs/conformance_evidence.md`。net-snmp 互操作可选，工具不可用时记录为未执行。

详细文档纪律见 `AGENTS.md` 与 `docs/conformance_evidence.md`。

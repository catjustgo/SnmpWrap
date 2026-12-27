# SNMP 基础概念（面向开发者的阅读笔记）

这份文档是给人读的，用来把 SNMP 开发前需要建立的概念一次讲清楚：从「谁跟谁说话」到「一个 UDP 报文里每一个字节是什么」。不涉及本项目的编码规范或给自动化工具看的约定，只讲协议本身。

阅读顺序建议：先看第 1、2 节建立整体图景，再按 **SMI → MIB → OID/实例 → BER → Message/PDU → VarBind → 操作语义** 的顺序读。第 6 节（PDU 完整包体）是核心，前面几节都是为它铺垫的。

---

## 目录

1. [SNMP 的整体图景](#1-snmp-的整体图景)
2. [SMI：管理信息的语法规则](#2-smi管理信息的语法规则)
3. [MIB：被管理对象的定义库](#3-mib被管理对象的定义库)
4. [OID 与实例命名](#4-oid-与实例命名)
5. [ASN.1 BER：线协议编码](#5-asn1-ber线协议编码)
6. [Message 与 PDU：完整包体](#6-message-与-pdu完整包体)
7. [VarBind：名字与值的配对](#7-varbind名字与值的配对)
8. [协议操作：每种 PDU 怎么用](#8-协议操作每种-pdu-怎么用)
9. [传输、错误与实现中的坑](#9-传输错误与实现中的坑)
10. [表索引与实例 OID 的构造](#10-表索引与实例-oid-的构造)
11. [其余 PDU 的完整包体（逐字节）](#11-其余-pdu-的完整包体逐字节)
12. [SNMPv3 报文概览](#12-snmpv3-报文概览)
13. [调试与互通验证](#13-调试与互通验证)
14. [术语对照与 RFC 索引](#14-术语对照与-rfc-索引)

---

## 1. SNMP 的整体图景

SNMP（Simple Network Management Protocol）是一套**请求/响应 + 异步通知**的应用层协议，几乎全部跑在 UDP 上。它的角色划分非常固定：

```
        ┌────────────────────┐                      ┌────────────────────┐
        │      Manager       │                      │       Agent        │
        │  发起 Get/Set ...  │ ── UDP 161 ────────► │  持有被管理对象     │
        │  接收 Trap         │ ◄── Response ─────── │  查/改本地 MIB 数据 │
        └────────────────────┘                      └────────────────────┘
                 ▲
                 │  UDP 162（Trap / Inform 的目的端口）
                 └──────────────────────── Agent 主动发通知
```

几个容易被混淆的概念，先一次分清：

| 概念 | 是什么 | 类比 |
|---|---|---|
| **SMI** | 一套**规则**：规定对象能用什么数据类型、怎么命名、怎么定义 | 语言的语法规范 |
| **MIB** | 用 SMI 写出来的**具体对象清单**（名字、OID、类型、读写权限） | 按语法写成的字典/数据模型 |
| **OID** | 一个对象或对象实例的**数字地址**，树状层级 | 路径 |
| **Managed Object** | MIB 中定义的一个可被管理的**数据项**（如 `sysDescr`） | 字段定义 |
| **Instance** | 某个对象的具体一份值，由 OID 加索引唯一确定（如 `sysDescr.0`） | 字段的某个具体值 |
| **VarBind** | 报文里携带的一个 `(OID, value)` 对 | 一条「键=值」记录 |
| **PDU** | 协议数据单元，报文里真正表达「做什么」的部分 | 一次函数调用的参数包 |
| **Community** | v1/v2c 用来做粗粒度认证的明文字符串 | 共享口令（不是加密密钥） |

**一个关键认知**：SNMP 线上传输的**只有数字 OID 和值**，不带任何 MIB 名字或类型说明。MIB 是通信双方各自持有的「解释手册」。因此一个只实现协议层的库完全可以不懂 MIB，就能和真实设备互通；反过来，要把 `1.3.6.1.2.1.1.1.0` 显示成 `sysDescr.0` 并知道它是 DisplayString，才需要 MIB 解析。

### 版本差异速览

| 版本 | 报文 version 值 | 认证方式 | 主要能力 |
|---|---|---|---|
| v1 | `0` | community 明文 | Get / GetNext / Set / Response / Trap（5 种 PDU） |
| v2c | `1` | community 明文（沿用 v1 框架） | 新增 GetBulk、Inform、SNMPv2-Trap；更细的错误码；VarBind 内可携带异常标记 |
| v3 | `3` | USM：用户名 + 认证(HMAC) + 加密(DES/AES) | 在 v2c 协议操作基础上增加安全与引擎发现 |

v1 和 v2c **共用同一个 Message 信封**（`version` + `community` + `data`），区别只在 `version` 取值和 PDU 集合。v3 的 Message 信封则完全不同。

一个容易被忽略的细节：v2c 的 `version` 是 `1`，不是 `2`。这是因为 RFC 1901 定义的是「带 community 管理框架的 SNMPv2」，文档里明确写的是 `version(1) -- modified from RFC 1157`。

---

## 2. SMI：管理信息的语法规则

SMI（Structure of Management Information）解决三件事：

1. **允许哪些数据类型**（不能随便用 ASN.1 的全部类型）；
2. **对象怎么命名**（OID 树）；
3. **对象怎么定义**（`OBJECT-TYPE` 等宏）。

SMIv1 由 RFC 1155 定义，配合 RFC 1157（v1 协议）；SMIv2 由 RFC 2578 定义，配合 RFC 1902/1905（v2c 协议）。实际设备里两套类型都会出现，所以**解码器必须同时认得两套标签**。

### 2.1 SMI 允许的数据类型（BER 实现必背）

ASN.1 的 TLV 中，Tag 字节高 2 位表示类别（Universal=00、Application=01、Context-specific=10、Private=11），第 6 位是构造位（0=原始、1=构造），低 5 位是标签号。SMI 用到的类型及其**实际线上 Tag 字节**如下：

| SMI 类型 | 底层 ASN.1 | Tag 字节 | 取值范围 / 语义 |
|---|---|---|---|
| `INTEGER` / `Integer32` | Universal 2 | `0x02` | 有符号 32 位；BER 中按补码最短编码（大端） |
| `OCTET STRING` | Universal 4 | `0x04` | 二进制或文本；SMIv2 上限 65535 字节，超 255 字节互操作有风险 |
| `OBJECT IDENTIFIER` | Universal 6 | `0x06` | OID 值 |
| `NULL` | Universal 5 | `0x05` | 长度恒为 0，编码固定 `05 00` |
| `IpAddress` | `[APPLICATION 0]` | `0x40` | 4 字节网络字节序的 IPv4 地址 |
| `Counter` / `Counter32` | `[APPLICATION 1]` | `0x41` | 0..2³²-1，**可回绕**（wraps），用于累计计数 |
| `Gauge` / `Gauge32` / `Unsigned32` | `[APPLICATION 2]` | `0x42` | 0..2³²-1，**不回绕**（saturates），用于瞬时值 |
| `TimeTicks` | `[APPLICATION 3]` | `0x43` | 0..2³²-1，单位是 **1/100 秒**（百分之一秒） |
| `Opaque` | `[APPLICATION 4]` | `0x44` | 任意字节串，历史上用于「双层 ASN.1 包装」 |
| `Counter64` | `[APPLICATION 6]` | `0x46` | 0..2⁶⁴-1，仅 SMIv2/v2c（如高速接口字节计数） |

注意两点：

- `Gauge32` 和 `Unsigned32` 在 SMIv2 里都是 `[APPLICATION 2]`，**线上完全无法区分**；`Counter` 和 `Counter32` 同理都是 `0x41`。类型名只存在于 MIB 中，报文本身不携带。
- `Counter64` 的标签号是 **6**，跳过了 5（没有 APPLICATION 5）。别顺手写 `0x45`。

SMI 明确禁止把 `SEQUENCE`、`BOOLEAN`、`REAL` 等直接作为对象值类型。概念表和行在 MIB 里用 `SEQUENCE` 描述，但**永远不会被塞进 VarBind 的 value 里**。

### 2.2 文本约定（TEXTUAL-CONVENTION）

MIB 作者可以用 `TEXTUAL-CONVENTION` 给基础类型起个语义更精确的名字，例如：

- `DisplayString` → 底层是 `OCTET STRING`，限定 NVT ASCII 可打印字符；
- `SnmpAdminString` → 底层是 `OCTET STRING`，UTF-8 编码。

**文本约定不改变 BER 编码**。看到 `SYNTAX DisplayString` 时，线上仍然是 `0x04` 开头的 OCTET STRING。对协议层来说它完全是透明的。

### 2.3 `OBJECT-TYPE` 宏：一个对象的完整定义

SMIv2 中每个被管理对象都这样声明：

```asn1
sysDescr OBJECT-TYPE
    SYNTAX      DisplayString (SIZE (0..255))
    MAX-ACCESS  read-only
    STATUS      current
    DESCRIPTION
        "A textual description of the entity."
    ::= { system 1 }
```

各子句含义：

| 子句 | 含义 |
|---|---|
| `SYNTAX` | 值类型，必须是 SMI 允许的类型或文本约定，可加取值范围/枚举 |
| `UNITS`（可选） | 单位说明，如 "seconds"、"dBm"，纯文档性质 |
| `MAX-ACCESS` | 最大访问权限：`not-accessible` / `accessible-for-notify` / `read-only` / `read-write` / `read-create`（SMIv1 用 `ACCESS`，取值 `read-only`/`read-write`/`write-only`/`not-accessible`） |
| `STATUS` | `current` / `deprecated` / `obsolete` |
| `DESCRIPTION` | 人类可读说明 |
| `INDEX` / `AUGMENTS`（表行专用） | 定义行实例的索引怎么拼到列 OID 后面 |
| `DEFVAL`（可选） | 行创建时的默认值 |
| `::= { 父节点 子号 }` | 该对象在 OID 树上的位置 |

`MAX-ACCESS` 只是「理论上最大允许的访问级别」，实际某个 community 能不能写，还受 Agent 的访问控制（如 VACM）约束。

---

## 3. MIB：被管理对象的定义库

**SMI 是文法，MIB 是用这门文法写出的模块集合。** 一个 MIB 模块通常包含：

```asn1
IF-MIB DEFINITIONS ::= BEGIN

IMPORTS
    MODULE-IDENTITY, OBJECT-TYPE, Counter32, Integer32,
    mib-2                         FROM SNMPv2-SMI
    DisplayString, InterfaceIndex FROM SNMPv2-TC;

ifMIB MODULE-IDENTITY
    LAST-UPDATED "200006140000Z"
    ORGANIZATION "IETF Interfaces MIB Working Group"
    CONTACT-INFO "..."
    DESCRIPTION  "The MIB module to describe generic objects for network interface sub-layers."
    ::= { mib-2 31 }

ifNumber OBJECT-TYPE
    SYNTAX      Integer32
    MAX-ACCESS  read-only
    STATUS      current
    DESCRIPTION "The number of network interfaces present on this system."
    ::= { interfaces 1 }

ifTable OBJECT-TYPE
    SYNTAX      SEQUENCE OF IfEntry
    MAX-ACCESS  not-accessible
    STATUS      current
    DESCRIPTION "A list of interface entries."
    ::= { interfaces 2 }

ifEntry OBJECT-TYPE
    SYNTAX      IfEntry
    MAX-ACCESS  not-accessible
    STATUS      current
    INDEX       { ifIndex }
    ::= { ifTable 1 }

IfEntry ::= SEQUENCE {
    ifIndex          InterfaceIndex,
    ifDescr          DisplayString,
    ifOperStatus     INTEGER { up(1), down(2), testing(3), unknown(4),
                               dormant(5), notPresent(6), lowerLayerDown(7) }
}

ifDescr OBJECT-TYPE
    SYNTAX      DisplayString (SIZE (0..255))
    MAX-ACCESS  read-only
    STATUS      current
    DESCRIPTION "A textual string containing information about the interface."
    ::= { ifEntry 2 }

-- 还有 NOTIFICATION-TYPE、OBJECT-GROUP、MODULE-COMPLIANCE 等
END
```

### 3.1 标量对象与表对象

- **标量（scalar）**：一个 MIB 对象只有一个实例，实例 OID 固定为「对象 OID + `.0`」。例如 `sysDescr` 定义在 `{ system 1 }` = `1.3.6.1.2.1.1.1`，读它时请求的是 `1.3.6.1.2.1.1.1.0`。那个 `.0` 是**实例后缀**，不是对象定义的一部分。
- **表（table）**：SMI 里的「概念表」由三层构成：
  1. `ifTable`：`SEQUENCE OF IfEntry`，`MAX-ACCESS not-accessible`，本身不能直接读写；
  2. `ifEntry`：`INDEX { ifIndex }`，定义行键，`MAX-ACCESS not-accessible`，也不能直接读写；
  3. 列对象如 `ifDescr = { ifEntry 2 }`，这才是有值、可访问的对象。
  
  行的实例 OID = 「列对象 OID」 + 「INDEX 各字段的编码值」。若 `ifIndex = 3`，则 `ifDescr` 该行实例是 `1.3.6.1.2.1.2.2.1.2.3`。

这张图把「定义」和「实例」的关系说清楚了：

```
定义侧（MIB 里）                          实际实例（线上 OID）
system = 1.3.6.1.2.1.1
  └─ sysDescr = { system 1 } ───────────► 1.3.6.1.2.1.1.1.0      = "Linux ..."
     (对象 OID)                            (对象 OID + .0)

interfaces = 1.3.6.1.2.1.2
  └─ ifTable = { interfaces 2 }
       └─ ifEntry = { ifTable 1 }  INDEX { ifIndex }
            ├─ ifIndex = { ifEntry 1 }   ─► 1.3.6.1.2.1.2.2.1.1.3 = 3
            └─ ifDescr = { ifEntry 2 }   ─► 1.3.6.1.2.1.2.2.1.2.3 = "eth0"
```

### 3.2 常用标准 MIB

| MIB | 根 OID | 常见用途 |
|---|---|---|
| `SNMPv2-MIB` / `MIB-II` 的 `system` 组 | `1.3.6.1.2.1.1` | `sysDescr.0`、`sysUpTime.0`、`sysName.0`、`sysContact.0` |
| `IF-MIB`（`interfaces` 组） | `1.3.6.1.2.1.2` | `ifNumber.0`、`ifTable`、`ifInOctets`、`ifOperStatus` |
| `IP-MIB` | `1.3.6.1.2.1.4` | IP 地址、路由表 |
| `TCP-MIB` / `UDP-MIB` | `1.3.6.1.2.1.6` / `7` | 连接表 |
| `SNMPv2-MIB` 的 `snmp` 组 | `1.3.6.1.2.1.11` | `snmpInPkts.0`、`snmpSilentDrops.0` 等协议统计 |
| `SNMPv2-MIB` 的 `snmpTrap` 组 | `1.3.6.1.6.3.1.1.4` | `snmpTrapOID.0`、`snmpTrapEnterprise.0` |
| `enterprises` 私有树 | `1.3.6.1.4.1.<厂商号>` | 厂商自定义 MIB，如 Cisco 是 `1.3.6.1.4.1.9` |

当一个项目决定「先只做 Oid + VarBind 层、MIB 解析延后」，意思是：**协议层收发 1.3.6.1.2.1.1.1.0 这种数字 OID 完全正常**，只是不提供把数字翻译成 `sysDescr.0`、也不根据 MIB 校验类型/权限的功能。

---

## 4. OID 与实例命名

### 4.1 OID 树

OID（OBJECT IDENTIFIER）是一串无符号整数，从根往下逐层编号，书写时用点分隔，如 `1.3.6.1.2.1.1.1.0`。

```
  ITU-T(0) ── ...
root
  ├─ iso(1)
  │    └─ org(3)
  │         └─ dod(6)
  │              └─ internet(1) = 1.3.6.1
  │                   ├─ directory(1)
  │                   ├─ mgmt(2) ────────► mib-2(1) = 1.3.6.1.2.1
  │                   ├─ experimental(3)
  │                   ├─ private(4) ─────► enterprises(1) = 1.3.6.1.4.1
  │                   └─ snmpV2(6) ──────► snmpModules(3) = 1.3.6.1.6.3
  └─ ccitt(2) ── ...
```

约束（RFC 2578 §7.1.3）：最多 128 个子标识符；每个子标识符 ≤ 2³²-1。

### 4.2 BER 编码规则

OID 的字节串编码很紧凑，规则是：

1. 前两个子标识符 `a.b` 合成一个数 `40*a + b`，编码为**一个**子标识符（对 `1.3` 就是 `43 = 0x2B`）；
2. 之后每个子标识符按 **base-128 变长**编码：高位置 1 表示「还有后续字节」，最后一个字节最高位为 0；7 位有效位从高位到低位排；
3. 整串前面加 Tag `0x06` 和长度字节。

例子：`1.3.6.1.2.1.1.1.0`

```
1.3 → 40×1+3 = 43 = 0x2B
6   → 0x06
1   → 0x01
2   → 0x02
1   → 0x01
1   → 0x01
1   → 0x01
0   → 0x00

值部分：2B 06 01 02 01 01 01 00  （8 字节）
完整 TLV：06 08 2B 06 01 02 01 01 01 00
```

再举一个需要变长的例子：子标识符 `65536`（`0x10000`）：

```
65536 = 4×16384 + 0×128 + 0
→ 0x84 0x80 0x00   （前两字节置高位，最后一字节不置）
```

### 4.3 字典序（lexicographic order）——Walk 的基础

SNMP 的 `GetNext` / `GetBulk` 不按「点号字符串」排序，而是按 **OID 子标识符序列的数值逐项比较**：

- `1.3.6.1.2.1.2.2.1.2.9` < `1.3.6.1.2.1.2.2.1.2.10`（数值 9 < 10；若按字符串比则相反）；
- `1.3.6.1.2.1.1.1.0` < `1.3.6.1.2.1.1.3.0` < `1.3.6.1.2.1.2.2.1.1.1`。

Agent 把所有可访问实例排成一条全局有序链，GetNext 就是取「严格大于给定 OID 的第一个实例」。因此 Walk 越过一张表的最后一列时，会自动进入 MIB 里的下一个对象/下一张表，**必须靠检查返回 OID 是否仍在目标子树内来判断结束**，而不是等一个「表结束」标志。

---

## 5. ASN.1 BER：线协议编码

SNMP 使用 ASN.1 的 **BER（Basic Encoding Rules）** 子集。整条消息就是一个 BER 值，且**必须完整装在一个 UDP 数据报里**。

### 5.1 TLV：每个值都是「标签 + 长度 + 内容」

```
   ┌──────────┬──────────────┬──────────────────────┐
   │   Tag    │    Length    │       Value          │
   │ 1 字节   │  1 或多字节  │      Length 字节     │
   └──────────┴──────────────┴──────────────────────┘
```

**Tag 字节**：

```
 bit 7-6     bit 5           bit 4-0
 ┌──────┬───────────┬────────────────┐
 │class │ primitive │   tag number   │
 │      │ 0=P / 1=C │                │
 └──────┴───────────┴────────────────┘
 00 Universal   01 Application
 10 Context     11 Private
```

**Length 字节**：

- 短格式用一个字节表示 0..127，最高位为 0。
- 长格式首字节的低 7 位表示后续长度字节数，随后是大端长度值。例如长度 200 可编码为 `81 C8`，长度 300 可编码为 `82 01 2C`。RFC 3417 §8 也允许对小于 128 的长度使用长格式，或在长格式长度值中使用多余的前导零。SnmpWrap 解码器接受这些合法的定长形式。

**INTEGER 的编码**：有符号大端补码，且必须最短表示——最高字节若 >= `0x80`（会在有符号语义下变负），前面补一个 `0x00`。例如 `255` → `02 02 00 FF`；`-1` → `02 01 FF`；`0` → `02 01 00`。

**SEQUENCE**（`0x30`）和 **SEQUENCE OF**（也是 `0x30`）都是 Universal 16 构造类型， BER 层面没有区别；**IMPLICIT tagging** 会把外层的 `0x30` 换成 context-specific 的构造标签（如 PDU 的 `0xA0`），内部结构不变。

**IMPLICIT vs EXPLICIT**：
- `IMPLICIT`：用自定义标签**替换**原标签，不新增一层 TLV；
- `EXPLICIT`：在原 TLV 外面**再包一层**标签 TLV。

SNMP v1/v2c 的 PDU 用 `[n] IMPLICIT`，所以 PDU 的 Tag 直接就是 `0xA0`..`0xA8`，里面直接跟 `request-id` 等字段，**不要**再期待里面还有一层 `0x30`。

### 5.2 从零手工解一个 VarBind

`30 0C 06 08 2B 06 01 02 01 01 01 00 05 00`

| 偏移 | 字节 | 含义 |
|---|---|---|
| 0 | `30` | SEQUENCE（一个 VarBind） |
| 1 | `0C` | 后续内容 12 字节 |
| 2 | `06 08 ...` | OBJECT IDENTIFIER，8 字节值 = `1.3.6.1.2.1.1.1.0` |
| 12 | `05 00` | NULL（请求中占位用的 value） |

---

## 6. Message 与 PDU：完整包体

这一节是整份文档的核心。**一个 UDP 数据报 = 一个完整 BER 编码的 Message**。

### 6.1 外层信封：Message

RFC 1157（v1）和 RFC 1901（v2c）的定义：

```asn1
Message ::=
    SEQUENCE {
        version     INTEGER { version-1(0) },  -- v1=0；v2c=1 (RFC 1901)
        community   OCTET STRING,
        data        ANY                         -- 这里放 PDU
    }
```

用树状结构展开一个完整的 v2c GetRequest：

```
Message  (SEQUENCE, 0x30)
├── version    INTEGER        = 1          (v1 为 0，v2c 为 1)
├── community  OCTET STRING   = "public"
└── data       PDU  [0] IMPLICIT           (Tag 0xA0, GetRequest-PDU)
     ├── request-id      INTEGER  = 0x12345678
     ├── error-status    INTEGER  = 0       (请求中恒为 0)
     ├── error-index     INTEGER  = 0       (请求中恒为 0)
     └── variable-bindings  SEQUENCE OF VarBind
          └── VarBind (SEQUENCE, 0x30)
               ├── name   OBJECT IDENTIFIER = 1.3.6.1.2.1.1.1.0
               └── value  NULL              (请求中忽略，用 NULL 占位)
```

### 6.2 全部 PDU 类型与 Tag

PDU 由 context-specific 的**构造标签**区分，解码时看第一个字节即可：

| Tag 字节 | PDU 名称 | v1 | v2c | 发送方 → 接收方 | 说明 |
|---|---|---|---|---|---|
| `0xA0` `[0]` | GetRequest-PDU | ✓ | ✓ | Manager → Agent | 精确读取一个或多个实例 |
| `0xA1` `[1]` | GetNextRequest-PDU | ✓ | ✓ | Manager → Agent | 取字典序下一个实例 |
| `0xA2` `[2]` | GetResponse-PDU / Response-PDU | ✓ | ✓ | Agent → Manager | 响应请求（v1/v2c 名字不同，Tag 相同） |
| `0xA3` `[3]` | SetRequest-PDU | ✓ | ✓ | Manager → Agent | 写入/创建实例 |
| `0xA4` `[4]` | Trap-PDU | ✓ | ✗ | Agent → Manager | v1 专用陷阱，结构特殊 |
| `0xA5` `[5]` | GetBulkRequest-PDU | ✗ | ✓ | Manager → Agent | 一次取多行 |
| `0xA6` `[6]` | InformRequest-PDU | ✗ | ✓ | Manager → Manager | 需对方回 Response 确认的通知 |
| `0xA7` `[7]` | SNMPv2-Trap-PDU | ✗ | ✓ | Agent → Manager | v2c 陷阱，复用通用 PDU 结构 |
| `0xA8` `[8]` | Report-PDU | ✗ | (v3) | Agent → Manager | v3 引擎发现用，v1/v2c 不涉及 |

注意 `[4]` 在 v2c 中被**弃用**（RFC 1905 明确写 `-- [4] is obsolete`）：v2c 不用 v1 那种带 enterprise/generic-trap 字段的 Trap，而是用 `[7]` 加两个特殊 VarBind 表达。

### 6.3 v1 的 PDU 结构（除 Trap 外）

RFC 1157 中 GetRequest / GetNextRequest / GetResponse / SetRequest 四种 PDU 结构完全一致，只是 Tag 不同：

```asn1
GetRequest-PDU ::=
    [0] IMPLICIT SEQUENCE {
        request-id          RequestID,      -- INTEGER
        error-status        ErrorStatus,    -- 请求中恒为 0
        error-index         ErrorIndex,     -- 请求中恒为 0
        variable-bindings   VarBindList
    }
-- [1] GetNextRequest, [2] GetResponse, [3] SetRequest 同理
```

### 6.4 v1 的 Trap-PDU 结构（特例）

只有 v1 Trap 没有 `request-id` / `error-status` / `error-index`，而是 6 个专有字段：

```asn1
Trap-PDU ::=
    [4] IMPLICIT SEQUENCE {
        enterprise      OBJECT IDENTIFIER,  -- 产生陷阱的企业/设备 OID
        agent-addr      NetworkAddress,     -- 通常是 [APPLICATION 0] IpAddress (0x40 + 4字节)
        generic-trap    INTEGER {           -- 通用陷阱类型 0..6
            coldStart(0), warmStart(1), linkDown(2), linkUp(3),
            authenticationFailure(4), egpNeighborLoss(5),
            enterpriseSpecific(6)
        },
        specific-trap   INTEGER,            -- 企业自定义代码；非 6 时通常为 0，但字段必须存在
        time-stamp      TimeTicks,          -- 代理自上次初始化起的时间，单位 1/100 秒
        variable-bindings  VarBindList      -- 附加信息
    }
```

### 6.5 v2c 的 PDU 与 BulkPDU 结构

```asn1
PDU ::=                       -- [0] GetRequest, [1] GetNext,
    SEQUENCE {                -- [2] Response, [3] SetRequest,
        request-id          Integer32,      -- [6] InformRequest, [7] SNMPv2-Trap 共用
        error-status        INTEGER { ... },-- 见 9.2 错误码表
        error-index         INTEGER (0..max-bindings),
        variable-bindings   VarBindList
    }

BulkPDU ::=                   -- [5] GetBulkRequest-PDU，结构对齐 PDU
    SEQUENCE {
        request-id          Integer32,
        non-repeaters       INTEGER (0..max-bindings),
        max-repetitions     INTEGER (0..max-bindings),
        variable-bindings   VarBindList     -- value 全部忽略
    }
```

GetBulk 把 `error-status` / `error-index` 的位置换成了 `non-repeaters` / `max-repetitions`，这是它不能套用普通 PDU 解析函数的原因。

### 6.6 逐字节解剖：完整的 GetRequest（v2c）

请求 `sysDescr.0`，community = `public`，request-id = `0x12345678`（305419896）。下面 43 个字节是实际发出的完整 UDP 载荷（已按 BER 规则构造校验）：

```
30 29
   02 01 01
   04 06 70 75 62 6C 69 63
   A0 1C
      02 04 12 34 56 78
      02 01 00
      02 01 00
      30 0E
         30 0C
            06 08 2B 06 01 02 01 01 01 00
            05 00
```

逐段拆解：

| 偏移 | 字节 | 层级 | 含义 |
|---|---|---|---|
| 0 | `30 29` | Message | SEQUENCE，内容 0x29 = 41 字节（整包 43 字节） |
| 2 | `02 01 01` | version | INTEGER = 1（SNMPv2c） |
| 5 | `04 06 70 75 62 6C 69 63` | community | OCTET STRING 6 字节 = ASCII `"public"` |
| 13 | `A0 1C` | PDU | Context-specific 构造 [0] = GetRequest，内容 28 字节 |
| 15 | `02 04 12 34 56 78` | request-id | INTEGER = 305419896 |
| 21 | `02 01 00` | error-status | INTEGER = 0 (noError) |
| 24 | `02 01 00` | error-index | INTEGER = 0 |
| 27 | `30 0E` | VarBindList | SEQUENCE OF，内容 14 字节 |
| 29 | `30 0C` | VarBind[1] | SEQUENCE，内容 12 字节 |
| 31 | `06 08 2B 06 01 02 01 01 01 00` | name | OID = `1.3.6.1.2.1.1.1.0` (`sysDescr.0`) |
| 41 | `05 00` | value | NULL（请求中占位） |

对应的成功响应（59 字节，值为 `"Linux router 5.4"`）：

```
30 39
   02 01 01
   04 06 70 75 62 6C 69 63
   A2 2C
      02 04 12 34 56 78
      02 01 00
      02 01 00
      30 1E
         30 1C
            06 08 2B 06 01 02 01 01 01 00
            04 10 4C 69 6E 75 78 20 72 6F 75 74 65 72 20 35 2E 34
```

变化只在三处：PDU Tag `A0 → A2`（GetResponse）、VarBind 的 value 由 `05 00` 变成 `04 10 ...`（16 字节 OCTET STRING）、以及各层长度字段随之增大。`request-id` 必须原样回传，Manager 靠它把响应和待处理请求对应起来。

### 6.7 逐字节解剖：v1 Trap 与 v2c Trap

**v1 Trap**（43 字节）：enterprise = `1.3.6.1.4.1.9.1.1`，agent-addr = `10.0.0.1`，generic-trap = 0（coldStart），specific-trap = 0，time-stamp = 12345，VarBindList 为空：

```
30 29 02 01 00 04 06 70 75 62 6C 69 63
A4 1C
   06 08 2B 06 01 04 01 09 01 01     enterprise
   40 04 0A 00 00 01                 agent-addr (IpAddress)
   02 01 00                          generic-trap = coldStart
   02 01 00                          specific-trap = 0
   02 02 30 39                       time-stamp = 12345 (1/100s ≈ 123.45s)
   30 00                             VarBindList 空
```

注意 `version = 0`，且 PDU 是 `A4`；`40 04 0A 00 00 01` 的 `0x40` 是 `[APPLICATION 0]` IpAddress。

**v2c Trap**（71 字节）：不用专有字段，而是把关键信息放在 VarBindList 的前两项：

```
30 45 02 01 01 04 06 70 75 62 6C 69 63
A7 38
   02 05 00 87 65 43 21             request-id = 0x87654321 (2271560481)
   02 01 00                         error-status = 0
   02 01 00                         error-index = 0
   30 29
      30 0E 06 08 2B 06 01 02 01 01 03 00 02 02 30 39
            └─ sysUpTime.0 = 12345
      30 17 06 0A 2B 06 01 06 03 01 01 04 01 00
            06 09 2B 06 01 06 03 01 01 05 01
            └─ snmpTrapOID.0 = 1.3.6.1.6.3.1.1.5.1 (coldStart)
```

RFC 3418 规定：v2c Trap / Inform 的 VarBindList **必须**以 `sysUpTime.0`（`1.3.6.1.2.1.1.3.0`）和 `snmpTrapOID.0`（`1.3.6.1.6.3.1.1.4.1.0`）开头，后者值为该通知自身的 OID（标准陷阱如 `coldStart = 1.3.6.1.6.3.1.1.5.1`，或企业自定义的 `enterprises` 下某个 OID）。后面的 VarBind 才是通知的附加参数。

这也是为什么 v1 Trap 和 v2c Trap 的接收处理要分开：字段布局完全不同。

### 6.8 GetBulk 包体

```
30 38
   02 01 01
   04 06 70 75 62 6C 69 63
   A5 2B                            GetBulkRequest-PDU
      02 04 11 22 33 44             request-id
      02 01 01                      non-repeaters = 1
      02 01 02                      max-repetitions = 2
      30 1D
         30 0C 06 08 2B 06 01 02 01 01 03 00 05 00
              └─ sysUpTime.0 (非重复列)
         30 0D 06 09 2B 06 01 02 01 02 02 01 02 05 00
              └─ ifDescr (重复列，列对象 OID，无索引)
```

---

## 7. VarBind：名字与值的配对

```asn1
-- v1 (RFC 1157)
VarBind ::=
    SEQUENCE {
        name    ObjectName,      -- OBJECT IDENTIFIER
        value   ObjectSyntax     -- 第 2.1 节的数据类型之一
    }

VarBindList ::= SEQUENCE OF VarBind
```

**VarBind 是 PDU 里唯一承载数据的地方**。Get/GetNext/GetBulk/Set 都是围绕一串 VarBind 工作。

### 7.1 读取类请求里的 value 被忽略

在 GetRequest、GetNextRequest、GetBulkRequest 这些**读取类请求**中，只有 `name` 有意义，`value` 字段被接收方忽略，但**必须是一个合法 BER 值**。惯例填 `NULL`（`05 00`）。v2c 的 ASN.1 里专门给它起了名字 `unSpecified NULL`。

写请求（SetRequest）则相反：`name` 和 `value` 都有效。

### 7.2 v2c 的三种异常值（v1 没有）

RFC 1905 把 VarBind 的 value 扩展成一个 CHOICE，允许在**不设置 PDU 级 error-status 的情况下**，逐个 VarBind 报告「取不到」的原因：

```asn1
VarBind ::=
    SEQUENCE {
        name    ObjectName,
        CHOICE {
            value           ObjectSyntax,
            unSpecified     NULL,                -- 请求中占位
            noSuchObject    [0] IMPLICIT NULL,   -- 对象 OID 前缀根本不存在
            noSuchInstance  [1] IMPLICIT NULL,   -- 对象存在，但这个实例不存在
            endOfMibView    [2] IMPLICIT NULL    -- 字典序已到 MIB 视图末尾
        }
    }
```

它们的完整 TLV 分别是：

| 异常 | 字节 | 典型场景 |
|---|---|---|
| `noSuchObject` | `80 00` | Get 一个完全不存在的 OID，如 `1.3.6.1.2.1.999.1.0` |
| `noSuchInstance` | `81 00` | Get `ifDescr.999` 而设备只有 4 个接口 |
| `endOfMibView` | `82 00` | Walk 到最后一个实例之后，GetNext/GetBulk 的返回值 |

这是 v1 与 v2c 在错误处理上最直观的差别：

- **v1**：一个 VarBind 出错 → 整个 PDU 失败，`error-status = noSuchName(2)`，`error-index = 出错 VarBind 的序号（从 1 开始）`，响应里的 VarBindList 原样回传请求内容（不含值）。
- **v2c**：读取类错误通常**不设置 error-status**（保持 `noError`），而是把出错那一项的 value 填成 `80 00`/`81 00`/`82 00`，其余项正常返回。`error-status` / `error-index` 主要用于 `tooBig`、`genErr` 以及 Set 失败。

### 7.3 一个含异常的响应片段

请求 `1.3.6.1.2.1.1.1.0` 和 `1.3.6.1.2.1.2.2.1.2.999`，v2c Agent 可能回：

```
VarBindList (30 24)
  ├─ VarBind 1 (30 11): name = 1.3.6.1.2.1.1.1.0,
  │                     value = 04 05 4C 69 6E 75 78  (OCTET STRING "Linux")
  └─ VarBind 2 (30 0F): name = 1.3.6.1.2.1.2.2.1.2.999,
                        value = 81 00  (noSuchInstance)
```

注意 `999` 在 OID 里按 base-128 编码为 `87 67`（`999 = 7×128 + 75`），不是单字节 `0xE7`。

`error-status` 仍是 0，调用方必须逐项检查 VarBind 的 value 标签，不能只看 PDU 的错误状态。

---

## 8. 协议操作：每种 PDU 怎么用

### 8.1 Get：精确读取

请求中的 OID 必须是**实例的完整 OID**（标量要带 `.0`）。Agent 逐个精确匹配，匹配不到按 7.2 节规则报错。VarBind 顺序与响应一一对应。

### 8.2 GetNext 与 Walk：字典序遍历

GetNext 对每个请求 OID，返回全局有序实例链中「严格大于它」的**第一个**实例的 `(name, value)`。注意返回的 `name` 是**下一个实例的 OID**，和请求的 OID 不同——Manager 要拿返回 OID 作为下一次请求。

典型的 Walk 循环：

```
请求: GetNext(1.3.6.1.2.1.2.2.1.2)          列对象起点（不带索引）
响应: (1.3.6.1.2.1.2.2.1.2.1 = "eth0")
请求: GetNext(1.3.6.1.2.1.2.2.1.2.1)
响应: (1.3.6.1.2.1.2.2.1.2.2 = "eth1")
 ...
响应: (1.3.6.1.2.1.2.2.1.3.1 = 1500)   ← 已经跨到下一列 ifMtu！
                                         检查子树前缀，发现越界，停止
```

Walk 的判定条件（v2c）：返回 OID 不以目标子树前缀开头，或 value 是 `endOfMibView`；v1 则是 `error-status = noSuchName` 或返回 OID 越界。

一次 GetNext 请求里可以放**多个 VarBind**（多列并行 Walk），Agent 各自独立取下一个，这是常见的表格遍历优化。

### 8.3 GetBulk：批量遍历（仅 v2c）

`non-repeaters = N`，`max-repetitions = M`，请求 VarBind 数 = `L`，重复变量数 `R = max(L - N, 0)`。响应的 VarBind 数**最多**为 `N + M × R`：

- 前 `min(N, L)` 个请求 OID：各取 1 次「字典序下一个」（和 GetNext 一样）；
- 剩下 `R` 个请求 OID：每个连续取 `M` 次「字典序下一个」，按**先轮次、后变量**的顺序排列。

例如 `N=1, M=2`，请求 `(sysUpTime.0, ifDescr, ifMtu)`：

```
响应顺序：
  [1] sysUpTime.0 的下一个            (非重复)
  [2] ifDescr 的第 1 个 successor     ┐ 第 1 轮
  [3] ifMtu 的第 1 个 successor       ┘
  [4] ifDescr 的第 2 个 successor     ┐ 第 2 轮
  [5] ifMtu 的第 2 个 successor       ┘
```

Agent 可以因为报文大小限制、全部走到 `endOfMibView`、或处理耗时而少返回一些 VarBind。按大小截断时从末尾移除整项。若完整编码的空列表响应能放进预算，可回空列表和 `noError`；响应仍超限时丢弃。GetBulk 的大小截断规则见 RFC 3416 §4.2.3 和 [实施规格 §5](spec.md#5-agent-api)。`max-repetitions` 过大可能导致 UDP 分片。

### 8.4 Set：写入

Set 的 VarBindList 中每一项的 value 是新值。RFC 1905 把 Set 概念上分成两阶段：**先全部校验，再全部写入**，理想情况下具有原子性；失败时用 `commitFailed` / `undoFailed` 等状态码报告，并用 `error-index` 指向具体项。

v1 的错误模型更简单。不存在或不可写的对象返回 `noSuchName`，不合法的 Set 值返回 `badValue`。`error-index` 指向第一处出错的 VarBind。参见 RFC 1157 §4.1.5。

> 本项目的第一个里程碑明确**不做 Set 事务回滚**，按单个 VarBind 写入并返回对应 error-status 处理；这是有意的范围取舍，不是协议要求。

### 8.5 Trap 与 Inform：通知

- **Trap**（`0xA4` v1 / `0xA7` v2c）：Agent 主动发往 Manager 的 UDP 162，**无确认、不重传**，丢了就丢了。
- **Inform**（`0xA6` v2c）：Manager → Manager 的通知，接收方**必须回一个 `Response-PDU`**，否则发送方认为失败可重试。
- v1 Trap 用专有字段描述事件，v2c Trap/Inform 用 `sysUpTime.0` + `snmpTrapOID.0` 两个 VarBind 描述事件（见 6.7 节）。

---

## 9. 传输、错误与实现中的坑

### 9.1 传输层约定

| 项目 | 约定 |
|---|---|
| 协议 | UDP 为主（每报文自包含，无连接、无分片重组保证） |
| 端口 | Agent 监听 161；Trap/Inform 目的端口 162；Manager 响应源端口通常是随机临时端口 |
| 报文大小 | v1 实现可以只接受 484 字节（RFC 1157），建议支持更大；v2c 由 transport mapping 定义上限。实践中常把上限压在 MTU 以内（以太网约 1472 字节 UDP 载荷）以避免 IP 分片 |
| 响应源地址 | v1 要求响应从「原请求发往的那个地址和端口」发出；v2c 放宽为 Agent 的任一合法地址，但大多数实现仍按原路返回 |
| 认证 | v1/v2c 仅比对 community 字符串（明文随包传输），没有加密、没有完整性校验、没有防重放 |

**丢弃策略**：SnmpWrap 静默丢弃版本或 community 不匹配、BER 解析失败及角色不支持的 PDU。完整解码且通过校验的请求如在处理阶段失败，按操作返回规定的错误或异常值，例如 Set 的 `wrongType`，或没有更具体映射时的 `genErr`。Manager 丢弃坏响应后在原期限内继续等待。

**请求关联**：Manager 收到 Response 时，至少要核对 `request-id`，严格实现还会核对源 IP/端口和 community。UDP 可能乱序、重复、丢包，不能用「先发后收」的顺序假设。

### 9.2 错误状态码

`error-index` 从 **1** 开始计数（第 1 个 VarBind 是 1），0 表示「不指向任何 VarBind」。

v1（6 个，RFC 1157）：

| 值 | 名称 | 含义 |
|---|---|---|
| 0 | `noError` | 成功 |
| 1 | `tooBig` | 响应报文超过本地/对端大小限制 |
| 2 | `noSuchName` | 对象不存在、不可访问，或实例不存在；也用于 Set 的对象不存在/只读 |
| 3 | `badValue` | Set 的值类型、长度或范围不合法 |
| 4 | `readOnly` | ASN.1 保留的兼容值；本 SDK 的 v1 Agent 对只读对象回 `noSuchName` |
| 5 | `genErr` | 其他错误 |

v2c（19 个，RFC 1905，前 6 个与 v1 兼容）：

| 值 | 名称 | 含义 |
|---|---|---|
| 0..5 | 同 v1 | `noError`, `tooBig`, `noSuchName`(代理兼容), `badValue`(兼容), `readOnly`(兼容), `genErr` |
| 6 | `noAccess` | 访问被拒绝（MIB 视图不允许） |
| 7 | `wrongType` | Set 值的 ASN.1 类型不符 |
| 8 | `wrongLength` | Set 值长度不符 |
| 9 | `wrongEncoding` | Set 值的 ASN.1 编码不符 |
| 10 | `wrongValue` | Set 值不在允许的取值范围/枚举内 |
| 11 | `noCreation` | 该对象不存在且永远无法创建 |
| 12 | `inconsistentValue` | 值在当前状态下不可接受（如时间戳必须递增） |
| 13 | `resourceUnavailable` | 分配资源失败 |
| 14 | `commitFailed` | 第二阶段写入失败（需回滚） |
| 15 | `undoFailed` | 回滚也失败 |
| 16 | `authorizationError` | 认证/授权失败 |
| 17 | `notWritable` | 对象不可写或不可创建 |
| 18 | `inconsistentName` | 该实例当前不允许创建 |

### 9.3 容易踩的坑清单

1. **标量实例 OID 要加 `.0`**：请求 `sysDescr`（`...1.1`）而不是 `sysDescr.0`，v1 会回 `noSuchName`，v2c 会回 `noSuchInstance`。
2. **OID 排序是数值序，不是字符串序**：`...2.10` < `...2.9` 是错的，正确是 `...2.9` < `...2.10`。
3. **同一个 BER Tag 可以对应多个 SMI 类型**：`0x02` 可能是 `INTEGER` 也可能是 `Integer32`；`0x42` 可能是 `Gauge32` 也可能是 `Unsigned32`。解码只能还原到 BER 类型，语义类型需要 MIB。
4. **PDU `[2]` 在 v1 叫 GetResponse，在 v2c 叫 Response**，Tag 相同、结构相同，只是命名差异。
5. **`[4]` 在 v2c 已弃用**：v2c 的 Trap 是 `[7]`，不要按 v1 Trap 的字段布局去解 `0xA7`。
6. **GetBulk 的 `non-repeaters` / `max-repetitions` 在 v2c 负数按 0 处理**（RFC 1905 §4.2.3）。
7. **VarBind 的 `name` 不是对象 OID 就是实例 OID**：请求里可以放列对象 OID（不带索引，用于 GetNext/GetBulk 起点），正常响应/通知里的 name 通常是完整实例 OID。
8. **v2c 读失败不一定体现在 error-status**：必须逐项检查 VarBind value 的 `80 00` / `81 00` / `82 00`。
9. **BER 长度有长格式**：不能假设长度永远只有 1 字节，`0x81`、`0x82` 必须处理；但也要对超长/越界长度做防护，避免恶意报文导致越界读。
10. **INTEGER 是有符号最短补码编码**：`0x80` 开头的正整数前要补 `0x00`，否则解出来是负数。
11. **TimeTicks 单位是 1/100 秒**，且 32 位会回绕（约 497 天），做差值要按无符号模 2³² 计算。
12. **community 不是密码学意义上的凭证**：v1/v2c 报文明文可见，抓包即可获得，也容易被伪造。

---

## 10. 表索引与实例 OID 的构造

第 3.1 节说过：表行的实例 OID = 「列对象 OID」 + 「INDEX 字段编码后的若干子标识符」。写 Agent 时这一步最容易出错，因为规则不止「整数拼接」一种。RFC 2578 §7.7 规定了 6 种 INDEX 类型的编码：

| INDEX 字段 SYNTAX | 编码成几个子标识符 | 例子 |
|---|---|---|
| 整数类（`INTEGER` / `Integer32` / `InterfaceIndex` 等） | **1 个**，取非负整数值；负整数不能做索引 | `ifIndex = 3` → `3` |
| 定长 `OCTET STRING`（如 `MacAddress = SIZE(6)`） | **n 个**（n = 长度），每个字节一个子标识符 | `00 10 01 23 45 67` → `0.16.1.35.69.103` |
| 变长 `OCTET STRING`，**不带** `IMPLIED` | **n+1 个**：先写长度 n，再逐字节写 | `"eth0"` → `4.101.116.104.48` |
| 变长 `OCTET STRING`，**带** `IMPLIED`（只能用于最后一个 INDEX） | **n 个**，不带长度前缀 | `"eth0"` → `101.116.104.48` |
| `OBJECT IDENTIFIER`，不带 `IMPLIED` | **n+1 个**：先写子标识符个数 n，再逐个复制 | `1.3.6.1` → `3.1.3.6.1` |
| `OBJECT IDENTIFIER`，带 `IMPLIED` | **n 个**，直接复制 | `1.3.6.1` → `1.3.6.1` |
| `IpAddress` | **4 个**，即 `a.b.c.d` | `10.0.0.1` → `10.0.0.1` |
| `BITS` | 按变长字符串处理（见下） | — |

几个要点：

- **标量 `.0` 本质上是特例**：定义为 `{ system 1 }` 的对象，实例后缀固定为 `0`；而列对象的后缀是行索引。
- **多列 INDEX 按顺序拼接**：例如 `INDEX { ifIndex, ipNetToMediaNetAddress }`，实例后缀 = `ifIndex` 的 1 个子标识符 + `IpAddress` 的 4 个子标识符，共 5 个。
- **`IMPLIED` 只能出现在 INDEX 的最后一个字段**，且不能用于可能为空的变长字符串（否则无法区分行边界）。
- **Counter32 / Counter64 不允许作为 INDEX**（其值语义上会回绕，无法稳定标识行）。
- **整数型索引推荐从 1 开始**，避免 0。
- **BITS 的线上编码**：按 OCTET STRING 传输，命名位从 0 开始，依次放进第 1 字节的**最高位（bit 8）到最低位（bit 1）**，再延续到后续字节；最后字节剩余位发送时置 0、接收时忽略。例如 `SYNTAX BITS { read(0), write(1), admin(8) }` 中 `read + admin` 置位 → 字节 `80 80`，编码为 `04 02 80 80`。
- **解析实例 OID 时必须知道 MIB**：看到 `1.3.6.1.2.1.2.2.1.2.3.10.0.0.1`，只有知道列对象定义在 `{ ifEntry 2 }`、且 `INDEX { ifIndex, ipNetToMediaNetAddress }` 这样的规则，才能把后缀 `3.10.0.0.1` 拆回有意义的索引值。纯 OID 层只能把它当一串整数。

---

## 11. 其余 PDU 的完整包体（逐字节）

第 6.6～6.8 节给出了 GetRequest、GetResponse、v1 Trap、v2c Trap、GetBulk 的字节。下面把剩下几种常见 PDU 的完整 UDP 载荷也列出来，方便写解码器时逐一对照。所有例子 community 均为 `"public"`（v1 时 `version = 0`，v2c 时 `version = 1`）。

### 11.1 GetNextRequest（v2c）

读取 `ifDescr` 列的第一个实例。`ifDescr = 1.3.6.1.2.1.2.2.1.2`，列对象本身不带索引，值位置填 NULL：

```
30 27
   02 01 01
   04 06 70 75 62 6C 69 63
   A1 1A                            GetNextRequest-PDU [1]
      02 01 02                      request-id = 2
      02 01 00                      error-status = 0
      02 01 00                      error-index = 0
      30 0F
         30 0D
            06 09 2B 06 01 02 01 02 02 01 02
            05 00
```

### 11.2 SetRequest 与其 Response（v2c）

把 `sysName.0` 写成 `"router-1"`（8 字节 ASCII）：

```
30 2E
   02 01 01
   04 06 70 75 62 6C 69 63
   A3 21                            SetRequest-PDU [3]
      02 01 03                      request-id = 3
      02 01 00
      02 01 00
      30 16
         30 14
            06 08 2B 06 01 02 01 01 05 00      sysName.0
            04 08 72 6F 75 74 65 72 2D 31      "router-1"
```

成功响应是 `A2`（Response），其余字段**原样回显**：

```
30 2E 02 01 01 04 06 70 75 62 6C 69 63
A2 21
   02 01 03 02 01 00 02 01 00
   30 16 30 14
      06 08 2B 06 01 02 01 01 05 00
      04 08 72 6F 75 74 65 72 2D 31
```

**Set 失败的响应同样回显请求里的 VarBindList**（含新值），只把 `error-status` 和 `error-index` 改掉。例如 v1 下请求一个不存在的 OID，回 `noSuchName(2)`、`error-index = 1`：

```
30 26 02 01 00 04 06 70 75 62 6C 69 63
A2 19
   02 01 04                         request-id = 4
   02 01 02                         error-status = noSuchName(2)
   02 01 01                         error-index = 1
   30 0E 30 0C
      06 08 2B 06 01 02 01 01 01 00
      05 00                         ← 请求里那个 NULL 被原样回显
```

### 11.3 GetBulk 的响应（v2c）

对应 6.8 节的请求（`non-repeaters = 1`，`max-repetitions = 2`，两个重复列 `ifDescr`/`ifMtu`）。假设设备有 eth0（MTU 1500）和 eth1（MTU 1500），响应按「先非重复，再第 1 轮的 R 列、第 2 轮的 R 列」排列，共 `1 + 2×2 = 5` 个 VarBind：

```
30 78
   02 01 01
   04 06 70 75 62 6C 69 63
   A2 6B                            Response [2]（GetBulk 的响应也是 A2）
      02 04 11 22 33 44             request-id 回显
      02 01 00                      error-status = noError
      02 01 00                      error-index = 0
      30 5D                         VarBindList，5 项
         30 0F 06 08 2B 06 01 02 01 01 03 00 02 03 01 E2 44
              └─ sysUpTime.0 = 123460                          [非重复]
         30 12 06 0A 2B 06 01 02 01 02 02 01 02 01 04 04 65 74 68 30
              └─ ifDescr.1 = "eth0"                            [轮次 1]
         30 10 06 0A 2B 06 01 02 01 02 02 01 04 01 02 02 05 DC
              └─ ifMtu.1 = 1500                                [轮次 1]
         30 12 06 0A 2B 06 01 02 01 02 02 01 02 02 04 04 65 74 68 31
              └─ ifDescr.2 = "eth1"                            [轮次 2]
         30 10 06 0A 2B 06 01 02 01 02 02 01 04 02 02 02 05 DC
              └─ ifMtu.2 = 1500                                [轮次 2]
```

注意 `ifMtu.1` 的子标识符 `1` 拼在列 OID `...2.2.1.4` 之后；完整的第 3 项 name 是 `06 0A 2B 06 01 02 01 02 02 01 04 01`。

### 11.4 InformRequest 与其 Response（v2c）

Manager A 向 Manager B 通报 `linkDown`（`1.3.6.1.6.3.1.1.5.4`），前两个 VarBind 与 v2c Trap 要求一致：

```
30 41
   02 01 01
   04 06 70 75 62 6C 69 63
   A6 34                            InformRequest-PDU [6]
      02 01 09                      request-id = 9
      02 01 00
      02 01 00
      30 29
         30 0E 06 08 2B 06 01 02 01 01 03 00 02 02 02 58   sysUpTime.0 = 600
         30 17 06 0A 2B 06 01 06 03 01 01 04 01 00
               06 09 2B 06 01 06 03 01 01 05 04             snmpTrapOID.0 = linkDown
```

接收方 B 必须回一个 `A2` Response，回显 `request-id = 9` 和相同的 VarBindList（这是 Inform 与 Trap 的唯一协议层差别：Inform 有确认）。

### 11.5 解码路径速查

拿到任意 UDP 数据报后，解码顺序建议固定为：

```
1. 外层必须是 0x30 (SEQUENCE)，长度恰好消耗完整个数据报（多余字节 → 丢弃）
2. 第 1 项 version：0=v1, 1=v2c, 3=v3；其他 → 丢弃
3. 第 2 项 community：OCTET STRING，按本地配置比对
4. 第 3 项 Tag 决定 PDU：
     0xA0..0xA3, 0xA5, 0xA6, 0xA7 → 解析 PDU / BulkPDU 公共头
     0xA4                         → 解析 v1 Trap 的 6 个专有字段
     其余（含 0xA8）               → 不支持，丢弃
5. 解析 VarBindList：每项 0x30，name 必须 0x06，value 看 Tag 决定 SMI 类型
     0x80/0x81/0x82               → v2c 异常标记（仅响应/通知中合法）
6. 按 version + PDU 类型把结果交给上层
```

---

## 12. SNMPv3 报文概览

虽然第一个里程碑是 v1/v2c，但设计扩展缝时需要知道 v3 到底改了什么。v3 **没有改动 PDU 本身**——第 6 节的所有 PDU（包括 `0xA0`..`0xA7`）在 v3 中完全复用，只换了外层 Message 信封（RFC 3412）：

```asn1
SNMPv3Message ::= SEQUENCE {
    msgVersion            INTEGER,              -- = 3
    msgGlobalData         HeaderData,           -- SEQUENCE
    msgSecurityParameters OCTET STRING,         -- 安全模型相关，被当作不透明字节串
    msgData               ScopedPduData         -- CHOICE
}

HeaderData ::= SEQUENCE {
    msgID            INTEGER,         -- 请求关联（替代 v1/v2c 的传输层关联）
    msgMaxSize       INTEGER,         -- 484..2^31-1，报文大小上限
    msgFlags         OCTET STRING (SIZE(1)),
    msgSecurityModel INTEGER          -- 3 = USM
}

ScopedPduData ::= CHOICE {
    plaintext    ScopedPDU,      -- 明文（noAuthNoPriv / authNoPriv）
    encryptedPDU OCTET STRING    -- 密文（authPriv，整个 ScopedPDU 被加密）
}

ScopedPDU ::= SEQUENCE {
    contextEngineID  OCTET STRING,
    contextName      OCTET STRING,
    data             ANY          -- 这里放第 6 节的 PDU
}
```

`msgFlags` 的三个低位：

| bit | 名称 | 含义 |
|---|---|---|
| bit 0 | `authFlag` | 1 = 做了认证（HMAC-MD5/SHA） |
| bit 1 | `privFlag` | 1 = 做了加密（DES/AES）；置 1 时 authFlag 必须也为 1 |
| bit 2 | `reportableFlag` | 1 = 出错时允许回 Report-PDU（`0xA8`） |

三点对 API 设计有意义：

1. **PDU 层可以完全复用**：v3 的 `GetRequest`/`Response` 等与 v2c 字节结构一致，只是外面多了 `HeaderData` + `msgSecurityParameters` + `ScopedPDU` 三层封装。
2. **报文头第 1 个字段仍是 version**，所以解码器只看第一个 INTEGER 就能分流 v1/v2c/v3。
3. **安全模型是插件化的**：`msgSecurityModel = 3` 表示 USM（RFC 3414），`msgSecurityParameters` 对通用解码器只是 OCTET STRING；这为将来把 v3 做成 opt-in 模块留了自然的接缝。

---

## 13. 调试与互通验证

协议开发几乎一定会用 `net-snmp` 这套参考工具做交叉验证。它在 Windows 上可通过安装包装，常用命令如下（假设目标 Agent 在 `127.0.0.1:161`，community 为 `public`）：

```bash
# 精确读取 sysDescr.0（v2c）
snmpget -v2c -c public 127.0.0.1:161 1.3.6.1.2.1.1.1.0

# 读取时显示原始十六进制报文——调试 BER 最有用
snmpget -v2c -c public -On -OX 127.0.0.1:161 1.3.6.1.2.1.1.1.0

# 遍历 interfaces 表（v2c 默认用 GetBulk）
snmpwalk -v2c -c public 127.0.0.1:161 1.3.6.1.2.1.2.2

# 强制用 v1（GetNext）遍历，对比两种遍历行为
snmpwalk -v1 -c public 127.0.0.1:161 1.3.6.1.2.1.2.2

# 写入（需 Agent 允许写）
snmpset -v2c -c private 127.0.0.1:161 1.3.6.1.2.1.1.5.0 s "router-1"

# 抓 Trap：后台监听 162 端口
snmptrapd -On -f -Lo

# 发一条测试 Trap（对端 snmptrapd 应能收到）
snmptrap -v2c -c public 127.0.0.1:162 "" 1.3.6.1.6.3.1.1.5.1 \
    1.3.6.1.2.1.1.3.0 t 12345
```

实用的 `-O` 输出控制选项：

| 选项 | 作用 |
|---|---|
| `-On` | 只输出数字 OID，不查 MIB（没有 MIB 文件时必加） |
| `-OX` | 以十六进制打印原始报文字节 |
| `-Os` | 只打印 OID 最后一段短名 |
| `-O v` | 打印变量类型（如 `STRING:`、`Counter32:`） |
| `-m ''` / `-M ''` | 禁用本地 MIB 查找，避免找不到 MIB 的告警噪声 |

排查顺序建议：

1. 先确认 UDP 通不通（防火墙、端口、bind 地址，尤其是 Windows 上绑定 `127.0.0.1` 与 `0.0.0.0` 的差别）；
2. 用 `-OX` 抓一份真实设备的 hex，和本文 6.6/6.7 节的字节逐段比对；
3. 单独测 `snmpget -v1` 和 `snmpget -v2c`：两者都能通，说明 Message/PDU 基本正确；只有 v2c 通不了，重点查 `version`、VarBind 异常标签和 GetBulk；
4. 用 `snmpwalk` 验证字典序与子树边界判定；
5. 用 `snmptrapd` 验证 Trap，注意 v1 Trap 和 v2c Trap 的端口与结构差异。

---

## 14. 术语对照与 RFC 索引

### 中英文与本项目词汇表对照

| 中文 | 英文 | 说明 |
|---|---|---|
| 管理站 / 管理者 | Manager | 发起请求、接收通知的一方（不要用 Client / Poller） |
| 代理 | Agent | 持有被管理对象、响应请求的一方（不要用 Server / Device） |
| 被管理对象 | Managed Object | 由 OID 标识的数据定义（不要用 Metric / Variable） |
| 对象标识符 | OID (OBJECT IDENTIFIER) | 层级数字地址（不要用 Key / Path） |
| 变量绑定 | VarBind | PDU 中的 `(OID, value)` 对（不要用 Binding / Entry） |
| 共同体 | Community | v1/v2c 的明文认证串（不要用 Password / Token） |
| 管理信息库 | MIB | 对象定义库（不要用 Schema / Model） |
| 遍历 | Walk | 按字典序反复 GetNext/GetBulk 走完子树 |
| 陷阱 | Trap | Agent 主动发出的无确认通知 |
| 通知接收端 | Notification Receiver | Manager 侧接收并分发 Trap 的端点 |

### 一手规范

| RFC | 内容 |
|---|---|
| RFC 1155 | SMIv1：数据类型、ObjectSyntax、实例命名规则 |
| RFC 1157 | SNMPv1：Message / PDU / VarBind 定义与协议过程 |
| RFC 1901 | SNMPv2c：community 框架，`version(1)` 的由来 |
| RFC 1902 / 1905 | SMIv2 语法 / SNMPv2 协议操作、BulkPDU、19 个错误码、VarBind 异常 |
| RFC 2578 / 2579 / 2580 | SMIv2 的模块定义、文本约定、一致性声明 |
| RFC 2576 | v1/v2c/v3 共存与错误码映射 |
| RFC 3411 / 3412 / 3414 | SNMP 架构 / v3 报文处理与 ScopedPDU / USM 安全模型 |
| RFC 3416 / 3418 | v2c 协议操作（RFC 1905 的正式版）与 SNMPv2-MIB（`snmpTrapOID` 等） |

读规范时建议直接从 `rfc-editor.org/rfc/<编号>.txt` 取原文；上面提到的所有 ASN.1 定义和字节示例都以这些文档为准。

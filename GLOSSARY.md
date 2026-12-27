# SNMP SDK

A C++17 implementation of the Simple Network Management Protocol, providing both the manager and agent roles.

## Language

**Manager**:
The SNMP entity that initiates requests to read or modify managed objects on agents and receives unsolicited notifications from them.
_Avoid_: Client, Poller, Collector

**Agent**:
The SNMP entity that owns managed objects, answers manager requests, and emits notifications.
_Avoid_: Server, Device, Subagent

**Managed Object**:
A network-management datum identified by an OID, exposed by an agent and readable or writable through SNMP.
_Avoid_: Metric, Variable, Attribute

**OID**:
An OBJECT IDENTIFIER: the hierarchical numeric address of a managed object or a subtree of managed objects.
_Avoid_: Key, Path, Address

**VarBind**:
A single (OID, value) pair carried inside an SNMP protocol data unit.
_Avoid_: Binding, Tuple, Entry

**Community**:
The shared string used by SNMPv1 and SNMPv2c to authenticate a manager to an agent.
_Avoid_: Password, Token, Secret

**MIB**:
A Management Information Base: the structured definition that maps OIDs to names, types, and access rules for managed objects.
_Avoid_: Schema, Catalog, Model

**Walk**:
The repeated traversal of a subtree in lexicographic OID order using GetNext or GetBulk requests until the subtree ends.
_Avoid_: Scan, Dump, Poll

**Trap**:
An unsolicited notification sent by an agent to a manager to report an event.
_Avoid_: Alert, Event, Notification

**Notification Receiver**:
The manager-side endpoint that listens for traps and dispatches them to user handlers.
_Avoid_: Trap Sink, Listener

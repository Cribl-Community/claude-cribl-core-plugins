# Cribl Protocol Source Context

NetFlow v9 and SNMP terminology for customers using these protocol-specific sources.

Based on Cribl Stream/Edge behavior as of version 4.x (validated May 2026).

---

## 1. NetFlow v9

### Value Types
`FieldValueType` enum:

| Value | Type | Meaning |
|---|---|---|
| 1 | UINT | Unsigned integer |
| 2 | IPV4 | IPv4 address |
| 3 | IPV6 | IPv6 address |
| 4 | MAC | MAC address |
| 5 | STRING | String |

### Key Field Types (`FieldType` enum)

Common NetFlow v9 fields used in Cribl expressions and routing:

| Field | Description | Gotcha |
|---|---|---|
| `IN_BYTES` | Incoming bytes counter | Counter wraps at 2^32; use 64-bit variant for high-volume |
| `IN_PKTS` | Incoming packets counter | Counter wraps at 2^32 |
| `PROTOCOL` | IP protocol number (TCP=6, UDP=17, ICMP=1) | Standardized by IANA |
| `L4_SRC_PORT` | Layer 4 source port | Port 0 reserved; ephemeral ports 49152–65535 vary by OS |
| `L4_DST_PORT` | Layer 4 destination port | Same as above |
| `IPV4_SRC_ADDR` | IPv4 source address | |
| `IPV4_DST_ADDR` | IPv4 destination address | |
| `IPV6_SRC_ADDR` | IPv6 source address | Compression varies; normalize for matching |
| `IPV6_DST_ADDR` | IPv6 destination address | |
| `SRC_TOS` | Type of Service byte | Standardized by RFC 2474 |
| `FLOW_START_SYS_UPTIME` | Flow start (ms relative to system uptime) | Wraps at 2^32 ms (~49 days) |

`[GOTCHA]` NetFlow template changes require re-parsing. Record structure is template-dependent;
if templates change mid-stream, previously-cached templates produce incorrect field mapping.
`[GOTCHA]` Field IDs are standardized by IANA for v9. Custom/enterprise-specific IDs (>32767)
are not portable across devices.

### Data Structures

- `Field` — Describes a NetFlow field: `{id, name, label, length, valueType, description}`
- `DataRecord` — Container for NetFlow data records with field values

---

## 2. SNMP

### PDU Types
`PduType` enum:

| Value | PDU | Description |
|---|---|---|
| 160 | GetRequest | Retrieve one or more OID values |
| 161 | GetNextRequest | Retrieve next OID in MIB tree |
| 162 | GetResponse | Response to GET/GETNEXT |
| 163 | SetRequest | Set OID value (requires write permissions) |
| 164 | Trap (v1) | Unsolicited notification; no response expected |
| 165 | GetBulkRequest | Bulk retrieval; requires `maxRepetitions` |
| 166 | InformRequest | Acknowledged notification; unacked informs may retry |
| 167 | TrapV2 (v2c/v3) | v2 trap; includes `sysUpTime` and `snmpTrapOID` |
| 168 | Report | Engine discovery response |

`[GOTCHA]` GetBulkRequest requires `maxRepetitions` — excessive values cause performance issues.
`[GOTCHA]` TrapV2 format differs from v1 Trap — do not parse them the same way.

### SNMP v1 Trap Types
`TrapType` enum:

| Value | Type | Description |
|---|---|---|
| 0 | ColdStart | Device reboot; may cause data loss |
| 1 | WarmStart | Software restart; config may be preserved |
| 2 | LinkDown | Interface down; check `ifIndex` |
| 3 | LinkUp | Interface recovery |
| 4 | AuthenticationFailure | Security/misconfiguration signal |
| 5 | EgpNeighborLoss | Routing issue |
| 6 | EnterpriseSpecific | Vendor-specific; requires vendor docs |

`[GOTCHA]` Enterprise-specific traps (type 6) require vendor documentation for interpretation.
No standard meaning — must be correlated against vendor MIB.

### Error Status
`ErrorStatus` enum — RFC 1905 standardized codes:

| Value | Status | Meaning |
|---|---|---|
| 0 | NoError | Success |
| 1 | TooBig | Response exceeds max PDU size |
| 2 | NoSuchName | OID doesn't exist |
| 3 | BadValue | Invalid value type/range |
| 4 | ReadOnly | Attempt to set read-only OID |
| 5 | GeneralError | Unspecified error |
| 6–18 | Various | See RFC 1905 for full mapping |

Always check `errorStatus` in GetResponse before using returned values.

---
Last updated: May 2026 | Cribl version: 4.x

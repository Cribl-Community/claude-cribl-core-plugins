# Cribl Pipeline Context

Expression engine, C.* functions, lookup system, event breakers, capture levels.

Based on Cribl Stream/Edge behavior as of version 4.x (validated May 2026).

---

## 1. C.* Expression Context Namespace

The `C` object is the public expression context available to all Cribl pipeline functions.
Public exports (the definitive list):

```
C.Mask        C.Encode      C.Decode      C.Time        C.Text
C.Crypto      C.Net         C.Secret      C.Misc        C.expr
C.Lookup      C.LookupIgnoreCase  C.LookupCIDR  C.LookupRegex
C.os          C.kusto       C.env         C.util        C.version
C.WorkerGroupId  C.logStreamEnv
```

`[GOTCHA]` `C.Regex`, `C.Kv`, `C.Xml`, `C.Json`, `C.Csv` do **NOT** exist as separate
C namespaces. XML/YAML/Plist parsing is in `C.Text`; no separate C.Json or C.Kv.
`[GOTCHA]` `C.Text.replace` and `C.Text.split` do NOT exist. These are standard JavaScript
string methods, not C.Text methods.

---

## 2. C.Mask — Data Masking Functions

| Function | Description | Gotcha |
|---|---|---|
| `C.Mask.md5(val)` | MD5 hash (one-way) | Cryptographically weak — use for obfuscation only |
| `C.Mask.sha256(val)` | SHA256 hash (one-way) | Deterministic: same input always → same hash |
| `C.Mask.crc32(val)` | CRC32 checksum mask | Not cryptographically secure; collisions possible |
| `C.Mask.CC(val, showLast)` | Mask credit card numbers (PCI) | Only masks Luhn-valid cards; invalid formats pass through |
| `C.Mask.isCC(val)` | Boolean: is valid credit card? | Returns false for non-numeric strings |
| `C.Mask.IMEI(val)` | Mask IMEI device IDs | Validates checksum; invalid IMEIs not masked |
| `C.Mask.isIMEI(val)` | Boolean: is valid IMEI? | Validates length + checksum; regional variants may fail |

---

## 3. C.Encode / C.Decode — Encoding Functions

| Function | Description | Gotcha |
|---|---|---|
| `C.Encode.uri(val)` | URI component encoding (RFC 3986) | Encodes reserved chars; double-encoding if applied twice |
| `C.Encode.base64(val)` | Base64 encode | No padding validation |
| `C.Decode.uri(val)` | URI component decoding | |
| `C.Decode.base64(val)` | Base64 decode | Malformed base64 may decode incorrectly |

---

## 4. C.Time — Time Functions

| Function | Description | Gotcha |
|---|---|---|
| `C.Time.strftime(ts, fmt, tz?)` | Format Unix timestamp using strftime format | Timezone-aware; defaults to UTC if TZ not specified |
| `C.Time.s3TimePartition(ts)` | Generate S3 partition path (YYYY/MM/DD/HH) | Assumes UTC; local-time partitions need manual offset |

---

## 5. C.Text — Text/Parsing Functions

Available methods:

| Function | Description |
|---|---|
| `C.Text.parseXml(xml, keepAttr?, keepMetadata?, nonValues?)` | Parse XML string to object |
| `C.Text.parseYaml(yaml)` | Parse YAML string to object |
| `C.Text.parsePlist(xml, nonValues?)` | Parse Apple plist XML to object |
| `C.Text.hashCode(val)` | Fast (non-crypto) hash code for a string or Buffer |
| `C.Text.isUTF8(bytes)` | Check if Buffer is valid UTF-8 |
| `C.Text.isASCII(bytes)` | Check if Buffer/string is ASCII |
| `C.Text.entropy(bytes)` | Shannon entropy of a Buffer/string |

---

## 6. C.Lookup — Inline Lookup Functions

These are **expression-context lookup functions** (different from the Lookup configuration system):

| Function | Description |
|---|---|
| `C.Lookup(file, inFields, outFields)` | Exact-match inline lookup |
| `C.LookupIgnoreCase(file, inFields, outFields)` | Case-insensitive exact match |
| `C.LookupCIDR(file, inFields, outFields)` | CIDR IP range lookup |
| `C.LookupRegex(file, inFields, outFields)` | Regex-based lookup |

---

## 7. Expression Engine Behavior

Expressions run in a sandboxed environment with limited globals. Key behavioral notes:

- **Loop iteration limit**: Expressions have a default loop iteration cap (in the
  thousands). Exceeding it silently short-circuits — no error is thrown.
- **Available globals**: Standard JS built-ins (JSON, Math, String, Array, etc.) plus
  the `C` namespace are available. Not all JS globals are exposed.
- **Event access**: The current event object is accessible within expressions.

`[GOTCHA]` Loop iteration limit silently short-circuits when exceeded — no error thrown. If
an expression's loop stops unexpectedly, it likely hit the iteration cap.
`[GOTCHA]` `__proto__`, `constructor`, `prototype` are reserved words that cause compile-time
rejection. Using them in expressions produces a compile error, not a runtime error.

---

## 8. Lookup System (Configuration)

**Match Modes** (`MATCH_MODE`): `exact` | `cidr` | `regex`
**Match Types** (`MATCH_TYPE`): `first` | `specific` | `all`

| Type | Description |
|---|---|
| CSV Lookup | CSV-backed lookup; large files (>10 MB) load asynchronously |
| Database Lookup | SQLite-backed lookup; requires indexes for performance |
| CIDR Lookup | CIDR IP range lookup; optimized for fast prefix matching |
| Regex Lookup | Regex-based lookup; compilation errors silently skip patterns |
| Inline Lookup | In-memory inline lookup; not persisted; lost on reload |

Match mode performance (fastest to slowest): `exact` > `cidr` > `regex`

`[GOTCHA]` Large CSV files load asynchronously — synchronous access may see stale data during
the async load window.
`[GOTCHA]` Database Lookup requires indexes; missing indexes cause full table scans and
significant performance degradation at scale.
`[GOTCHA]` Inline Lookup is NOT persisted. Data is lost on any reload or restart.

---

## 9. Capture Levels

Four values (0–3, zero-indexed):

| Value | Description |
|---|---|
| 0 | Before pre-processing Pipeline |
| 1 | Before the Routes |
| 2 | Before post-processing Pipeline |
| 3 | Before the Destination |

`[GOTCHA]` Values are 0-indexed (0–3), not 1-indexed (1–4) as some documentation implies.
Level 0 captures the rawest form of events — before any pipeline processing has occurred.

---

## 10. Event Breakers

Event breakers segment raw byte streams into discrete events. Key types:

- `EventBreakerRule` — Single rule configuration
- `EventBreakerFactory` — Creates breakers from config
- `PartialBreakerMode` — How to handle partial/incomplete events at buffer boundaries

Breakers operate before the pipeline — they determine what constitutes a single event
before any Functions run on it.

---
Last updated: May 2026 | Cribl version: 4.x

# Cribl Context Reference

Behavioral descriptions of Cribl terminology for AI context injection. Format: **term** →
behavioral description → `[GOTCHA]` where misattribution is common.

Based on Cribl Stream/Edge behavior as of version 4.21.x (validated November 2026).

---

## 1. Product Lines

**Cribl Stream**
Aggregates data from many sources (push or pull), processes through Pipelines, routes to
Destinations. Designed for high-volume, multi-source centralization at terabytes/day per
Worker Group. Deployed as Leader + Worker Node(s) in distributed mode, or as a single
all-in-one instance. The primary "data mover" product in the Cribl suite.

**Cribl Edge**
Lightweight agent deployed on individual endpoints (Linux/Windows/macOS/containers).
Collects from the *local* filesystem, local APIs, or local system state only — it is NOT
a multi-source aggregator and cannot receive data pushed from remote hosts. Organizes
nodes into Fleets (not Worker Groups). Typically forwards to Stream or directly to a
destination. Shares Stream's pipeline/function processing model.
`[GOTCHA]` An Edge Node cannot aggregate data from multiple remote hosts. If a customer
wants to collect from many remote machines, they need Stream — not Edge.
`[GOTCHA]` "Fleet" is the Edge equivalent of "Worker Group." They are analogous but not
interchangeable terms.

**Cribl Search**
Query-in-place product using KQL (Kusto Query Language). Searches data where it lives —
S3, Cribl Lake, Elasticsearch, Snowflake, APIs — without moving it first. Has no
pipeline processing model. Compute units are Operators (on-demand, cloud-managed). Two
engine types: Lakehouse (cached storage for hot data) and Federated (queries external
sources on demand).
`[GOTCHA]` "Cribl Search" is a separate product. It is not the search bar inside Cribl
Stream's UI, and it is not a feature of Stream.
`[GOTCHA]` KQL is Kusto Query Language (Microsoft). It is not Splunk SPL.

**Cribl Lake**
Cloud-only (Cribl.Cloud) long-term storage for IT/security data. Receives data from
Stream (via the Cribl Lake Destination), stores gzip JSON or Parquet
(plus Splunk DDSS archives received from Splunk Cloud). Integrates with Search for in-place querying and with Stream for Collector-based
replay. No pipeline processing — Lake is pure storage.
`[GOTCHA]` Lake is storage only. Processing happens in Stream *before* data lands in Lake.
`[GOTCHA]` Lake is Cribl.Cloud-only. It is not deployable on-premises.

**Cribl Detect** (Preview)
Security threat detection platform. Evaluates data in real time via single-event
detections (in Search pipeline) and correlation detections (post-storage lakehouse).
MITRE ATT&CK mapped templates, Detection Lab (generates detections from CVEs), findings
management, alert suppression. Integrates with Stream/Edge/Search/Lake. Requires App
Platform access. Cloud-only.
`[GOTCHA]` Detect is a separate product from Stream alerting/notifications. Detect builds
security detections; Stream notifications alert on operational conditions.

**Cribl Insights**
Unified monitoring and analytics layer for Cribl deployments. Health tracking, data-rate
monitoring, drop monitoring, alert management with muting rules. Notification targets:
Email, AWS SNS, PagerDuty, Slack, Webhook. Separate from Stream's per-product Monitoring
pages. Cloud Enterprise only, 48h free retention. Has its own API reference and metrics set.
`[GOTCHA]` Insights monitors the Cribl deployment itself. It does not monitor customer
application data flowing through Stream.

**Cribl AI**
Embedded AI assistant and tools. Includes Billy chatbot (read-only — answers product
questions, inspects deployments, troubleshoots issues, generates KQL queries), Pipeline
Builder (AI-assisted pipeline creation), and custom AI providers (BYOAI: Bedrock,
Anthropic, Azure OpenAI, Gemini, LiteLLM, OpenAI-compatible). Respects RBAC. Cloud-only.
`[GOTCHA]` Cribl AI is read-only for inspection. It cannot make configuration changes
directly — use the MCP server for write operations.

**Cribl Guard**
Real-time sensitive-data detection in Stream pipelines. Uses regex, contextual anchors,
and a local Named Entity Recognition (NER) model running on Worker Nodes. Actions: mask,
redact, encrypt, delete, tag, quarantine-route. Available as a Pipeline Function or
per-destination "Protect" toggle. GDPR/HIPAA/PCI/CCPA compliance. Runs on all deployment
types.
`[GOTCHA]` Guard's NER model runs locally on Worker Nodes — it does not send data
externally. This is important for compliance-sensitive customers.

**Cribl Apps (App Platform)**
Framework for custom embedded web apps in the Cribl UI. Apps have isolated UI, backend
functions, key-value store, and access to Cribl APIs. Marketplace for Cribl-maintained
and community apps. Cloud-only.

---

## 2. Deployment Topology

**Distributed Mode (`distributed.mode` in cribl.yml)**
The single setting that drives all role assignments. Canonical values:
`single` | `master` | `worker` | `edge` | `managed-edge`
Everything about how a process behaves — what it spawns, what it connects to, what it
reads/writes — derives from this value.

**Managed vs. Unmanaged Modes**
A critical distinction in process behavior. Managed modes include: `worker`, `managed-edge`,
and other Leader-connected modes. Managed nodes receive their config from a Leader and
cannot write configs locally. This gate controls whether w0 is assigned LEADER role.

**Leader (Master Node)** (distMode: `master`)
The control-plane node in distributed Stream deployments. Runs the REST API and UI.
Does NOT spawn Worker Processes (WPs) and does NOT process events. Spawns Config Helper
(CH) child processes — one per Worker Group. Distributes configuration bundles to
Worker Nodes via RPC heartbeat channel.

**Worker Node** (distMode: `worker` — a managed mode)
A host running Cribl Stream in `worker` mode. Its API Process spawns multiple Worker
Processes (WPs). Connects back to the Leader via heartbeat to receive config bundles and
report metrics. Does not serve the UI. All event processing happens inside the WPs.
Because `worker` is a managed mode, all WPs — including w0 — receive `CRIBL_ROLE=WORKER`.

**Single-Node** (distMode: `single` or unset — an unmanaged mode)
A standalone deployment where one host runs the API Process and all WPs locally, with no
RPC to external nodes. Because `single` is unmanaged, w0 gets `CRIBL_ROLE=LEADER`
(config-write authority); w1+ get `CRIBL_ROLE=WORKER`. Used for standalone deployments
and PoCs.
`[GOTCHA]` "Single-node" is not a simplified Leader. A Leader in distributed mode has NO
WPs. A single-node instance has WPs but no remote workers.

**Worker Group**
A logical grouping of Worker Nodes sharing a configuration context managed by a Leader.
Has its own `conf/` directory on the Leader. Stream-specific; Edge uses Fleets instead.
Group types visible in UI: `stream` | `edge` | `search`.
Some additional system-managed group types exist but are not user-configurable.

**Fleet**
Edge-specific equivalent of a Worker Group. A logical grouping of Edge Nodes with shared
configuration. Supports nested Subfleets. Up to 250,000 nodes per Leader (v4.7+).

---

## 3. Process Roles (Within a Node)

**API Process (Main Process)**
The primary Node.js process on any Cribl host. Runs the REST API server (default port
9000). Spawns and manages child processes. Does NOT process events directly. Identified
by the absence of `CRIBL_WORKER_ID` in its environment. On a Worker Node, this process
manages the WP pool. On a Leader Node, it manages Config Helper processes and remote
Worker connections.
Architecture:
```
Leader:  [API Process] → manages remote worker connections + config helpers
Worker:  [API Process] → spawns and manages Worker Processes
```

**Worker Process (WP)**
A child process forked from the API Process via Node.js `cluster.fork()`. Each WP is an
independent V8 instance with its own event loop and memory heap. This is where all event
processing happens. Identified by env vars: `CRIBL_ROLE` (LEADER or WORKER),
`CRIBL_WORKER_ID` (0, 1, 2...), `CRIBL_WORKER_LABEL` (w0, w1, w2...). Worker count is
configured via `workers.count`, capped by available CPU cores, and subject to license limits.

**w0 (First Worker Process)**
The WP with `CRIBL_WORKER_ID=0`. Whether it receives `CRIBL_ROLE=LEADER` depends on
whether the mode is managed.
- **Unmanaged modes** (`single`, standalone `edge`): w0 gets `CRIBL_ROLE=LEADER` — can
  write config files locally.
- **Managed modes** (`worker`, `managed-edge`, and other Leader-connected modes): w0 gets
  `CRIBL_ROLE=WORKER` — read-only config access, same as w1+.
All WPs process events equally regardless of role. The LEADER role grants config-write
authority only.
`[GOTCHA]` w0 does NOT get LEADER role on a standard Worker Node (distMode: `worker`).
All WPs including w0 are WORKER-role in managed modes. Only single-node and standalone
edge instances give w0 LEADER role.

**Config Helper (CH)**
A child process spawned by the Leader's API Process. One CH per Worker Group.
Role: `CRIBL_ROLE=CONFIG_HELPER`. Validates and prepares configuration bundles for its
group. Not a data-processing process. Identified in logs by `CRIBL_ROLE=CONFIG_HELPER`
and `CRIBL_GROUP_ID=<group>` env vars.

**Captain** ⚠️ Opt-in capability
Captain only exists when Collector job HA is enabled **and** the
node is in a managed worker mode. Most deployments do not have this feature enabled.
When active, it is a Collector job HA mechanism: one Worker Node per Worker Group is
elected to run job dispatch and scheduling locally, removing the Leader from the
critical path for Collector source job orchestration.

Election behavior:
- Workers periodically probe the Leader health endpoint. A healthy Leader is
  unconditionally the captain.
- If the Leader becomes unreachable for several consecutive probes, workers fall back
  to peer election using a quorum-based vote (majority wins).
- On Leader recovery, the elected peer captain steps down automatically.

The `isCaptain` field is present in every worker heartbeat (always set, defaults to
`false` when Captain has not been initialized) but is only meaningful when the feature
is enabled.
`[GOTCHA]` Captain has nothing to do with PQ revival. It is specifically a Collector
job scheduling HA feature.
`[GOTCHA]` If you see `isCaptain: false` in all heartbeats, the feature is likely
disabled — this is the normal state for most deployments.

---

## 4. Data Flow

**Event**
The unit of data in Cribl. A key-value object. Always has `_raw` (original body) and
`_time` (epoch seconds). Internal control fields use `__` (double-underscore) prefix and
are NOT serialized to outputs. Signal events (`__signalEvent__`) carry no data — they are
control messages (timer, final, close, cancel, reset) used by
stateful functions to flush accumulated state.

**`_raw`**
The original event body before any pipeline processing. Type: string or object. Most
Cribl functions add/modify new fields rather than replacing `_raw`; `_raw` is preserved
unless explicitly removed. If `_raw` is missing at serialization, Cribl reconstructs it
from the event object excluding internal (`__*`) fields and certain standard metadata
fields (e.g., `index`, `host`, `source`, `sourcetype`, `_time`).
`[GOTCHA]` Stripping `_raw` has cost: Splunk-format outputs rely on it; Lake replay
relies on it.

**Internal Fields (`__double_underscore`)**
Not serialized to outputs. Key fields:

| Field | Meaning |
|---|---|
| `__final` | Event has completed all pipeline processing; no further functions will run |
| `__cloneCount` | How many times this event has been cloned |
| `__synthetic` | This event is a clone, not the original inbound event |
| `__signalEvent__` | Control signal type (timer / final / close / cancel / reset) |
| `__inputId` | ID of the Source that created this event |
| `__outputId` | ID of the Destination this event is bound for |
| `__bytes` | Size of the inbound event in bytes |
| `__outLen` | Size of the event after serialization |

**Metadata Fields (`cribl_*`)**
Serialized to outputs by default, but **strippable per-output** via the output's
`systemFields` configuration. Key fields set by the data plane:

| Field | Set by | Meaning |
|---|---|---|
| `cribl_pipe` | Pipeline processing | Pipeline ID(s) that processed this event. String for single pipeline; array when multiple. Suppressed if pipeline config has `suppressEventMarking: true`. Excluded from `_raw` reconstruction. |
| `cribl_route` | Route matching | Route ID(s) the event matched. String or array. Set to literal `'QuickConnect'` for events bypassing the route table. Not included in `_raw` reconstruction. Excluded from Cribl Lake output. |
| `cribl_host` | Output field-setter | Cribl host that processed the event |
| `cribl_input` | Output field-setter | Source ID (from `__inputId`) |
| `cribl_output` | Output field-setter | Destination ID (from `__outputId`) |
| `cribl_wp` | Output field-setter | Worker process label |
| `cribl_group` | Output field-setter | Worker group ID |

**Source**
The ingestion point for data. Two types: push-based (Syslog, TCP, Splunk HEC, WEF —
data arrives at the WP) and pull-based/Collector (S3, REST API, DB — WP initiates the
fetch). A Source feeds either the Route table (`sendToRoutes: true`, default) or a
QuickConnect's direct `connections` array (`sendToRoutes: false`).

**Route**
A stateless filter rule that matches events against a filter expression and directs
matching events to a Pipeline. Routes are evaluated top-to-bottom; first matching *final*
route wins. Non-final routes clone the event before forwarding, allowing the original to
continue matching subsequent routes. Routes do no event transformation themselves.
`[GOTCHA]` Route ≠ Pipeline. A Route selects which Pipeline to use; it does no processing.

**Pipeline**
An ordered sequence of Functions that transform events. Stateful — Functions can
accumulate state across events (aggregations, rollups). Marks processed events with
`cribl_pipe`. Output from a Pipeline goes to a Destination or back into another Route.
A Function setting `__final = true` terminates further processing for that event.

**Function**
The smallest processing unit within a Pipeline. Examples: Eval (field manipulation),
Regex Extract, Mask, Serialize, Aggregate, Lookup. Functions execute sequentially on each
event within the Pipeline.

**Pack**
A self-contained, shareable bundle of Cribl configuration: Sources, Routes, Pipelines,
Destinations, Lookups, and Functions grouped as a reusable unit. NOT a Pipeline itself —
it is a *container* that may hold many Pipelines and Routes. Packs can reference each
other via Routes. System packs are Cribl-built; user packs are custom.
`[GOTCHA]` Installing a Pack does not cause events to flow through it automatically. You
must create a Route that sends events into the Pack's pipeline(s).

**Destination**
The delivery point for processed events. Manages connection lifecycle, batching, retry,
and optionally PQ. Receives events from Pipeline output.

**QuickConnect**
A Source configuration with `sendToRoutes: false` and a `connections` array. It
**bypasses the routing table entirely** — events flow directly from the Source to the
specified Pipeline/Destination pairs in `connections`, without being evaluated against
any Route. This is not a simplified routing interface; it is a parallel path that
never enters the route table. Events processed via QuickConnect are tagged with
`cribl_route = 'QuickConnect'` as a metadata label (not a Route entry).
`[GOTCHA]` QuickConnect does NOT create a Route. It replaces routing with a direct
Source→Pipeline→Destination connection. The `cribl_route='QuickConnect'` value in logs
or events is a label, not evidence that a route named "QuickConnect" exists in config.

**Cloning vs. Routing**
*Cloning*: Creating an independent copy of an event. Increments `__cloneCount` on the
original; sets `__synthetic = true` on the clone. Used when a non-final Route matches —
the clone goes to the Route's Pipeline while the original continues down the Route table.
*Routing*: Selecting which Pipeline receives an event based on Route filter evaluation.
Routing uses cloning to send an event to multiple Pipelines without interference.

---

## 5. Reliability & Backpressure

**Backpressure**
The signal that a Destination cannot accept more events. Propagates upstream:
Destination → PQ wrapper → EventProcessor retry loop → input Source. Three output-level
response modes configured via `onBackpressure`:
- `block` *(default)*: Halt upstream processing. No data lost; throughput pauses.
- `drop`: Discard new events immediately. Throughput continues; data is lost.
- `queue`: Engage PQ (persistent queue). Events written to disk; drained on recovery.
Backpressure is flow control, not an error condition.

**PQ (Persistent Queue)**
A disk-backed queue inserted between Pipeline output and Destination. Lives at
`$CRIBL_HOME/state/queues` by default (configurable per-output via `pqPath`). Scoped
per-output — each Destination has its own PQ. Events written as slices to disk, drained
in FIFO order when Destination recovers. A cursor file tracks the last committed
position; PQ resumes from cursor after a WP restart.

**PQ Activation Modes (`pqMode`)**
- `error` *(default)*: PQ engages only when Destination is unavailable (disconnected).
  Normal path bypasses disk; PQ activates on failure, drains on recovery.
- `backpressure`: PQ engages after Destination has been backpressuring continuously for
  `pqMaxBackpressureSec` (default 30s). Allows transient slowness to self-resolve before
  engaging disk.
- `always`: All events written to disk first, then drained to Destination. Highest
  durability; highest latency. Events survive WP restart.

**PQ Configuration Keys**

| Key | Default | Meaning |
|---|---|---|
| `pqMode` | `error` | Activation mode (error / backpressure / always) |
| `pqMaxSize` | `5GB` | Max disk space per WP for this output's PQ |
| `pqMaxFileSize` | `1MB` | File slice roll size |
| `pqPath` | `$CRIBL_HOME/state/queues` | Disk location |
| `pqCompress` | `none` | Compression (none / gzip) |
| `pqOnBackpressure` | `block` | What to do when PQ itself is full (block / drop) |
| `pqStrictOrdering` | `true` | FIFO drain before allowing live events through |
| `pqMaxBufferSizeBytes` | (see docs) | In-memory buffer before disk write |
| `pqMaxBackpressureSec` | `30` | Seconds to wait before engaging PQ in backpressure mode |

**`pqOnBackpressure` vs `onBackpressure` — NOT the same**
- `onBackpressure`: Output-level. How to handle a *Destination* being slow or unavailable
  (block / drop / queue). Configured on the output itself.
- `pqOnBackpressure`: Queue-level. How to handle the *PQ disk queue itself* being full
  (block / drop). Only relevant when PQ is engaged.

**`pqStrictOrdering`**
When `true` (default): PQ events must fully drain before live events can reach the
Destination again — guarantees ordering at the cost of throughput during recovery.
When `false`: Live events can bypass PQ once Destination recovers while PQ drains in
parallel; improves throughput but relaxes ordering during the drain window.
`[GOTCHA]` `pqStrictOrdering=false` does not mean events are routinely out of order. The
ordering relaxation only applies during the transition period when PQ is draining and
simultaneous live events arrive.

**Backpressure Resolution (PQ behavior)**
PQ evaluates multiple conditions to decide when to signal backpressure upstream.
Backpressure engages when any of the following are true:
1. PQ is in a forced backpressure state (e.g., reading final file slice)
2. Queue size exceeds `pqMaxSize` — uses hysteresis to avoid flapping (stays engaged
   until queue drains well below the threshold)
3. Disk free space drops below minimum safe threshold
4. Storage backend is not reachable

`[GOTCHA]` Because of hysteresis, backpressure may not clear immediately after disk
space is freed. The queue must drain significantly below `pqMaxSize` first.

**PQ Commit Semantics**
Events are committed (safe to clean up from disk) via a cursor file update. For buffered
outputs (S3, Splunk with batching), commit fires on buffer flush. For non-buffered
outputs, periodic commit updates the cursor file. After commit, consumed slice files are
deleted from disk. On WP restart, PQ reads the cursor file and replays from that offset
forward.

**In-Memory Buffers (not PQ)**
Many outputs hold events in memory before batch-sending (S3 waits to fill a part, Splunk
HEC batches by count or time). These buffers are NOT persistent — contents are lost on
WP crash. Do not confuse output-level in-memory batching with PQ disk persistence.

---

## 6. Metrics & Operational Terms

**EPS (Events Per Second)**
The primary throughput metric. Measured at Source (`in_events/sec`) and Destination
(`out_events/sec`). Not equivalent to bytes/sec — a single event can be 1 byte or 1 MB.
Use `in_bytes` / `out_bytes` for data volume; use EPS for event count throughput.
Monitor both; a drop in EPS with stable bytes/sec indicates events are getting larger.

**Diag Bundle**
A compressed archive of a Cribl node's logs, configs, and metrics snapshot. Two distinct
types:
- **Leader bundle**: Leader node state including all Worker Group configs, routing,
  pipeline definitions, and deployment history.
- **Worker bundle**: Single Worker Node state — WP logs, metrics, local config as
  deployed. Does NOT contain the Leader's group configs or routing tables.
`[GOTCHA]` A Worker bundle alone is often insufficient for full RCA. The Leader bundle is
needed to understand the pipeline/routing configuration the workers are running.

**Heartbeat (HB)**
The periodic message sent from a Worker Node to its Leader. Two timing intervals:
- **Standard Stream workers**: every **10 seconds**
- **Edge nodes**: every **60 seconds** (6× slower)

Contains: worker status, config revision, metrics snapshot, lookup versions, WP death
counts, and `isCaptain` flag. The `isCaptain` field is always present but is only
meaningful when Collector job HA is enabled — otherwise always `false`.
The Leader uses HBs to detect disconnected workers, trigger config redeployment, and
aggregate metrics.
`[GOTCHA]` Edge nodes heartbeat every **60 seconds** — 6× slower than standard workers.
Any stale-detection logic that assumes 10s will produce false "worker down" alerts
for Edge nodes. Never apply the same timeout threshold to both worker types.

**`metrics.log`**
The structured metrics log written by each WP (not the API process). Contains per-source,
per-pipeline, per-destination throughput, error, and queue metrics at fixed intervals.
The primary artifact for quantitative performance analysis within a Worker bundle.
Distinct from `cribl.log` which carries operational log messages.

**`cribl.log`**
The operational log file for a Cribl process (WP or API process). Contains startup events,
config reloads, connection state changes, errors, and warnings. Each WP writes its own
`cribl.log` under its labeled directory (e.g., `log/worker/w0/cribl.log`).

---

## 7. Common Misattributions

| Confusion | Reality |
|---|---|
| "The Leader processes events" | Leaders do not process events. Only Worker Processes (WPs) process events. The Leader manages config, UI, and coordination only. |
| "Worker = Worker Process" | A Worker **Node** (host) contains multiple Worker **Processes** (WPs, one per core). These are different levels of the hierarchy. |
| "w0 always gets LEADER role" | w0 gets LEADER only in *unmanaged* modes (`single`, standalone `edge`). In managed modes (`worker`, `managed-edge`, etc.), w0 gets WORKER — same as all other WPs. |
| "Fleet = Worker Group" | Fleet is Edge-specific. Worker Group is Stream-specific. They are analogous but not interchangeable. |
| "Route processes events" | Routes are selectors only. They match events to Pipelines. Processing happens inside Pipelines. |
| "Pack = Pipeline" | A Pack is a container (Sources + Routes + Pipelines + Destinations). A Pipeline is a sequence of Functions inside a Pack. |
| "QuickConnect creates a Route" | QuickConnect bypasses the routing table entirely. It is a Source with `sendToRoutes=false` and a direct `connections[]` array. The `cribl_route='QuickConnect'` label in events is metadata, not a route table entry. |
| "Cribl Search searches Stream data" | Cribl Search is a separate product that queries data at rest (S3, Lake, APIs). It does not query live Stream events. |
| "PQ prevents all data loss" | PQ buffers to disk but the disk can fill. Events are lost when PQ is full and `pqOnBackpressure=drop`, or when the underlying disk fills. |
| "A Worker bundle contains everything" | Worker bundles contain that worker's runtime state only. The Leader bundle is needed for group config, routing, and pipeline definitions. |
| "Backpressure cleared, PQ should drain immediately" | PQ uses hysteresis — it must drain well below `pqMaxSize` before backpressure clears. |
| "pqOnBackpressure and onBackpressure are the same" | `onBackpressure` = what to do when the *Destination* is slow. `pqOnBackpressure` = what to do when the *PQ disk queue itself* is full. |
| "Captain coordinates PQ revival or general group ops" | Captain is a Collector job HA feature, an opt-in capability. It handles job dispatch and scheduling HA, not PQ. Most deployments won't have it active. |
| "isCaptain=false in HBs means something is wrong" | `isCaptain` defaults to false in all heartbeats when Collector job HA is not enabled. This is normal. |
| "Insights monitors customer data" | Insights monitors the Cribl deployment itself (health, throughput, errors), not the customer data flowing through it. |
| "Guard sends data to external AI" | Guard's NER model runs locally on Worker Nodes. No data leaves the pipeline for PII detection. |

---
Last updated: November 2026 | Cribl version: 4.21.x

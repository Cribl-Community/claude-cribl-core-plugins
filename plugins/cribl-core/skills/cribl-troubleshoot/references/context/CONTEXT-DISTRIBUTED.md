# Cribl Distributed Subsystem Context

Behavioral descriptions for the distributed runtime layer: job lifecycle, worker status,
connection data, sync intervals, and captain coordination.

Based on Cribl Stream/Edge behavior as of version 4.x (validated May 2026).

---

## 1. Job State Lifecycle

Nine states. Terminal states are those at numeric value 4 and above (cancelled onward).

| Value | State | Terminal? | Valid Transitions |
|---|---|---|---|
| 0 | **initializing** | No | → pending |
| 1 | **pending** | No | → running |
| 2 | **running** | No | → paused, cancelled, finished, failed |
| 3 | **paused** | No | → running, cancelled |
| 4 | **cancelled** | **Yes** | immutable |
| 5 | **finished** | **Yes** | immutable |
| 6 | **failed** | **Yes** | immutable |
| 7 | **orphaned** | **Yes** | immutable (worker disconnected mid-execution) |
| 8 | **unknown** | No | requires investigation |

`[GOTCHA]` Terminal check is `state >= 4` numerically. State **cancelled** (4) is the first terminal state.
Once terminal, artifacts are retained per TTL policy; state cannot change.
`[GOTCHA]` **orphaned** means the worker disconnected while the job was running — distinct from
**failed** (execution error) and **cancelled** (user intent).

---

## 2. Worker Status

Four values:

| Status | Heartbeat Expected? | Meaning |
|---|---|---|
| **healthy** | Yes | Worker responding, config synced |
| **restarting** | No | Process manager is restarting the worker |
| **shutting down** | No | Graceful shutdown in progress |
| **down** | No | Worker offline or unresponsive |

**Heartbeat intervals**:

| Worker Type | Interval |
|---|---|
| Standard Stream workers | 10 seconds |
| Edge nodes | 60 seconds |

`[GOTCHA]` Edge nodes heartbeat every **60 seconds** — 6× slower than standard workers.
Stale-detection thresholds that assume 10s will produce false "worker down" alerts for Edge.
Never apply the same timeout threshold to both worker types.

---

## 3. Worker Connection State

Key fields visible in the Leader UI and worker status API:

| Field | Meaning |
|---|---|
| `id` | Worker ID (unique within group) |
| `guid` | Worker GUID (persistent across restarts) |
| `status` | healthy / restarting / shutting down / down |
| `group` | Worker Group assignment |
| `disconnected` | Connection lost flag |
| `workerInfo` | Worker metadata (version, OS, arch) |
| `lastMetrics` | Most recent metrics snapshot |

**Config propagation behavior**: After a config change, the Leader gates group
reassignment to the next heartbeat exchange — it is NOT an immediate push.
`[GOTCHA]` If a worker appears to have stale config, wait at least one full
heartbeat cycle before escalating — config sync happens on the next HB, not instantly.

---

## 4. Leader→Worker Sync Behavior

Sync logic is adaptive — a fraction of workers are synced per cycle, not a fixed poll.
The system scales the sync rate with worker count. At larger worker populations, not all
workers sync simultaneously; expect staggered config propagation.

Do NOT assume a fixed sync frequency. Config propagation time increases with fleet size.

---

## 5. Captain Communication ⚠️ Opt-in

Captain only exists when Collector job HA is enabled (see CONTEXT-CORE.md § Captain).
When it is, Worker Nodes exchange election and job-dispatch traffic with each other;
log entries about captain election or job dispatch are normal in that mode.
The Leader health probe is at `/api/v1/health` (GET).

`[GOTCHA]` If captain-related log lines appear in a deployment that never enabled
Collector job HA, confirm the configuration before treating them as the cause of anything.

---

## 6. Search Process Roles

Two search execution modes:
- **Federated** — Distributed multi-node query execution
- **Coordinated** — Centralized single coordinator

`[GOTCHA]` These are Search-subsystem-specific roles. Do NOT confuse with deployment mode
distributed roles. "Federated" here means "federated search query execution", not
"distributed deployment mode."

---

## 7. Lookup Bundle Versioning

Workers below version 4.12.0 cannot use disk-based lookup bundles; they fall back to
inline/memory lookups.
`[GOTCHA]` When investigating lookup sync issues, check the worker version. Workers
older than 4.12.0 will not support disk-based lookups and fall back silently.

---

## 8. Collection State Tracking

Tracks collection task state across distributed workers. Fields:
- `collectorId` — Collector source identifier
- `taskType` — e.g., 'discovery', 'collect'
- `state` — Job state (see §1 above)
- `stateMergeExpression` — Expression for merging distributed state
- Arbitrary additional fields for task-specific metadata

When Collector job HA is enabled, state is persisted via the captain; otherwise it is
Leader-only state.

---
Last updated: May 2026 | Cribl version: 4.x

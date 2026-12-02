# Cribl Log Anatomy

Guide for AI tools analyzing Cribl log files. Covers structure, key fields,
correlation techniques, and what to look for.

## 1. Log File Locations

### Standard Layout ($CRIBL_HOME/log/)
- `cribl.log` — most recent operational log (API process or Worker Process)
- `cribl1.log` through `cribl4.log` — rotated logs (1=newest rotation, 4=oldest)
- `cribl_stderr.log` — crash output (non-zero size = crash detected)
- `metrics.log` — structured metrics snapshots at fixed intervals
- `audit.log` — user actions and API calls

### Per-Worker Process Layout (distributed workers)
- `log/worker/w0/cribl.log` — Worker Process 0 logs
- `log/worker/w1/cribl.log` — Worker Process 1 logs
- `log/worker/wLB/cribl.log` — Load balancer process logs (if present)

### Diagnostic Bundle Layout
When analyzing extracted diag bundles:
- `log/cribl.log` + `log/cribl1.log`–`log/cribl4.log` — main process
- `log/worker/*/cribl*.log` — per-worker process logs
- `log/cribl_stderr.log` — crash detection (check size first)

## 2. Log Format

All Cribl logs are **NDJSON** (newline-delimited JSON). Each line is a complete JSON object.

### Core Fields (every log line)

| Field | Type | Description |
|---|---|---|
| `time` | string | ISO 8601 UTC timestamp |
| `cid` | string | Process identifier: `api` (main), `wLB` (load balancer), `w0`–`wN` (Worker Processes) |
| `channel` | string | Subsystem that produced the log (e.g., `output:splunk:prod`, `HBChannelClient`, `input:CriblMetrics`) |
| `level` | string | `debug`, `info`, `warn`, `error` |
| `message` | string | Human-readable log message |

### Common Additional Fields

| Field | When Present | Description |
|---|---|---|
| `reason` | Error entries | Object with `name` and `message` for the underlying error |
| `reason.name` | Error entries | Error class (e.g., `BackpressureError`, `ECONNREFUSED`) |
| `reason.message` | Error entries | Detailed error description |
| `since` | Blocked state messages | Epoch timestamp when the blocked state began |
| `elapsed` | Periodic warnings | Seconds since last log of this message |
| `dropped` | Drop events | Count of items dropped in this interval |
| `throttledCount` | Throttle events | Cumulative throttle event count |

## 3. Log Channels (Subsystem Identification)

The `channel` field identifies which subsystem produced the log:

| Channel Pattern | Component |
|---|---|
| `output:<type>:<id>` | Destination output (e.g., `output:splunk:prod`) |
| `input:<type>:<id>` | Source input (e.g., `input:syslog:main`) |
| `output:DistWorker` | Worker→Leader metrics/heartbeat sender |
| `HBChannelClient` | Heartbeat channel (worker side) |
| `HBChannelServer` | Heartbeat channel (leader side) |
| `input:CriblMetrics` | Internal metrics collection |
| `CriblMasterNode` | Leader-side worker management |
| `CriblWorkerNode` | Worker-side leader communication |
| `PQ:<output-id>` | Persistent queue for a specific output |
| `JobManager` | Collector job lifecycle |
| `pipeline:<id>` | Pipeline processing |
| `BundleMgr` | Configuration bundle management |

## 4. Metrics Log Structure (metrics.log)

Written by each Worker Process at fixed intervals. Contains per-source, per-pipeline,
per-destination throughput and health metrics.

### Key Metric Line Fields

| Field | Description |
|---|---|
| `_raw stats` | Aggregate stats block with `inEvents`, `outEvents`, `droppedEvents`, `pqTotalBytes`, `blockedEP`, `eluPerc`, `mem.rss` |
| `inEvents` | Events received in this interval |
| `outEvents` | Events sent in this interval |
| `droppedEvents` | Events dropped in this interval |
| `pqTotalBytes` | Persistent queue size in bytes |
| `blockedEP` | Count of blocked event processors (backpressure indicator) |
| `eluPerc` | Event loop utilization percentage (>70% = concern, >90% = critical) |
| `mem.rss` | Resident set size in bytes |

## 5. Crash Detection

**First check in any investigation:**
1. Check if `cribl_stderr.log` has content (non-zero size = crash)
2. If crash detected: this pivots the entire investigation — subsequent findings are either "contributor to crash" or "unrelated"
3. Look for core dumps at the bundle root
4. Check per-worker stderr: `log/worker/*/cribl_stderr.log`

## 6. Log Time Range Determination

When analyzing a diag bundle, always establish the evidence window first:
- Read first timestamp from earliest log file
- Read last timestamp from latest log file
- This tells you how far back evidence goes and whether it covers the reported issue

## 7. Key Log Patterns

### Backpressure / Blocked State
- Message: `"sending is blocked"` | Channel: `output:DistWorker`
- Indicates: Worker cannot send metrics/heartbeat to leader
- Key field: `since` — epoch when blocked state began

### Heartbeat Failures
- Message: `"heartbeat failed"` | Channel: `HBChannelClient`
- Key field: `reason.name` — `BackpressureError`, `ECONNREFUSED`, etc.

### Metrics Drops
- Message: `"Dropping metrics due to backpressure"` | Channel: `input:CriblMetrics`
- Key fields: `dropped` (count), `throttledCount` (cumulative)

### PQ Engagement
- Message contains: `"engaging persistent queue"` or `"PQ activated"`
- Indicates: Output destination unreachable or slow, PQ taking over

### Worker Process Restart
- Message: `"parent process exited"` — WP restarted by API process
- Check frequency: occasional is normal, rapid cycling indicates a problem

### Connection State Changes
- Channels: `HBChannelClient`, `output:DistWorker`
- Look for: `connect`, `disconnect`, `reconnect` keywords

### HTTP/2 Transport Errors
- Messages: `"Http2 stream error"`, `"Http2 session error"`, `"GOAWAY"`
- Context: Worker→Leader communication over HTTP/2

## 8. Correlation Techniques

### Cross-Log Correlation
- Use `time` field to align events across different log files
- Use `cid` to track which Worker Process generated each entry
- Use `channel` to follow a specific subsystem across time

### Metric-to-Log Correlation
- Identify metric anomaly time range
- Search cribl.log for errors/warnings in the same window
- Look for state transitions (connect/disconnect) preceding metric changes

### Multi-Worker Comparison
- Compare `_raw stats` across Worker Processes
- Outlier detection: one WP with different behavior indicates WP-specific issue
- All WPs affected: indicates system-wide issue (leader, network, or config)

# Cribl Metrics Reference

Key operational metrics, their meanings, normal ranges, and alert thresholds.
Use this to interpret metrics.log data and monitoring dashboards.

> **Granularity levels:** Metrics are available in three granularity levels: **Minimal**, **Basic**, and **Detailed** (configurable in system settings). Some metrics below may only appear at higher granularity levels.
>
> **Deprecated dimensions:** The `ci` dimension has been renamed to `input`, and `co` renamed to `output`. Legacy names may still appear in older deployments.

## 1. Input Metrics (Sources)

| Metric | Unit | Description | Concern Threshold |
|---|---|---|---|
| `in_events` | count/interval | Events received by this source | Sudden drop to 0 when traffic expected |
| `in_bytes` | bytes/interval | Bytes received by this source | — |
| `in_errors` | count/interval | Errors during event ingestion | Any non-zero sustained value |

## 2. Output Metrics (Destinations)

| Metric | Unit | Description | Concern Threshold |
|---|---|---|---|
| `out_events` | count/interval | Events sent to this destination | Divergence from in_events (check routing) |
| `out_bytes` | bytes/interval | Bytes sent to this destination | — |
| `out_errors` | count/interval | Send failures | Any non-zero sustained value |
| `backpressure` | boolean/count | Destination signaling it cannot accept more | Any sustained true/non-zero |
| `pq_size` | bytes | Current persistent queue size on disk | Approaching `pqMaxSize` (default 5GB) |
| `pq_items` | count | Events currently queued in PQ | Growing without drain = destination problem |

## 3. Pipeline Metrics

| Metric | Unit | Description | Concern Threshold |
|---|---|---|---|
| `pipe_events` | count/interval | Events processed by this pipeline | — |
| `pipe_errors` | count/interval | Pipeline processing errors | Any non-zero = function error |
| `dropped_events` | count/interval | Events dropped (filter/drop functions) | Unexpected non-zero |

## 4. System Metrics (Per Worker Process)

| Metric | Unit | Description | Concern Threshold |
|---|---|---|---|
| `eluPerc` | percentage | Event loop utilization | >70% = heavy load, >90% = critical |
| `mem.rss` | bytes | Resident set size (total memory used) | Sustained growth = potential leak |
| `mem.heapUsed` | bytes | V8 heap usage | >80% of heapTotal = GC pressure |
| `mem.heapTotal` | bytes | V8 heap allocated | Approaching `--max-old-space-size` |
| `cpu.user` | ms/interval | CPU time in user space | — |
| `gc.pause` | ms/interval | Time spent in garbage collection | >10% of interval = memory pressure |

## 5. Persistent Queue Metrics

| Metric | Unit | Description | Concern Threshold |
|---|---|---|---|
| `pqTotalBytes` | bytes | Total PQ size across all outputs on this WP | Approaching disk capacity |
| `pq_in` | count/interval | Events entering PQ | Non-zero when `pqMode=error` means destination down |
| `pq_out` | count/interval | Events draining from PQ | Zero when PQ has items = drain stalled |
| `pq_full` | boolean | PQ reached `pqMaxSize` | true = data loss risk (depends on `pqOnBackpressure`) |

## 6. Heartbeat & Communication Metrics

| Metric | Description | Concern |
|---|---|---|
| Heartbeat interval | 10s (Stream workers), 60s (Edge nodes) | Missing heartbeats = worker appears down to leader |
| `blockedEP` | Blocked event processors count | >0 sustained = backpressure propagating |

## 7. Health Composite Metrics

| Metric | Unit | Description | Concern Threshold |
|---|---|---|---|
| `health.inputs` | 0/1/2 | Composite input health (0=green, 1=yellow, 2=red) | >=1 sustained |
| `health.outputs` | 0/1/2 | Composite output health (0=green, 1=yellow, 2=red) | >=1 sustained |

## 8. System-Level Metrics

| Metric | Unit | Description | Concern Threshold |
|---|---|---|---|
| `system.load_avg` | load | System load average | Exceeding core count |
| `system.free_mem` | bytes | Free system memory | Approaching zero |
| `system.disk_used` | bytes | Disk usage on Cribl volume | >85% capacity |
| `system.cpu_perc` | percentage | Worker node CPU utilization | >80% sustained |
| `system.mem_rss` | bytes | Worker node resident memory | Sustained growth |

## 9. Connection & Latency Metrics (iometrics)

| Metric | Unit | Description | Concern Threshold |
|---|---|---|---|
| `iometrics.activeCxn` | count | Active connections | Approaching connection limits |
| `iometrics.closeCxn` | count/interval | Connections closed | Sudden spike = destination instability |
| `iometrics.openCxn` | count/interval | New connections opened | — |
| `iometrics.rejectCxn` | count/interval | Connections rejected | Any non-zero = capacity or auth issue |
| `iometrics.p95_duration_millis` | ms | P95 request/send latency | >500ms for most destinations |
| `iometrics.p99_duration_millis` | ms | P99 request/send latency | >1000ms |
| `iometrics.total_requests` | count/interval | Total outbound requests | — |
| `iometrics.failed_requests` | count/interval | Failed outbound requests | Any sustained non-zero |
| `iometrics.endpoints_healthy_percentage` | percentage | Healthy endpoint ratio | <100% sustained |
| `iometrics.events_out_rejected` | count/interval | Non-retryable rejections (schema errors, 400s) | Any non-zero |
| `iometrics.consumer_lag` | count | Kafka consumer offset lag | Growing without bound |
| `iometrics.ingest_bps_active` | bytes/sec | Active ingest throughput | — |

## 10. Operational Metrics

| Metric | Unit | Description | Concern Threshold |
|---|---|---|---|
| `shutdown.lost_events` | count | Events lost during graceful shutdown | Any non-zero |
| `backpressure.outputs` | count | Outputs currently in backpressure | Any sustained non-zero |
| `blocked.outputs` | count | Outputs currently blocked | Any sustained non-zero |
| `logged.criticals` | count/interval | Critical log messages | Any non-zero |
| `logged.errors` | count/interval | Error log messages | Sudden increase |
| `metrics_pool.num_metrics` | count | Active metric series | Unexpected growth = cardinality explosion |
| `collector_cache.size` | bytes | Collector job cache size | Growing unbounded |

## 11. Metric Relationships (What to Correlate)

### Data Loss Investigation
- `in_events` vs `out_events` — gap = events lost somewhere in pipeline
- `dropped_events` — intentional drops (filter functions, onBackpressure=drop)
- `pq_full` + `pqOnBackpressure=drop` — PQ overflow causing loss

### Performance Investigation
- `eluPerc` + `cpu.user` — CPU saturation
- `mem.rss` growth over time — memory leak
- `gc.pause` / interval — GC pressure stealing CPU
- `in_events` declining while source is active — backpressure propagating upstream

### Backpressure Chain
- Start at destination: `backpressure` or `out_errors`
- Check PQ: `pq_size` growing, `pq_in > pq_out`
- Check pipeline: `blockedEP > 0`
- Check source: `in_events` declining (if `onBackpressure=block`)

### Throughput Analysis
- EPS = `in_events` / interval_seconds (or `out_events` / interval_seconds)
- Bytes/sec = `in_bytes` / interval_seconds
- If EPS drops but bytes/sec stable → events getting larger
- If both drop → source-side issue or backpressure

### Connection Health Investigation
- Start at destination: `iometrics.endpoints_healthy_percentage` < 100%
- Check latency: `iometrics.p95_duration_millis` / `iometrics.p99_duration_millis` trending up
- Check failures: `iometrics.failed_requests` / `iometrics.events_out_rejected` non-zero
- Check connections: `iometrics.rejectCxn` non-zero = capacity or auth problem
- Correlate with `backpressure.outputs` and `blocked.outputs` counts

## 12. Normal Ranges vs. Concerning Values

| Metric | Normal | Warning | Critical |
|---|---|---|---|
| `eluPerc` | 10–50% | 50–70% | >70% |
| `mem.rss` growth | Stable (±5%) | Slow upward trend | Continuous growth without plateau |
| `gc.pause` % | <5% | 5–10% | >10% |
| `pq_size` | 0 (healthy) or draining | Growing but below 50% of max | >80% of `pqMaxSize` |
| `blockedEP` | 0 | Intermittent >0 | Sustained >0 |
| `out_errors` | 0 | Intermittent | Sustained or growing |
| heartbeat gaps | 0 | 1-2 missed | >3 consecutive missed |

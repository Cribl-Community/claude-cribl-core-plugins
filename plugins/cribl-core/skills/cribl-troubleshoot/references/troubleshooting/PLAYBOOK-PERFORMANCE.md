# Playbook: Performance Issues

## Symptoms

**User-language reports:**
- "Cribl is slow / high CPU"
- "Throughput dropped"
- "Events are backing up / processing is laggy"
- "Event loop utilization is high"
- "EPS is lower than expected"

**Technical manifestation:**
- `eluPerc > 70%` (event loop saturated)
- `gc.pause` >10% of interval time
- `in_events` declining while source is active
- CPU usage at or near 100% per WP
- Latency in event delivery increasing

## Immediate Checks (First 5 Minutes)

1. **Event loop utilization** — Check `eluPerc` in metrics.log
   - 10–50% = Normal
   - 50–70% = Heavy load
   - >70% = Saturated — processing is bottlenecked
   - >90% = Critical — likely dropping or blocking

2. **GC pressure** — Check `gc.pause` relative to interval
   - <5% = Normal
   - 5–10% = Memory pressure starting
   - >10% = Memory problem, NOT a CPU optimization opportunity. Pivot to memory investigation.

3. **Scope** — All WPs or one WP?
   - All WPs equally affected = System-wide issue (load increase, config change)
   - One WP outlier = WP-specific issue (memory leak, stuck state, uneven load distribution)

4. **Throughput trend** — Compare `in_events` and `out_events` over time
   - Both declining = backpressure from downstream or source-side reduction
   - `in_events` stable, `out_events` declining = pipeline/output bottleneck

5. **What changed?** — Recent deploy, version upgrade, load increase, new source/pipeline?

## Investigation Flow

### Step 1: Classify the Performance Problem

| Symptom Combination | Classification |
|---|---|
| High `eluPerc` + high CPU user time | CPU-bound processing |
| High `eluPerc` + high `gc.pause` | Memory pressure (GC stealing CPU) |
| Low `eluPerc` but low throughput | I/O bound (waiting on network/disk) |
| One WP high, others normal | WP-specific issue |
| All WPs high after config change | Pipeline complexity increased |

### Step 2: CPU-Bound Investigation

If the issue is CPU-bound, identify where CPU time is spent. Key categories:

| Category | What It Means | Action |
|---|---|---|
| Pipeline/sandbox functions | User-authored eval code is expensive | Review pipeline for costly operations |
| GC (>10%) | Memory pressure | Pivot to memory investigation; fix allocation, don't optimize loops |
| Event serialization | `asJSON`/`asObject` conversions | Check if events are being serialized multiple times |
| TLS/crypto operations | Encryption overhead | Check connection count, consider connection pooling |
| JSON parse/stringify | Data transformation | Check for redundant parse cycles |
| Regex operations | Complex regex in pipeline | Simplify regex, use simpler matching where possible |
| AWS SDK operations | Cloud API calls | Check batching, connection reuse |

### Step 3: Pipeline Complexity Analysis

Common expensive operations in pipelines:
- **Regex with backtracking** — Catastrophic backtracking on certain inputs
- **JSON.parse/JSON.stringify** — Especially on large events
- **Lookups** — Regex lookups >> CIDR >> exact match (performance ranking)
- **Aggregations** — Accumulating state in memory
- **Serialize functions** — Converting event formats
- **Multiple evals with complex expressions** — Each eval adds compute cost

Pipeline function code runs in a V8 sandbox. In CPU profiles, this appears as
`evalmachine.<anonymous>` — the cost shows as V8 execution time, not always attributable
to a named function.

### Step 4: Throughput Divergence Analysis

If EPS drops but bytes/sec stays stable:
- Events are getting **larger** (fewer events = same bytes)
- Check if source is sending larger payloads

If both EPS and bytes/sec drop:
- Source-side reduction OR
- Backpressure propagating upstream (if `onBackpressure=block`)

If `in_events` stable but `out_events` dropping:
- Pipeline is the bottleneck OR
- Output is slow/blocked (check output metrics and PQ status)

### Step 5: Worker Count Verification

- Check `workers.count` in config vs. available CPU cores
- `CRIBL_K8S_CPU_LIMIT` in K8s: CPU cores = `ceil(millicores / 1000)`
- More WPs than cores = context switching overhead
- Fewer WPs than cores = unused capacity (unless license-limited)

## Common Root Causes

### 1. Pipeline Too Complex
- **Manifestation:** High `eluPerc` across all WPs after pipeline change
- **Resolution:** Simplify pipeline — remove unnecessary functions, optimize regex, use exact-match lookups instead of regex lookups

### 2. GC Pressure from Memory Leak
- **Manifestation:** High `gc.pause` percentage, `mem.rss` growing
- **Resolution:** This is NOT a CPU issue — fix the memory leak (see PLAYBOOK-WORKER-HEALTH.md)

### 3. Load Increase Without Scale
- **Manifestation:** `in_events` increased, `eluPerc` rose proportionally
- **Resolution:** Add more WPs (increase `workers.count`), add more worker nodes, or optimize pipeline

### 4. Uneven Load Distribution
- **Manifestation:** One WP saturated, others idle
- **Resolution:** Check source load balancing configuration, verify connections are distributed

### 5. Large Event Processing
- **Manifestation:** Bytes/sec high relative to EPS, serialization time high
- **Resolution:** Break large events earlier, reduce event size in pipeline, consider data reduction

### 6. Expensive Lookup Operations
- **Manifestation:** High CPU in lookup function, especially regex lookups with large tables
- **Resolution:** Switch from regex to exact/CIDR match where possible, reduce lookup table size, add indexes for database lookups

## Resolution Steps

### For CPU saturation:
1. **Identify the hottest pipeline** — Compare pipeline metrics, find highest `pipe_events` with highest latency
2. **Simplify the pipeline** — Remove unused functions, combine multiple evals
3. **Optimize lookups** — exact > cidr > regex; ensure database lookups have indexes
4. **Scale horizontally** — Add WPs (if cores available) or worker nodes

### For GC pressure:
1. **DO NOT optimize CPU** — The problem is memory, not compute
2. **Identify memory growth source** (see PLAYBOOK-WORKER-HEALTH.md)
3. **Reduce allocation rate** — Smaller events, fewer clones, simpler pipeline state

### For throughput drops:
1. **Trace the bottleneck** — Is it source, pipeline, or output?
2. **If output-bound:** Check destination health, enable PQ, increase batching
3. **If pipeline-bound:** Simplify pipeline, scale workers
4. **If source-bound:** Check source health, increase collection parallelism

## Prevention

- **Monitor `eluPerc`** — Alert at >70% sustained for >5 minutes
- **Monitor `gc.pause` percentage** — Alert at >10%
- **Capacity plan** — Target <60% `eluPerc` at peak load for headroom
- **Pipeline review** — Test pipeline performance before production deployment
- **Right-size workers** — Match WP count to available CPU cores
- **Benchmark after changes** — Compare EPS before/after pipeline or config modifications

## Related Context

- See CONTEXT-CORE.md § Process Roles (Worker Process), § Metrics & Operational Terms
- See CONTEXT-PIPELINE.md § Expression Engine (loop limits, sandbox)
- See METRICS-REFERENCE.md § System Metrics, § Pipeline Metrics
- docs.cribl.io: Performance Tuning, Worker Processes, Pipeline Optimization (version-dependent)

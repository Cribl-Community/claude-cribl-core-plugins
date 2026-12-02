# Worked Example: Worker OOM from Unbounded Pipeline Function State

## Reported Problem

"Worker w2 keeps restarting every few hours. We see it go down and come back,
but it's impacting our throughput during the restart window."

## Phase 1: Symptom Capture

- **Symptom:** Worker Process (w2) restarting periodically (~every 4-5 hours)
- **Impact:** Throughput gaps during restart windows; events buffered but delayed
- **Scope:** One specific Worker Process (w2) on worker-01.example.com
- **Onset:** Started 3 days ago
- **Change:** Added a new pipeline with a Dynamic Sampling function last week

**What should be observable:** If accurate, we should see crash evidence in stderr,
memory growth pattern before each crash, and restart events in cribl.log.

## Phase 2: Symptom Confirmation

### Check 1: Crash Detection

Checking `log/worker/w2/cribl_stderr.log`:

```
FATAL ERROR: CALL_AND_RETRY_LAST Allocation failed - JavaScript heap out of memory

 1: 0xb7a940 node::Abort() [/opt/cribl/bin/cribl]
 2: 0xb7a9be node::OnFatalError(char const*, char const*) [/opt/cribl/bin/cribl]
 3: 0xd5d57e v8::Utils::ReportOOMFailure(v8::internal::Isolate*, char const*, bool) [/opt/cribl/bin/cribl]
```

**What this tells us:** Non-empty stderr confirms a crash. The crash is specifically
a V8 heap OOM — the JavaScript heap exhausted all available memory.

**Symptom status: CONFIRMED** — w2 is crashing due to OOM.

### Check 2: Memory Growth Pattern

Checking metrics.log for w2 memory trend (hourly samples):

```json
{"time":"2024-03-15T08:00:00.000Z","cid":"w2","channel":"input:CriblMetrics","level":"info","message":"_raw stats","mem.rss":1073741824,"mem.heapUsed":890000000,"mem.heapTotal":1060000000,"eluPerc":42}
{"time":"2024-03-15T09:00:00.000Z","cid":"w2","channel":"input:CriblMetrics","level":"info","message":"_raw stats","mem.rss":1288490189,"mem.heapUsed":1100000000,"mem.heapTotal":1260000000,"eluPerc":45}
{"time":"2024-03-15T10:00:00.000Z","cid":"w2","channel":"input:CriblMetrics","level":"info","message":"_raw stats","mem.rss":1503238554,"mem.heapUsed":1320000000,"mem.heapTotal":1460000000,"eluPerc":48}
{"time":"2024-03-15T11:00:00.000Z","cid":"w2","channel":"input:CriblMetrics","level":"info","message":"_raw stats","mem.rss":1717986918,"mem.heapUsed":1540000000,"mem.heapTotal":1660000000,"eluPerc":52}
{"time":"2024-03-15T11:45:00.000Z","cid":"w2","channel":"input:CriblMetrics","level":"info","message":"_raw stats","mem.rss":1879048192,"mem.heapUsed":1700000000,"mem.heapTotal":1860000000,"eluPerc":58}
```

**What this tells us:**
- `mem.heapUsed` growing at ~210 MB/hour (linear, not plateauing)
- `mem.heapTotal` tracking upward (V8 expanding heap to accommodate)
- `eluPerc` rising slightly (GC work increasing with heap size)
- No plateau — classic leak signature

### Check 3: Comparison with Other Workers

```json
{"time":"2024-03-15T11:00:00.000Z","cid":"w0","channel":"input:CriblMetrics","level":"info","message":"_raw stats","mem.rss":524288000,"mem.heapUsed":410000000,"mem.heapTotal":520000000,"eluPerc":35}
{"time":"2024-03-15T11:00:00.000Z","cid":"w1","channel":"input:CriblMetrics","level":"info","message":"_raw stats","mem.rss":536870912,"mem.heapUsed":425000000,"mem.heapTotal":530000000,"eluPerc":37}
```

**What this tells us:** w0 and w1 have stable memory (~500 MB RSS, not growing).
Only w2 shows the growth pattern. This rules out system-wide load or config issues.

## Phase 3: Normal Operation Model

**Expected Worker Process memory behavior:**
- After startup warmup (1-2 minutes), heap usage should plateau
- V8 GC maintains a sawtooth pattern: allocate → GC → allocate → GC
- Heap peaks should remain stable over time (each GC cycle returns to baseline)
- Linear growth without plateau = objects being allocated faster than they're collected
  (either a true leak, or unbounded accumulation by design)

**Dynamic Sampling function behavior:**
- Maintains an internal dictionary keyed by the configured `keyExpr`
- Each unique key gets a tracking entry for sample rate and count
- **Critical:** Key entries are never evicted — counters reset on period expiry, but keys persist in memory
- Growth is proportional to unique key arrival rate
- High-cardinality key expressions will cause unbounded memory growth

## Phase 4: Impact Trace

| Hop | Status | Evidence |
|---|---|---|
| Source → Cribl | PASSED | in_events normal across all WPs |
| Pipeline processing | PASSED (but w2 growing) | pipe_events normal; memory is the issue |
| Output → Destination | PASSED | out_events normal (when w2 is alive) |
| Worker health | FAILED (w2 only) | w2 crashes every ~4-5 hours |

**Impact is limited to w2 restart windows.** During the ~30-60 seconds of restart,
events that would have been processed by w2 are redistributed or buffered.

## Phase 5: Root Cause Trace

### Timeline Correlation

- **3 days ago:** New pipeline with Dynamic Sampling function deployed
- **w2 crash cycle:** Every ~4-5 hours (consistent with growth rate hitting heap limit)

### Growth Math

The new Dynamic Sampling function uses `keyExpr: host + ':' + status_code + ':' + source`

Estimating cardinality:
- ~500 unique hosts
- ~20 unique status codes
- ~50 unique sources
- Cross-product: 500 × 20 × 50 = **500,000 potential unique keys**
- Not all combinations exist, but new combinations arrive continuously

At ~200 bytes per key and ~1,000 new unique keys per hour:
- Growth rate: ~200 KB/hour in the dictionary alone
- But with V8 overhead (object shapes, property descriptors): actual ~210 MB/hour observed

### Why Only w2?

Worker load balancing distributes connections, not events uniformly. w2 handles
specific sources that produce the highest cardinality combinations. This can happen
with TCP sources where connection affinity assigns certain senders to specific WPs.

## Phase 6: Synthesis

### Root Cause

**Dynamic Sampling function with high-cardinality key expression** (`host:status_code:source`).
The function accumulates one entry per unique key combination and never evicts old entries.
Over ~4-5 hours, accumulated entries exhaust the V8 heap, causing an OOM crash.

### Why This Is Not a Bug (But a Design Limitation)

The Dynamic Sampling function is designed to track sample rates per group. It was intended
for low-cardinality groupings (e.g., by event type or source category). The never-evict
design ensures sample rates remain accurate for ongoing groups. However, with high-cardinality
keys, this becomes unbounded growth.

### Resolution

1. **Fix (preferred):** Reduce `keyExpr` cardinality
   - Change from `host + ':' + status_code + ':' + source` to `region + ':' + status_code`
   - This reduces unique keys from 500K+ to ~100 (5 regions × 20 statuses)

2. **Mitigation:** Increase `--max-old-space-size` to buy more time between restarts
   - Set via `CRIBL_NODE_OPTS="--max-old-space-size=4096"` (4 GB heap)
   - This extends the cycle from ~4-5 hours to ~15-20 hours

3. **Mitigation:** Schedule periodic worker restarts
   - Restart w2 every 3 hours (before OOM)
   - Temporary: addresses symptom, not cause

4. **Long-term:** Upgrade to a Cribl version with eviction support (if available)

### Verification After Fix

After reducing `keyExpr` cardinality:
- Monitor `mem.heapUsed` for w2 — should plateau after warmup
- Confirm no restarts in 24+ hours
- Compare memory trend across all WPs — should be similar

### References

- See PLAYBOOK-WORKER-HEALTH.md § Common Memory Growth Patterns
- See CONTEXT-CORE.md § Process Roles → Worker Process
- See METRICS-REFERENCE.md § System Metrics → `mem.rss`, `mem.heapUsed`

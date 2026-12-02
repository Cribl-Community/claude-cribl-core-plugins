# Playbook: Worker Health Issues

## Symptoms

**User-language reports:**
- "Worker keeps going offline / disconnecting"
- "Workers restarting constantly"
- "Out of memory errors"
- "Leader shows workers as down"
- "Process crashed"

**Technical manifestation:**
- Worker status cycling: healthy → down → healthy
- `cribl_stderr.log` non-empty (crash detected)
- `mem.rss` growing without bound (memory leak)
- `"parent process exited"` messages in cribl.log
- Heartbeat gaps (>3 consecutive missed)
- OOM kill signals in system logs

## Immediate Checks (First 5 Minutes)

1. **Crash detection** — Check `cribl_stderr.log` size
   - Non-zero size = crash occurred — THIS IS PRIORITY 1
   - Also check `log/worker/*/cribl_stderr.log` for per-WP crashes

2. **Memory trend** — Check `mem.rss` in metrics.log
   - Growing without plateau = memory leak
   - Sudden spike then crash = allocation burst

3. **Heartbeat status** — Check for heartbeat failures in cribl.log
   - `"heartbeat failed"` messages with `reason.name`
   - For Edge: heartbeat is every 60s (not 10s) — adjust expectations

4. **Worker restart frequency** — Count `"parent process exited"` messages
   - Occasional (1-2/day) = may be normal (upgrade, config deploy)
   - Frequent (multiple/hour) = problem requiring investigation

5. **Scope** — One worker or all workers?
   - One worker = WP-specific issue (memory, stuck state)
   - All workers = systemic (leader, config, network, load)

## Investigation Flow

### Step 1: Confirm Crash vs. Graceful Restart vs. Disconnect

| Evidence | Meaning |
|---|---|
| `cribl_stderr.log` has content | Hard crash (segfault, unhandled exception) |
| `"parent process exited"` in log | API process restarted this WP |
| Status: `shutting down` → `down` | Graceful shutdown |
| Status: `healthy` → `down` (no shutdown) | Unexpected disconnection |

### Step 2: For Crashes — Analyze stderr

```json
{"time":"2026-05-15T09:15:33Z","cid":"w2","level":"error","message":"FATAL ERROR: CALL_AND_RETRY_LAST Allocation failed - JavaScript heap out of memory"}
```

Common crash types:
- **Heap OOM**: `"JavaScript heap out of memory"` — V8 heap exhausted
- **Segfault**: `SIGSEGV` — native code crash (rare, usually V8/Node bug)
- **Stack overflow**: `"Maximum call stack size exceeded"` — infinite recursion in pipeline expression
- **Unhandled rejection**: uncaught promise rejection crashing the process

### Step 3: For Memory Leaks — Identify Growth Pattern

Check `mem.rss` and `mem.heapUsed` trends:
- **Steady linear growth** → Object accumulation (leak)
- **Step-function growth** → Large allocations at intervals (lookup reload, buffer fill)
- **Sawtooth (up→down→up→down)** → Normal GC pattern; only concerning if peaks are growing

### Step 4: Common Memory Growth Patterns

| Pattern | Signature | Likely Cause |
|---|---|---|
| Event accumulation | `CriblEvent` object count growing | Blocked output buffering events |
| Dynamic Sampling growth | Objects growing in lockstep with heap numbers | High-cardinality `keyExpr` — entries never evicted |
| Lookup table memory | Large but stable retained size | Large CSV loaded into memory (bounded, not a leak) |
| TLS connection accumulation | Growing `TLSWrap` objects | Connections not properly destroyed on close |
| Route dictionary growth | `metricHandles` growing | Many unique `inputId` values over worker lifetime |
| Connection listener leak | Socket/connection count growing | Input connections not cleaned up |

### Step 5: For Disconnects — Check Communication

Look for patterns in `HBChannelClient` and `output:DistWorker` channels:
```json
{"time":"2026-05-15T10:22:45Z","cid":"w0","channel":"HBChannelClient","level":"error","message":"heartbeat failed","reason":{"name":"ECONNRESET","message":"socket hang up"}}
{"time":"2026-05-15T10:22:55Z","cid":"w0","channel":"CriblWorkerNode","level":"warn","message":"connection to leader lost, attempting reconnect"}
```

## Common Root Causes

### 1. V8 Heap OOM
- **Manifestation:** `mem.rss` growing to process limit, then crash
- **Log evidence:** `"JavaScript heap out of memory"` in stderr
- **Resolution:** Increase `--max-old-space-size` via `CRIBL_NODE_OPTS`, identify and fix the leak source

### 2. Dynamic Sampling Unbounded Growth
- **Manifestation:** Memory growing at rate proportional to unique key arrival
- **Resolution:** Reduce `keyExpr` cardinality in the Dynamic Sampling function, or schedule periodic worker restarts

### 3. Blocked Output Causing Event Buffering
- **Manifestation:** Memory grows because events cannot be flushed to destination
- **Resolution:** Fix destination, enable PQ to offload events to disk instead of memory

### 4. Network Partition (Worker↔Leader)
- **Manifestation:** Heartbeat failures, worker marked as `down` on leader
- **Log evidence:** `ECONNREFUSED`, `ETIMEDOUT`, TLS errors
- **Resolution:** Fix network path, check TLS certificates, verify `CRIBL_DIST_MASTER_URL`

### 5. Rapid Worker Cycling
- **Manifestation:** Worker restarts every few minutes, never stabilizes
- **Resolution:** Check for crash loops (stderr), config errors preventing startup, or resource exhaustion cycling

### 6. Edge Heartbeat False Alarms
- **Manifestation:** Edge nodes showing as `down` on leader sporadically
- **Resolution:** Verify stale-detection threshold accounts for 60s heartbeat interval, not 10s

## Resolution Steps

### For OOM crashes:
1. **Immediate relief:** Increase `--max-old-space-size` (e.g., to 4096 MB) via `CRIBL_NODE_OPTS`
2. **Identify leak:** Compare metrics across WPs — is one growing faster?
3. **If Dynamic Sampling:** Reduce `keyExpr` cardinality or restart workers on schedule
4. **If blocked output:** Fix destination, enable PQ
5. **Verify:** Monitor `mem.rss` after fix — should stabilize

### For disconnects:
1. **Check leader health** — Is the leader responsive and healthy?
2. **Check network** — Verify worker can reach leader URL
3. **Check TLS** — Certificate expiry, chain validity
4. **If one worker:** Check that specific worker's network/host health
5. **If all workers:** Problem is on leader side or network-wide

### For crash loops:
1. **Read stderr** — Identify the crash type
2. **Check for config errors** — Invalid pipeline expression, bad regex, misconfigured function
3. **Check resources** — Disk full, file descriptor limits, port conflicts
4. **Roll back recent change** if crash started after a deploy

## Prevention

- **Monitor `mem.rss` trend** — Alert on sustained growth over 4+ hours
- **Monitor worker status transitions** — Alert on >2 restarts/hour
- **Set appropriate `--max-old-space-size`** based on available RAM (typically 50-70% of total)
- **For high-cardinality pipelines:** Schedule periodic worker restarts (daily) as mitigation
- **Monitor heartbeat gaps** — Alert on >3 consecutive missed (Stream: 30s gap; Edge: 180s gap)
- **Keep stderr log rotation** — Preserve crash evidence for RCA

## Related Context

- See CONTEXT-CORE.md § Process Roles, § Metrics & Operational Terms
- See CONTEXT-DISTRIBUTED.md § Worker Status, § Heartbeat Constants
- See METRICS-REFERENCE.md § System Metrics
- See LOG-ANATOMY.md § Crash Detection
- docs.cribl.io: Worker Process Management, Memory Configuration (version-dependent)

# Playbook: Backpressure & Persistent Queue Issues

## Symptoms

**User-language reports:**
- "Events are backing up"
- "PQ keeps growing and won't drain"
- "Destination is slow / not accepting data"
- "Workers are blocked"
- "Disk filling up on worker nodes"

**Technical manifestation:**
- `pq_size` growing over time without drain
- `blockedEP > 0` in metrics
- `"sending is blocked"` messages in cribl.log
- `"engaging persistent queue"` log entries
- `pq_full = true` — data loss risk

## Immediate Checks (First 5 Minutes)

1. **PQ size and trend** — Check `pqTotalBytes` in metrics.log. Is it growing, stable, or draining?
   - Growing without drain = destination still unhealthy
   - Stable at max = PQ full, `pqOnBackpressure` determines behavior

2. **Destination health** — Check `out_errors` and `backpressure` metrics for the affected output
   - Non-zero `out_errors` = destination rejecting/failing
   - `backpressure = true` = destination explicitly signaling slowness

3. **Disk space** — Check available disk on the PQ path (`$CRIBL_HOME/state/queues` by default)
   - Disk full = PQ cannot write, events lost regardless of config

4. **Which outputs affected?** — Check per-output PQ metrics
   - One output = destination-specific problem
   - All outputs = system-wide issue (disk, network, resource)

5. **`onBackpressure` setting** — Check the affected output's configuration
   - `block` = upstream halted (no data loss, but throughput stopped)
   - `drop` = events discarded (data loss by design)
   - `queue` = PQ engaged (disk buffering)

## Investigation Flow

### Step 1: Identify the Trigger

What caused PQ to engage? Check `pqMode`:
- `pqMode=error` → Destination became unreachable (connection failure)
- `pqMode=backpressure` → Destination was slow for >`pqMaxBackpressureSec` (default 30s)
- `pqMode=always` → PQ is always engaged (by design); investigate drain rate vs. ingest rate

### Step 2: Check PQ Drain Status

Is PQ draining (`pq_out > 0`)?
- **Yes, draining** → Destination recovered; wait for drain to complete
- **No, not draining** → Destination still unhealthy; investigate destination

If `pqStrictOrdering=true` (default): live events are blocked until PQ fully drains.
If `pqStrictOrdering=false`: live events bypass PQ while it drains in parallel.

### Step 3: Check PQ Capacity

Compare `pq_size` to `pqMaxSize` (default 5GB per output per WP):
- Below 50% → Time available before full
- 50-90% → Warning: approaching capacity
- Near full → **Hysteresis zone**: even if destination recovers, backpressure won't clear until PQ drains well below `pqMaxSize`
- At 100% → `pqOnBackpressure` determines behavior (block upstream or drop events)

### Step 4: Check Backpressure Conditions

PQ evaluates multiple conditions to decide when to signal backpressure (first match wins):
1. **Forced state** — PQ is in a forced backpressure state (e.g., reading final slice)
2. **Queue size exceeded** — Queue exceeds `pqMaxSize`; uses hysteresis (stays engaged until well below the threshold)
3. **Disk space low** — Disk free space below minimum safe threshold
4. **Storage unreachable** — Storage backend not reachable

### Step 5: Check for "Stuck Sender" Pattern

Look for these log entries in sequence:
```json
{"time":"2026-05-15T14:32:01Z","cid":"w0","channel":"output:DistWorker","level":"warn","message":"sending is blocked","since":1747319521000,"elapsed":120}
{"time":"2026-05-15T14:32:11Z","cid":"w0","channel":"HBChannelClient","level":"error","message":"heartbeat failed","reason":{"name":"BackpressureError","message":"backpressure: unable to send"}}
{"time":"2026-05-15T14:32:11Z","cid":"w0","channel":"input:CriblMetrics","level":"warn","message":"Dropping metrics due to backpressure","dropped":5,"throttledCount":127}
```

This pattern indicates: HTTP/2 session to leader is alive but the stream is blocked.
The worker cannot send metrics or heartbeat data. The `since` field shows when the
blocked state began. The `elapsed` field shows seconds since last report.

## Common Root Causes

### 1. Destination Unavailable
- **Manifestation:** `out_errors` with `ECONNREFUSED` or `ETIMEDOUT` in channel `output:<type>:<id>`
- **Resolution:** Fix destination connectivity; PQ will drain automatically on recovery

### 2. Destination Rate Limiting
- **Manifestation:** HTTP 429 responses or throttle errors in output logs
- **Resolution:** Reduce throughput, increase destination capacity, or enable batching

### 3. Disk Full on PQ Path
- **Manifestation:** PQ write errors, events lost even though PQ is configured
- **Resolution:** Free disk space, increase disk, or move PQ path to larger volume (`pqPath` config)

### 4. PQ Full with Drop Policy
- **Manifestation:** `pq_full=true` + `pqOnBackpressure=drop` → events discarded
- **Resolution:** Increase `pqMaxSize`, fix destination faster, or change to `pqOnBackpressure=block`

### 5. Hysteresis Preventing Recovery
- **Manifestation:** Destination recovered but PQ still showing backpressure
- **Resolution:** This is by design — PQ must drain well below `pqMaxSize` before backpressure clears. Wait for drain.

### 6. Worker→Leader Communication Blocked
- **Manifestation:** `"sending is blocked"` on `output:DistWorker` channel, heartbeat failures
- **Resolution:** Check leader connectivity, HTTP/2 transport health, TLS cert validity. May require worker restart if transport is wedged.

## Resolution Steps

### If PQ is growing:
1. **Fix destination** — Restore connectivity or capacity
2. **Verify drain starts** — Watch `pq_out > 0` in metrics
3. **If `pqStrictOrdering=true` and need live traffic:** Consider temporarily setting to `false` (allows live bypass during drain)
4. **Monitor disk** — Ensure PQ path won't fill before drain completes

### If PQ is full:
1. **Immediate:** Check `pqOnBackpressure` — if `drop`, data is being lost NOW
2. **Fix destination** to allow drain to begin
3. **If disk full:** Free space or move PQ path
4. **Consider increasing `pqMaxSize`** for future incidents

### If stuck sender (worker→leader):
1. **Check leader health** — Is the leader responsive?
2. **Check network path** — Firewalls, proxies, ALBs between worker and leader
3. **If HTTP/2 transport wedged:** Worker restart resolves immediately
4. **Long-term:** Investigate TLS-terminating proxy configuration if pattern recurs

## Prevention

- **Monitor `pq_size`** — Alert at 50% and 80% of `pqMaxSize`
- **Monitor `blockedEP`** — Alert on sustained >0
- **Monitor disk usage** on PQ path — Alert at 80% disk used
- **Size `pqMaxSize` appropriately** — Calculate: (max EPS × avg event size × expected outage duration)
- **Consider `pqStrictOrdering=false`** if ordering is not critical and fast recovery is priority
- **Separate PQ path from OS disk** — Dedicated volume prevents PQ from filling the root filesystem

## Related Context

- See CONTEXT-CORE.md § Reliability & Backpressure (full PQ behavior reference)
- See METRICS-REFERENCE.md § Persistent Queue Metrics
- See LOG-ANATOMY.md § Key Log Patterns → PQ Engagement
- docs.cribl.io: Persistent Queues, Backpressure (version-dependent)

# Playbook: Data Loss / Missing Events

## Symptoms

**User-language reports:**
- "Events not arriving at destination"
- "Gaps in data at the receiving end"
- "Count mismatch between source and destination"
- "Some events are missing"
- "Data loss after upgrade / restart"

**Technical manifestation:**
- `in_events > 0` but `out_events = 0` or significantly lower
- `dropped_events > 0` in pipeline metrics
- `pq_full = true` with `pqOnBackpressure=drop`
- Destination shows fewer events than source sent
- `_raw` missing in downstream system

## Immediate Checks (First 5 Minutes)

1. **Source health** — Is `in_events > 0`?
   - If zero: problem is upstream of Cribl (source not sending, collector not running)
   - If non-zero: events are entering Cribl; loss is internal or at output

2. **Output health** — Check `out_events` and `out_errors`
   - `out_events = 0` with `in_events > 0` = complete output failure
   - `out_errors > 0` = partial delivery failures

3. **Drop configuration** — Check `onBackpressure` on affected outputs
   - `onBackpressure=drop` = events dropped by design when destination slow
   - This is the #1 cause of "unexpected" data loss

4. **PQ status** — Is PQ full with drop policy?
   - `pq_full=true` + `pqOnBackpressure=drop` = PQ overflow dropping events
   - Check `pq_size` vs `pqMaxSize`

5. **Pipeline drops** — Check `dropped_events` per pipeline
   - Non-zero = filter or drop functions actively discarding events

## Investigation Flow

### Step 1: Trace the Data Path

Follow events through each hop and check metrics at each stage:

```
Source (in_events) → Route → Pipeline (pipe_events) → Output (out_events) → Destination
```

At each hop, verify:
- Events IN matches expected count
- Events OUT is not significantly less than IN (gap = loss at this hop)

### Step 2: Source → Route

- Is `sendToRoutes: true` (default)? Events go to route table
- Is `sendToRoutes: false`? Events go via QuickConnect direct connections
- For QuickConnect: verify `connections` array points to correct pipeline/destination

### Step 3: Route → Pipeline

- Are routes configured correctly? First matching **final** route wins
- Non-final routes **clone** the event (original continues down route table)
- Check if route filters are too restrictive (events not matching any route)
- Default route: if no route matches and there's no default, events are dropped silently

### Step 4: Pipeline → Output

- Check for filter functions (`filter` type) — these intentionally drop events
- Check for `Drop` functions — explicitly removes matching events
- Check `__final = true` being set prematurely — stops further processing
- Check for expression errors: failed eval expressions may produce null/undefined results

### Step 5: Output → Destination

- `onBackpressure=drop` — events dropped when destination slow
- PQ full with `pqOnBackpressure=drop` — events dropped when PQ capacity exhausted
- Serialization errors — events that can't be serialized to output format are dropped
- Batch failures — if a batch fails and retry is exhausted, batch contents are lost (unless PQ catches them)

### Step 6: Special Cases

**Event breaker issues:**
- Wrong event breaking = events merged (appears as loss if counting records)
- Events split incorrectly = duplicate counts (not loss, but confusing)

**`_raw` stripping:**
- If a pipeline removes `_raw` and the destination expects it (Splunk HEC), events may appear empty/malformed
- Lake replay depends on `_raw` — stripped events cannot be replayed

**Serialization differences:**
- JSON → syslog format may drop fields that don't fit the format
- Binary protocols may truncate large fields

## Common Root Causes

### 1. `onBackpressure=drop` (By Design)
- **Manifestation:** Events disappear when destination is slow; no errors logged
- **Resolution:** Change to `onBackpressure=queue` to buffer to PQ instead of dropping

### 2. PQ Overflow
- **Manifestation:** `pq_full=true`, `pqOnBackpressure=drop` → events lost
- **Resolution:** Increase `pqMaxSize`, fix destination faster, or change `pqOnBackpressure=block`

### 3. Route Filter Too Restrictive
- **Manifestation:** Events enter Cribl but don't match any route → dropped
- **Resolution:** Add a catch-all default route, or fix filter expressions

### 4. Pipeline Filter/Drop Function
- **Manifestation:** `dropped_events > 0` in pipeline metrics
- **Resolution:** Review filter conditions — may be too aggressive

### 5. In-Memory Buffer Loss on Crash
- **Manifestation:** Data gap coincides with worker restart/crash
- **Resolution:** Enable PQ (`onBackpressure=queue`) for at-least-once delivery; in-memory buffers are NOT crash-safe

### 6. QuickConnect Misconfiguration
- **Manifestation:** Source has `sendToRoutes=false` but `connections` array is empty or points to wrong destination
- **Resolution:** Fix the `connections` configuration on the source

### 7. Event Breaker Misconfiguration
- **Manifestation:** Count mismatch (not true loss, but events merged/split incorrectly)
- **Resolution:** Review event breaker rules, test with sample data

## Resolution Steps

### For drop-by-design (`onBackpressure=drop`):
1. **Change to `onBackpressure=queue`** to engage PQ instead of dropping
2. **Size PQ appropriately:** `pqMaxSize` = (peak EPS × avg event size × expected outage duration)
3. **Verify:** After change, events should queue during slowness, not disappear
4. **Trade-off:** PQ adds disk I/O; `pqMode=always` adds latency

### For PQ overflow:
1. **Increase `pqMaxSize`** — Give more buffer capacity
2. **Fix destination** — Reduce time PQ is active
3. **Change `pqOnBackpressure=block`** — Prefer halting over losing data
4. **Add disk space** — Ensure PQ path has capacity

### For route issues:
1. **Add default route** — Catch events that don't match any filter
2. **Review route order** — First final match wins; order matters
3. **Test filters** — Use Live Capture to verify route matching

### For pipeline drops:
1. **Review filter conditions** — Are they dropping events you want to keep?
2. **Check for expression errors** — Failed expressions may cause unexpected drops
3. **Use pipeline preview** — Test with sample events to verify behavior

## Prevention

- **Never use `onBackpressure=drop` for critical data** — Use `queue` instead
- **Size PQ for worst-case outage duration** — (EPS × event size × hours of outage)
- **Monitor `dropped_events`** — Alert on unexpected non-zero values
- **Monitor `in_events` vs `out_events` ratio** — Alert on divergence > threshold
- **Always have a default route** — Prevent silent drops of unmatched events
- **Test pipeline changes** — Preview with sample data before deploying to production
- **Enable PQ for all critical outputs** — Protects against transient destination failures

## Related Context

- See CONTEXT-CORE.md § Data Flow (routes, pipelines, QuickConnect)
- See CONTEXT-CORE.md § Reliability & Backpressure (PQ, onBackpressure)
- See METRICS-REFERENCE.md § Output Metrics, § Pipeline Metrics
- See LOG-ANATOMY.md § Key Log Patterns → PQ Engagement
- docs.cribl.io: Routes, Pipelines, Persistent Queues, Event Processing (version-dependent)

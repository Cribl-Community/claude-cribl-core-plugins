# Worked Example: PQ Drain After Maintenance Window

## Reported Problem

"We had a 4-hour maintenance window on our Splunk cluster. Cribl PQ collected
the events as expected, but now 6 hours later it's still draining and our live
events are delayed."

## Phase 1: Symptom Capture

- **Symptom:** Live events delayed; PQ still draining hours after maintenance ended
- **Impact:** Real-time visibility lost (events arriving with hours of delay)
- **Scope:** Splunk HEC output (`splunk:prod-hec`)
- **Onset:** Maintenance ended 6 hours ago
- **Change:** Planned Splunk maintenance (4 hours, destination intentionally unavailable)

**What should be observable:** PQ should show items remaining, drain rate should be positive
but insufficient to catch up, and `pqStrictOrdering` should explain why live events are delayed.

## Phase 2: Symptom Confirmation

### Check 1: PQ Status

```json
{"time":"2024-03-15T20:00:00.000Z","cid":"w0","channel":"output:splunk:prod-hec","level":"info","message":"_raw stats","outEvents":4892,"outBytes":7112000,"pqTotalBytes":2147483648,"pq_in":0,"pq_out":4892}
```

**What this tells us:**
- `pqTotalBytes=2147483648` (2 GB) — PQ still has significant data
- `pq_in=0` — No new events entering PQ (destination is back, no new PQ engagement)
- `pq_out=4892` — PQ is draining at ~4,892 events per interval
- `outEvents=4892` — ALL output events are from PQ drain (not live traffic)

### Check 2: Configuration

Checking the output configuration:

```yaml
outputs:
  splunk:prod-hec:
    type: splunk_hec
    url: https://splunk-hec.example.com:8088
    onBackpressure: queue
    pqMode: error
    pqMaxSize: 5GB
    pqStrictOrdering: true
```

**What this tells us:** `pqStrictOrdering: true` (the default) means PQ events MUST
fully drain before any live events can pass through. This is working as designed —
it's the reason live events are delayed.

### Check 3: Verify Destination is Healthy

```json
{"time":"2024-03-15T20:00:01.000Z","cid":"w0","channel":"output:splunk:prod-hec","level":"info","message":"batch sent","statusCode":200,"events":500,"latency":245}
```

**What this tells us:** Destination is accepting data (HTTP 200), processing batches
of 500 events with 245ms latency. Splunk maintenance is over and it's healthy.

**Symptom status: CONFIRMED** — PQ is draining, destination is healthy, but
`pqStrictOrdering=true` is blocking live events until the full PQ drains.

## Phase 3: Normal Operation Model

**PQ with strict ordering (`pqStrictOrdering=true`, the default):**
1. Destination goes down → PQ engages → events written to disk
2. Destination recovers → PQ begins draining in FIFO order
3. **While PQ has items:** ALL events exit through PQ (live events queue behind PQ)
4. Only after PQ is completely empty can live events bypass to destination directly
5. This guarantees that events arrive at destination in the order they were generated

**PQ with relaxed ordering (`pqStrictOrdering=false`):**
1. Same engagement behavior
2. Destination recovers → PQ begins draining
3. **While PQ drains:** Live events can bypass PQ and go directly to destination
4. Result: destination receives live events interspersed with older PQ events
5. Faster recovery for live traffic, but ordering is relaxed during the drain window

## Phase 4: Impact Trace

| Hop | Status | Evidence |
|---|---|---|
| Source → Cribl | PASSED | `in_events` normal — source collecting fine |
| Pipeline processing | PASSED | Pipeline processing normally |
| Output → Destination | CONSTRAINED | Delivering PQ events only; live events queued behind |
| Destination health | PASSED | Accepting data, HTTP 200, normal latency |

**The constraint is not a failure** — it's `pqStrictOrdering=true` working as designed.
The "delay" is the time needed to drain the PQ backlog before live events can pass.

## Phase 5: Root Cause Trace

### Calculating Drain Time

**Accumulation during maintenance:**
- Maintenance window: 4 hours
- Ingest rate during maintenance: ~10,000 events/sec (EPS)
- Total accumulated: 4 hours × 3,600 sec × 10,000 EPS = **144,000,000 events**
- PQ size: 2 GB remaining (was larger, partially drained already)

**Current drain rate:**
- Observed: ~4,892 events per 10-second metrics interval = **~490 EPS drain rate**
- This is limited by Splunk HEC ingest capacity (Splunk is slower than Cribl can send)

**Time to complete drain:**
- Remaining events ≈ 144M × (2 GB / 5 GB initial) ≈ ~57,600,000 events
- At 490 EPS: 57,600,000 / 490 = **117,551 seconds ≈ 32.6 hours**

```json
{"time":"2024-03-15T20:05:00.000Z","cid":"w0","channel":"PQ:splunk:prod-hec","level":"info","message":"drain progress","pqTotalBytes":2140000000,"drainRate":4850,"estimatedComplete":"2024-03-17T04:00:00Z"}
```

**What this tells us:** At current drain rate, PQ won't be empty for another ~32 hours.
Live events will be delayed that entire time with `pqStrictOrdering=true`.

### Why This Isn't a Bug

This is the expected trade-off of `pqStrictOrdering=true`:
- **Pro:** Events arrive at destination in exact order they were generated
- **Con:** Recovery time after outage = (accumulated events) / (drain rate)

The "problem" is that Splunk's ingest rate (490 EPS) is much lower than Cribl's
collection rate (10K EPS). During normal operation this is fine (live events flow at
490 EPS matching Splunk's pace). But the 4-hour backlog created a debt that takes
32+ hours to repay at Splunk's pace.

## Phase 6: Synthesis

### Assessment

**This is NOT a bug or misconfiguration.** It is the designed behavior of
`pqStrictOrdering=true`. The system is working correctly — it's guaranteeing event
ordering at the cost of recovery time.

### Options (presented to customer)

| Option | Trade-off | Immediacy |
|---|---|---|
| **Wait** | Maintains ordering guarantee; live events delayed ~32 more hours | No action needed |
| **Set `pqStrictOrdering=false`** | Live events immediately pass through; PQ drains in parallel; ordering relaxed during drain window | Immediate relief |
| **Increase Splunk ingest capacity** | Faster drain rate; same ordering guarantee | Requires Splunk-side change |
| **Increase batch size / parallelism** | May speed drain within existing Splunk capacity | Config change in Cribl output |

### Recommended Approach

1. **If ordering matters:** Wait. Set alerts for when PQ empties.
2. **If real-time matters more than ordering:** Set `pqStrictOrdering=false` now.
   Live events will begin flowing immediately. PQ continues draining alongside.
   Once PQ is empty, behavior returns to normal.

### For Future Maintenance Windows

- **Pre-calculate PQ accumulation:** EPS × window_duration × avg_event_size = disk needed
- **Ensure drain rate matches or exceeds collection rate** post-maintenance
- **Consider `pqStrictOrdering=false`** if real-time is more important than strict ordering
- **Alert on PQ drain time estimates** to set expectations with stakeholders

### Verification

After choosing an option:
- If waiting: Monitor `pqTotalBytes` trending to zero
- If setting `pqStrictOrdering=false`: Verify live events appear at destination immediately
  while PQ drain continues in background

### References

- See PLAYBOOK-BACKPRESSURE.md § Investigation Flow → Check PQ Drain Status
- See CONTEXT-CORE.md § `pqStrictOrdering` behavior
- See METRICS-REFERENCE.md § Persistent Queue Metrics

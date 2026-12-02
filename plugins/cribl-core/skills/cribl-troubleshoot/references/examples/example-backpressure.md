# Worked Example: S3 Destination Backpressure Leading to PQ Full

## Reported Problem

"Our S3 destination stopped receiving data about 2 hours ago. Events are being
generated but nothing is landing in the bucket."

## Phase 1: Symptom Capture

- **Symptom:** Events not arriving at S3 destination
- **Impact:** Data loss potential (events generated but not delivered)
- **Scope:** One specific S3 output (`s3:prod-logs`)
- **Onset:** ~2 hours ago
- **Change:** No reported changes

**What should be observable:** If accurate, we should see `out_events=0` on the S3 output,
and either errors or PQ engagement explaining where events are going.

## Phase 2: Symptom Confirmation

Checking output metrics for `s3:prod-logs` in metrics.log:

```json
{"time":"2024-03-15T14:22:01.234Z","cid":"w0","channel":"output:s3:prod-logs","level":"info","message":"_raw stats","outEvents":0,"outBytes":0,"backpressure":true,"pqTotalBytes":5368709120}
```

**What this tells us:**
- `outEvents=0` — Confirmed: no data reaching S3
- `backpressure=true` — Destination is signaling it cannot accept more
- `pqTotalBytes=5368709120` (exactly 5 GB) — PQ is at its `pqMaxSize` (default 5GB)

**Symptom status: CONFIRMED** — S3 output is stopped, PQ is full.

Checking source metrics to verify data is still being collected:

```json
{"time":"2024-03-15T14:22:01.234Z","cid":"w0","channel":"input:syslog:main","level":"info","message":"_raw stats","inEvents":12847,"inBytes":9283744}
```

**What this tells us:** Source is still actively receiving 12,847 events per interval.
Data is entering Cribl but not exiting to S3.

## Phase 3: Normal Operation Model

**S3 output normal behavior:**
1. Events arrive from pipeline into output buffer
2. Output batches events by size/time, uploads to S3 as parts
3. On successful upload, PQ cursor commits (if PQ engaged)
4. If S3 rejects (rate limit, error), `onBackpressure` policy determines behavior

**PQ engagement lifecycle (with `pqMode=error`):**
1. S3 becomes unreachable/rate-limited → Output signals backpressure
2. PQ engages → Events written to disk at `$CRIBL_HOME/state/queues`
3. PQ drains when S3 recovers → Cursor advances, consumed slices deleted
4. If PQ fills → `pqOnBackpressure` policy determines behavior (block or drop)

## Phase 4: Impact Trace

| Hop | Status | Evidence |
|---|---|---|
| Source → Cribl | PASSED | `inEvents=12847` — still collecting |
| Pipeline processing | PASSED | `pipe_events > 0` in pipeline metrics |
| Pipeline → Output | FAILED | PQ full, `pqOnBackpressure=block` → upstream blocked |
| Output → S3 | FAILED | `outEvents=0`, S3 rate limiting |

The block is propagating upstream: because PQ is full and `pqOnBackpressure=block`,
the pipeline is now halted. Source will begin experiencing backpressure too if this
continues (depending on source type — TCP/HTTP sources will slow their accept rate).

## Phase 5: Root Cause Trace

Looking for when this started — searching logs from ~2 hours ago:

```json
{"time":"2024-03-15T12:15:33.101Z","cid":"w0","channel":"output:s3:prod-logs","level":"warn","message":"S3 upload failed","reason":{"name":"SlowDown","message":"Please reduce your request rate"}}
{"time":"2024-03-15T12:15:33.102Z","cid":"w0","channel":"PQ:s3:prod-logs","level":"info","message":"engaging persistent queue"}
```

**What this tells us:** At 12:15 UTC, S3 returned a `SlowDown` (HTTP 503) rate limit
response. PQ engaged immediately.

Checking PQ growth progression:

```json
{"time":"2024-03-15T12:30:00.000Z","cid":"w0","channel":"output:s3:prod-logs","level":"info","message":"_raw stats","pqTotalBytes":536870912}
{"time":"2024-03-15T13:00:00.000Z","cid":"w0","channel":"output:s3:prod-logs","level":"info","message":"_raw stats","pqTotalBytes":1610612736}
{"time":"2024-03-15T13:30:00.000Z","cid":"w0","channel":"output:s3:prod-logs","level":"info","message":"_raw stats","pqTotalBytes":3221225472}
{"time":"2024-03-15T14:00:00.000Z","cid":"w0","channel":"output:s3:prod-logs","level":"info","message":"_raw stats","pqTotalBytes":4831838208}
{"time":"2024-03-15T14:15:00.000Z","cid":"w0","channel":"output:s3:prod-logs","level":"warn","message":"persistent queue full","pqTotalBytes":5368709120,"pqMaxSize":5368709120}
```

**Progression:** PQ grew at ~1.5 GB/30min → filled 5 GB in ~2 hours. Once full, with
`pqOnBackpressure=block`, all upstream processing halted.

The S3 rate limit errors continue through the entire period — S3 never recovered:

```json
{"time":"2024-03-15T14:20:00.000Z","cid":"w0","channel":"output:s3:prod-logs","level":"warn","message":"S3 upload failed","reason":{"name":"SlowDown","message":"Please reduce your request rate"}}
```

## Phase 6: Synthesis

### Root Cause
**S3 API rate limiting** (`SlowDown` / HTTP 503) preventing event delivery. The
rate limit has been sustained for 2+ hours, indicating this isn't a transient burst
but a persistent capacity mismatch.

### Contributing Factor
PQ sized at default 5 GB was insufficient to buffer 2 hours of ingest at current EPS.
This is not the root cause but determines the time-to-impact.

### Resolution Steps

1. **Immediate:** Increase `pqMaxSize` to buy time (e.g., 20 GB if disk available)
2. **Short-term:** Address S3 rate limiting:
   - Increase S3 upload batch size (fewer requests, larger payloads)
   - Reduce upload frequency (longer flush intervals)
   - Distribute across multiple S3 prefixes (S3 rate limits are per-prefix)
3. **Long-term:** Request S3 partition rate increase from AWS if sustained high throughput is expected

### Evidence Gaps
- Need to verify if this is a new load pattern or if something changed in S3 configuration
- Check if multiple outputs are targeting the same S3 prefix (compounding rate)

### References
- See PLAYBOOK-BACKPRESSURE.md for full PQ investigation methodology
- See CONTEXT-CORE.md § PQ Configuration Keys for config options
- See METRICS-REFERENCE.md § Persistent Queue Metrics for monitoring

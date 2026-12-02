# Cribl Troubleshooting Triage Guide

Systematic approach for AI-assisted Cribl troubleshooting. Start here for any
reported issue, then follow the decision tree to the appropriate investigation path.

## Investigation Methodology

Every Cribl troubleshooting investigation follows these phases in order. Do NOT
skip phases — conclusions without evidence are unreliable.

### Phase 1: Symptom Capture
- What is reported (verbatim from the user/customer)?
- What should be observable if the report is accurate?
- What is the impact (outage, degraded, intermittent)?
- What is the scope (all workers, one worker, one source, one destination)?
- When did it start? Is there a known-good boundary?
- Did anything change (upgrade, config change, scale event, restart)?

### Phase 2: Symptom Confirmation
Validate the reported symptom in available evidence (logs, metrics, configs):
- CONFIRMED — direct evidence shows the symptom
- PARTIALLY CONFIRMED — evidence shows part of the claim
- NOT CONFIRMED — evidence contradicts the report
- INCONCLUSIVE — cannot prove or refute with available data

**STOP if not confirmed.** Identify what artifact is needed to confirm.

### Phase 3: Normal Operation Model
Before interpreting failures, describe how the affected component normally works:
- What process owns it?
- What is its lifecycle (start → active → save state → stop)?
- What logs/metrics does it produce when healthy?
- What are its upstream and downstream dependencies?

### Phase 4: Impact Trace
Trace the confirmed symptom through adjacent components:
- Did the source collect events? (check input metrics)
- Did events reach the pipeline? (check pipeline metrics)
- Did the output accept/queue/drop events? (check output metrics, PQ)
- Did the worker communicate with the leader? (check heartbeat logs)

For each hop: PASSED (impact did not cross) / FAILED (impact crossed) / INCONCLUSIVE

### Phase 5: Root Cause Trace
Only after impact is mapped, look at what preceded the first bad signal:
- Config changes?
- Version upgrade?
- Restart or crash?
- Resource pressure (CPU, memory, disk)?
- Backpressure from downstream?
- Network/TLS failures?
- External dependency failures?

### Phase 6: Synthesis
- Confirmed root cause vs. contributing factor vs. correlated but unproven
- Recommendations with confidence levels
- Evidence gaps (what artifact would answer remaining questions)

---

## Decision Tree: Route by Symptom

### Category 1: DATA LOSS / MISSING EVENTS

**Symptoms:** Events not arriving at destination, gaps in data, count mismatches

**Quick checks:**
1. Is `onBackpressure` set to `drop` on any output? → Events dropped by design
2. Is PQ full (`pq_full=true`) with `pqOnBackpressure=drop`? → PQ overflow drops
3. Are `in_events > 0` but `out_events = 0`? → Pipeline or output failure
4. Is `dropped_events > 0` in pipeline metrics? → Filter/drop function active
5. Is source collecting? Check `in_events` — if 0, problem is upstream of Cribl

**Context to load:** CONTEXT-CORE.md (always) + relevant source/destination context
**Playbook:** → PLAYBOOK-DATA-LOSS.md

---

### Category 2: PERFORMANCE (high CPU, slow throughput, EPS drops)

**Symptoms:** High CPU usage, reduced throughput, event loop saturation, slow processing

**Quick checks:**
1. What is `eluPerc`? >70% = event loop saturated
2. Is GC time >10% of CPU? → Memory problem, not CPU — pivot to memory investigation
3. Are all WPs affected equally? → System-wide issue (config, load) vs. one WP (leak, stuck)
4. Did throughput drop or did load increase? Compare `in_events` trend
5. Check for pipeline complexity: many functions, regex, lookups, serialization

**Context to load:** CONTEXT-CORE.md + CONTEXT-PIPELINE.md
**Playbook:** → PLAYBOOK-PERFORMANCE.md

---

### Category 3: WORKER HEALTH (disconnects, restarts, OOM, crashes)

**Symptoms:** Workers going down, restarting, memory errors, leader shows workers offline

**Quick checks:**
1. Is `cribl_stderr.log` non-empty? → Crash detected — this is priority 1
2. Is `mem.rss` growing without bound? → Memory leak
3. Are there "parent process exited" messages? → WP restart events
4. Check heartbeat gaps: >3 consecutive missed heartbeats = worker appears down
5. For Edge: remember heartbeat is 60s (not 10s) — adjust stale-detection accordingly

**Context to load:** CONTEXT-CORE.md + CONTEXT-DISTRIBUTED.md
**Playbook:** → PLAYBOOK-WORKER-HEALTH.md

---

### Category 4: BACKPRESSURE / PQ ISSUES

**Symptoms:** PQ growing, destinations slow, "engaging persistent queue" in logs, blocked state

**Quick checks:**
1. What triggered PQ? `pqMode=error` + destination unreachable? Or `pqMode=backpressure` + sustained slowness?
2. Is PQ draining (`pq_out > 0`)? If not, destination still unhealthy
3. Is `pqStrictOrdering=true`? → Live events blocked until PQ fully drains
4. How full is PQ? Compare `pq_size` to `pqMaxSize` (default 5GB)
5. Check disk space on PQ path — disk full prevents PQ writes

**Context to load:** CONTEXT-CORE.md (PQ section especially)
**Playbook:** → PLAYBOOK-BACKPRESSURE.md

---

### Category 5: CONNECTIVITY (leader↔worker, source, destination failures)

**Symptoms:** Connection errors, TLS failures, timeouts, leader cannot reach workers

**Quick checks:**
1. What error? `ECONNREFUSED` = nothing listening, `ETIMEDOUT` = network path issue, TLS = cert problem
2. Is it leader↔worker or source/destination? Check the `channel` field in error logs
3. For leader↔worker: check if issue is one worker or all workers
4. For destinations: check if error is transient (retry succeeds) or permanent
5. Check for HTTP/2 transport errors ("Http2 stream error", "GOAWAY")

**Context to load:** CONTEXT-CORE.md + CONTEXT-DISTRIBUTED.md
**Playbook:** → PLAYBOOK-CONNECTIVITY.md

---

### Category 6: CONFIGURATION PROBLEMS

**Symptoms:** Unexpected behavior, features not working, config not taking effect

**Quick checks:**
1. Is config deployed? Check if changes are in `local/` (deployed) vs. `default/` only (not deployed)
2. Check for duplicate YAML keys — last declaration wins silently
3. Is behavior version-gated? Check the release notes for the running version
4. Are environment variables set correctly? (CRIBL_ROLE, CRIBL_HOME, etc.)
5. Is this a managed mode? Workers in managed mode cannot write config locally

**Context to load:** CONTEXT-CORE.md + CONTEXT-CONFIG.md
**Playbook:** (handled within triage — usually resolves with config correction)

---

### Category 7: SEARCH / LAKE ISSUES

**Symptoms:** Query failures, timeouts, missing results, resource limit errors, dataset problems

**Quick checks:**
1. What error category? (USER_QUERY_ERROR = syntax, TIMEOUT_ERROR = too slow, RESOURCE_LIMIT_ERROR = quota)
2. For missing results: check if upstream operators (`distinct`, `summarize`, `top`) are reducing rows before the sink — sink operators enforce no caps
3. For timeouts: check query complexity and data volume scanned
4. For Lake: check dataset retention, acceleration status, format compatibility
5. Lakehouse cache TTL max is 365 days (not the same as Lake storage retention of 3,650 days)
6. For metrics query issues (PromQL, Metrics Explorer): check metric ingestion pipeline, verify metric format (Prometheus/OTel/Datadog), check Grafana endpoint configuration if applicable

**Context to load:** CONTEXT-CORE.md + CONTEXT-SEARCH-LAKE.md
**Playbook:** → PLAYBOOK-SEARCH-LAKE.md

---

### Category 8: EDGE-SPECIFIC ISSUES

**Symptoms:** Edge node not collecting, fleet connectivity issues, collector failures, platform-specific problems

**Quick checks:**
1. Is the Edge node heartbeating? (60-second interval, NOT 10 seconds)
2. Check collector state: is the specific collector type supported on this platform?
3. For K8s: is the DaemonSet healthy? Check pod status
4. For Windows collectors: are WMI classes available? (requires appropriate permissions)
5. For file collection: check `StatelessFileCollector` vs `FileCollector` — stateless re-reads from beginning each time

**Context to load:** CONTEXT-CORE.md + CONTEXT-EDGE.md
**Playbook:** → PLAYBOOK-EDGE.md

---

### Category 9: GUARD / SENSITIVE DATA ISSUES

**Symptoms:** Guard rules not matching expected PII, NER model not loading, Guard performance impact, data not being redacted/masked

**Quick checks:**
1. Is Guard enabled on the pipeline? Check for Guard function in pipeline config
2. Is the NER model loaded? Check Worker logs for model initialization
3. Is the Guard function processing events? Check `pipe_events` for the Guard pipeline
4. Are regex rules matching? Test rules against sample data in Preview
5. Check Worker memory — the NER model requires additional memory per WP

**Context to load:** CONTEXT-CORE.md + CONTEXT-PIPELINE.md
**Playbook:** → PLAYBOOK-PERFORMANCE.md (Guard performance) or (config fix)

---

## Anti-Patterns (Avoid These)

| Anti-Pattern | Correction |
|---|---|
| Starting from a suspected cause | Start from the reported symptom |
| Chasing a scary error before confirming the symptom | Confirm symptom first |
| Interpreting a failure before understanding normal operation | Model normal operation first |
| Asserting cause without evidence | Mark INCONCLUSIVE until evidence found |
| Combining multiple questions into one finding | One finding per question |
| Explaining "why" before proving "what" | Observation first, causation second |
| Assuming all workers behave the same | Compare per-WP metrics for outliers |
| Applying Stream timeouts to Edge (10s vs 60s HB) | Always check deployment type first |

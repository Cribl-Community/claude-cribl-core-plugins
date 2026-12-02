# Common Cribl Error Patterns

Reference of error signatures encountered in Cribl logs, organized by component.
Each entry maps the error as it appears in logs to its meaning and resolution.

## How to Use This Reference

1. Find the error message in your logs (exact or partial match)
2. Look up the pattern below
3. Follow the linked playbook for full investigation

---

## Connection & Network Errors

| Error Pattern (in logs) | Channel | Severity | Meaning | Quick Fix | Playbook |
|---|---|---|---|---|---|
| `ECONNREFUSED` | output:*, input:* | High | Nothing listening on target host:port | Verify destination is running and port is correct | CONNECTIVITY |
| `ETIMEDOUT` | output:*, input:* | High | Network path blocked or too slow | Check firewall, routing, DNS resolution | CONNECTIVITY |
| `ECONNRESET` | output:*, HBChannelClient | Medium | Connection dropped by remote side | Check destination health, proxy timeouts | CONNECTIVITY |
| `EHOSTUNREACH` | output:* | High | No route to host | Check network config, VPN, security groups | CONNECTIVITY |
| `ENOTFOUND` | output:*, input:* | High | DNS resolution failed | Verify hostname, check DNS config | CONNECTIVITY |
| `EPIPE` | output:* | Medium | Write to closed connection | Connection died mid-write; check destination stability | CONNECTIVITY |
| `ERR_TLS_CERT_ALTNAME_INVALID` | output:*, HBChannelClient | High | TLS cert hostname mismatch | Cert SAN doesn't match connection hostname | CONNECTIVITY |
| `UNABLE_TO_VERIFY_LEAF_SIGNATURE` | output:* | High | TLS cert chain incomplete | Add CA cert or set `rejectUnauthorized: false` (testing only) | CONNECTIVITY |
| `CERT_HAS_EXPIRED` | output:* | Critical | TLS certificate expired | Renew certificate | CONNECTIVITY |
| `self signed certificate in certificate chain` | output:* | High | Self-signed cert not trusted | Add CA to trust store or set `rejectUnauthorized: false` | CONNECTIVITY |

---

## Backpressure & PQ Errors

| Error Pattern | Channel | Severity | Meaning | Quick Fix | Playbook |
|---|---|---|---|---|---|
| `"sending is blocked"` | output:DistWorker | High | Worker cannot send data to leader | Check leader health and network path | BACKPRESSURE |
| `"Sender buffer full. The transit buffers (N) exceed the maximum transit buffers (N)"` | HBChannelClient (reason.message) | High | Heartbeat channel overwhelmed | Worker→leader connection degraded; may need restart | BACKPRESSURE |
| `"outbound is disconnected"` | HBChannelClient (reason.message) | High | Worker lost leader connection | Check network, leader health | CONNECTIVITY |
| `"heartbeat failed"` with `reason.name: "BackpressureError"` | HBChannelClient | High | Heartbeat cannot be sent due to backpressure | Worker metrics/HB channel blocked; check leader connectivity | BACKPRESSURE |
| `"Dropping metrics due to backpressure"` | input:CriblMetrics | Warning | Internal metrics being discarded | Metrics delivery path to leader is blocked | BACKPRESSURE |
| `"engaging persistent queue"` | PQ:<output-id> | Warning | PQ activating for an output | Destination unreachable or slow; PQ buffering | BACKPRESSURE |
| `"persistent queue full"` or `pq_full=true` | PQ:<output-id> | Critical | PQ reached max size | Increase `pqMaxSize`, free disk, or fix destination | BACKPRESSURE |
| `"Http2 stream error"` | output:DistWorker | Medium | HTTP/2 stream-level failure | May self-recover; persistent = transport issue | CONNECTIVITY |
| `"Http2 session error"` | output:DistWorker | High | HTTP/2 session-level failure | Session needs re-establishment | CONNECTIVITY |
| `"GOAWAY"` | output:DistWorker | Medium | HTTP/2 graceful shutdown signal | Normal during rolling restarts; persistent = problem | CONNECTIVITY |

---

## Worker & Process Errors

| Error Pattern | Channel | Severity | Meaning | Quick Fix | Playbook |
|---|---|---|---|---|---|
| `"parent process exited"` | (startup) | Warning | Worker process was restarted by API process | Check why — OOM, crash, or intentional restart | WORKER-HEALTH |
| Non-empty `cribl_stderr.log` | (file) | Critical | Process crashed | Examine stderr content for crash reason | WORKER-HEALTH |
| `"worker disconnected"` | CriblMasterNode | High | Leader lost contact with a worker | Check worker health, network, heartbeat | WORKER-HEALTH |
| `"worker not responding"` | CriblMasterNode | High | Worker missed heartbeats | Check worker process, network latency | WORKER-HEALTH |
| `"OOM"` or `"JavaScript heap out of memory"` | cribl_stderr.log | Critical | Worker exhausted V8 heap memory | Investigate memory leak; increase `--max-old-space-size`; check for unbounded state | WORKER-HEALTH |
| `"FATAL ERROR: CALL_AND_RETRY_LAST Allocation failed"` | cribl_stderr.log | Critical | V8 cannot allocate memory | Same as OOM — memory exhausted | WORKER-HEALTH |

---

## Pipeline & Expression Errors

| Error Pattern | Channel | Severity | Meaning | Quick Fix | Playbook |
|---|---|---|---|---|---|
| `"Error evaluating expression"` | pipeline:<id> | Warning | JavaScript expression in a function failed | Check expression syntax, field existence | PERFORMANCE |
| `"Lookup file not found"` or `"lookup load failed"` | pipeline:<id> | High | Referenced lookup table missing or unreadable | Verify lookup file path and permissions | DATA-LOSS |
| `"Loop iteration limit exceeded"` | pipeline:<id> | Warning | Expression hit 5,000 iteration default (or 10,000 hard cap) | Simplify loop logic; check for infinite-loop patterns | PERFORMANCE |
| `"Reserved word"` compile error (\_\_proto\_\_, constructor, prototype) | pipeline:<id> | Error | Expression uses forbidden property name | Rename the field; these are blocked at compile time | (config fix) |
| `"CSV file exceeds sync load limit"` | pipeline:<id> | Warning | Lookup CSV >10MB loading asynchronously | May see stale data during async load window; split file | PERFORMANCE |

---

## Source Errors

| Error Pattern | Channel | Severity | Meaning | Quick Fix | Playbook |
|---|---|---|---|---|---|
| `"authentication failed"` | input:<type>:<id> | High | Source cannot authenticate to data provider | Check credentials, tokens, permissions | CONNECTIVITY |
| `"permission denied"` | input:<type>:<id> | High | Authenticated but lacks access | Check IAM roles, file permissions, ACLs | CONNECTIVITY |
| `"rate limited"` or HTTP 429 | input:<type>:<id> | Warning | Source being throttled by provider | Reduce polling frequency; implement backoff | PERFORMANCE |
| `"connection timeout"` | input:<type>:<id> | High | Source cannot reach data provider | Check network path, firewall, DNS | CONNECTIVITY |
| `"collector job failed"` | JobManager | High | Scheduled collection job did not complete | Check job status, error details, source availability | DATA-LOSS |
| Job state: `orphaned` | JobManager | Warning | Worker disconnected while job was running | Distinct from `failed` (execution error); worker lost | WORKER-HEALTH |

---

## Destination Errors

| Error Pattern | Channel | Severity | Meaning | Quick Fix | Playbook |
|---|---|---|---|---|---|
| `"batch send failed"` | output:<type>:<id> | High | Batch of events could not be delivered | Check destination health, authentication, format | DATA-LOSS |
| HTTP 400 | output:<type>:<id> | High | Destination rejected the payload (bad request) | Check event format, schema compatibility | DATA-LOSS |
| HTTP 401/403 | output:<type>:<id> | High | Authentication/authorization failure | Check credentials, token expiry, permissions | CONNECTIVITY |
| HTTP 429 | output:<type>:<id> | Warning | Destination rate limiting Cribl | Reduce send rate, increase batch intervals, check destination capacity | BACKPRESSURE |
| HTTP 500/502/503 | output:<type>:<id> | High | Destination server error | Destination-side issue; check their health | BACKPRESSURE |
| `"schema mismatch"` or `"field type conflict"` | output:<type>:<id> | High | Event fields don't match destination schema | Review pipeline output format, field types | DATA-LOSS |
| `"events_out_rejected"` | output:<type>:<id> | High | Destination rejected events (non-retryable) | Check event format, schema, destination requirements | DATA-LOSS |

---

## Search & Lake Errors

| Error Category | Severity | Meaning | Quick Fix | Playbook |
|---|---|---|---|---|
| `USER_QUERY_ERROR` | Low | Invalid KQL syntax | Fix query syntax | SEARCH-LAKE |
| `USER_CONFIG_ERROR` | Medium | Invalid dataset/datasource configuration | Check dataset config | SEARCH-LAKE |
| `TIMEOUT_ERROR` | Medium | Query exceeded max duration | Narrow time range, add filters, reduce data scanned | SEARCH-LAKE |
| `RESOURCE_LIMIT_ERROR` | Medium | Memory/CPU/result size quota exceeded | Simplify query, reduce result set, check compute allocation | SEARCH-LAKE |
| `EXTERNAL_SERVICE_ERROR` | High | User's data source failed | Check external source health (S3, ES, Snowflake) | SEARCH-LAKE |
| `INTERNAL_SERVICE_ERROR` | High | Internal dependency failure | Check compute health, may need Cribl Cloud support | SEARCH-LAKE |
| `INTERNAL_ERROR` | Critical | Unexpected internal failure | Collect diagnostics, contact support | SEARCH-LAKE |
| `UNSUPPORTED` | Low | Feature/operator not supported | Check KQL operator support in Cribl Search docs | SEARCH-LAKE |
| `QUERY_EXECUTION_ERROR` | Medium | Runtime execution failure during query | Check query logic, data format compatibility | SEARCH-LAKE |
| `QUERY_CANCELLED_ERROR` | Info | User cancelled query | No action needed | — |

---

## Guard / Sensitive Data Errors

| Error Pattern | Channel | Severity | Meaning | Quick Fix | Playbook |
|---|---|---|---|---|---|
| `"Guard model load failed"` | pipeline:guard | High | NER model could not initialize on Worker | Check Worker Node resources (memory/disk) | PERFORMANCE |
| `"Guard rule evaluation error"` | pipeline:guard | Warning | A Guard rule failed to evaluate | Check rule syntax/configuration | (config fix) |

---

## Configuration & Startup Errors

| Error Pattern | Channel | Severity | Meaning | Quick Fix | Playbook |
|---|---|---|---|---|---|
| `"config bundle sync failed"` | BundleMgr | High | Worker cannot receive config from leader | Check leader connectivity, bundle validity | CONNECTIVITY |
| `"feature flag not available"` | (various) | Info | Feature requires newer version | Upgrade Cribl or remove dependency on gated feature | (config fix) |
| `"license not registered"` | (startup) | Critical | Node running without valid license | Register license | (config fix) |
| `"ulimits too low"` | (startup) | Warning | System file descriptor limit insufficient | Set open files limit to ≥65535 | WORKER-HEALTH |
| `"address already in use"` (EADDRINUSE) | (startup) | Critical | Port conflict on startup | Another process using the port; check for duplicate instances | (config fix) |

---

## Severity Guide

| Level | Meaning | Action |
|---|---|---|
| Critical | Service down or data loss occurring | Immediate investigation required |
| High | Service degraded or at risk | Investigate within minutes |
| Medium | Operational concern, may escalate | Investigate within hours |
| Warning | Suboptimal but functional | Plan investigation |
| Low | Informational or user error | Address when convenient |
| Info | Normal operational event | No action |

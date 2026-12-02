# Playbook: Connectivity Issues

## Symptoms

**User-language reports:**
- "Workers keep disconnecting from the leader"
- "Can't connect to destination"
- "TLS/certificate errors"
- "Timeout errors"
- "Leader can't see workers"

**Technical manifestation:**
- `ECONNREFUSED`, `ETIMEDOUT`, `ECONNRESET` errors in logs
- TLS handshake failures
- HTTP/2 stream/session errors, GOAWAY frames
- Heartbeat failures on `HBChannelClient` channel
- Worker status flapping between `healthy` and `down`

## Immediate Checks (First 5 Minutes)

1. **Error type** — What's the specific error in `reason.name`?
   - `ECONNREFUSED` = Nothing listening on target port
   - `ETIMEDOUT` = Network path blocked or slow
   - `ECONNRESET` = Connection dropped by remote side
   - `ERR_TLS_*` or `UNABLE_TO_VERIFY_LEAF_SIGNATURE` = TLS/certificate issue
   - `BackpressureError` = Transport alive but stream blocked

2. **Scope** — Which connections are failing?
   - `channel: HBChannelClient` or `output:DistWorker` = Worker↔Leader
   - `channel: output:<type>:<id>` = Worker→Destination
   - `channel: input:<type>:<id>` = Source→Worker

3. **One or all?**
   - One worker failing = Worker-specific (network, host, firewall)
   - All workers failing = Leader-side issue or network-wide

4. **Timing** — When did failures start?
   - After upgrade = possible TLS version mismatch
   - After cert rotation = certificate issue
   - Gradual onset = resource exhaustion (file descriptors, ports)

5. **Is the target reachable?** — Basic connectivity verification from the failing node

## Investigation Flow

### Step 1: Classify the Connection Type

| Connection Type | Channels in Logs | Protocol |
|---|---|---|
| Worker → Leader | `HBChannelClient`, `output:DistWorker`, `CriblWorkerNode` | HTTP/2 (TLS by default) |
| Leader → Worker | `HBChannelServer`, `CriblMasterNode` | HTTP/2 (TLS by default) |
| Worker → Destination | `output:<type>:<id>` | Varies (HTTP, TCP, TLS) |
| Source → Worker | `input:<type>:<id>` | Varies (TCP, UDP, HTTP) |
| Worker → Outpost → Leader | Same as Worker→Leader but through proxy | HTTP/TCP proxy |

### Step 2: Worker↔Leader Communication Issues

Normal heartbeat flow:
- Worker sends heartbeat every 10s (Stream) or 60s (Edge)
- Leader responds with config status, acknowledgement
- Worker reports metrics via `output:DistWorker` channel

Failure patterns:
```json
{"time":"2026-05-15T14:32:01Z","cid":"w0","channel":"HBChannelClient","level":"error","message":"heartbeat failed","reason":{"name":"ECONNREFUSED","message":"connect ECONNREFUSED 10.0.1.5:9000"}}
{"time":"2026-05-15T14:32:11Z","cid":"w0","channel":"CriblWorkerNode","level":"warn","message":"connection to leader lost, attempting reconnect"}
```

**Stuck sender pattern:**
HTTP/2 session is alive (TCP connection up) but the stream layer is blocked.
The worker reports `"sending is blocked"` on `output:DistWorker` with a persistent
`since` value. The HTTP/2 session never recovers on its own.
- Common behind TLS-terminating proxies or ALBs that reset idle streams
- Resolution: Worker restart clears the wedged transport. Long-term: adjust proxy idle timeouts.

### Step 3: HTTP/2 Transport Issues

Look for these patterns:
```json
{"time":"2026-05-15T14:35:00Z","cid":"w0","channel":"HBChannelClient","level":"error","message":"Http2 stream error","code":"NGHTTP2_INTERNAL_ERROR"}
{"time":"2026-05-15T14:35:00Z","cid":"w0","channel":"HBChannelClient","level":"error","message":"Http2 session error, sending GOAWAY"}
```

HTTP/2 issues are more common when:
- Workers connect through TLS-terminating proxies (ALB, nginx, HAProxy)
- Proxy has aggressive idle timeouts
- Network has MTU issues causing frame fragmentation

### Step 4: TLS/Certificate Issues

Common TLS errors:
- `UNABLE_TO_VERIFY_LEAF_SIGNATURE` — CA not trusted
- `CERT_HAS_EXPIRED` — Certificate expired
- `ERR_TLS_CERT_ALTNAME_INVALID` — Hostname doesn't match cert SAN
- `DEPTH_ZERO_SELF_SIGNED_CERT` — Self-signed cert not in trust store

Check:
- Certificate expiry dates
- CA chain completeness (intermediate certs included?)
- SAN entries match the hostname being connected to
- TLS version compatibility between client and server

### Step 5: Destination Connection Issues

| Error Pattern | Likely Cause | Resolution |
|---|---|---|
| `ECONNREFUSED` | Destination service not running | Verify destination is listening |
| `ETIMEDOUT` | Firewall, network ACL, or routing issue | Check network path |
| HTTP 401/403 | Authentication/authorization failure | Verify credentials |
| HTTP 429 | Rate limiting | Reduce send rate or increase destination capacity |
| HTTP 5xx | Destination server error | Check destination health |
| Connection reset after data sent | Destination rejecting payload | Check format, size limits |

## Common Root Causes

### 1. TLS Certificate Expiry
- **Manifestation:** All connections failing with `CERT_HAS_EXPIRED` after a specific date
- **Resolution:** Renew certificate, deploy to all nodes

### 2. Firewall/Security Group Change
- **Manifestation:** `ETIMEDOUT` errors starting at specific time, affecting specific paths
- **Resolution:** Verify firewall rules allow required ports (default 9000 for API/heartbeat)

### 3. Proxy Idle Timeout
- **Manifestation:** Intermittent disconnects, HTTP/2 GOAWAY, stuck senders
- **Resolution:** Increase proxy idle timeout to exceed heartbeat interval (>10s for Stream, >60s for Edge)

### 4. DNS Resolution Failure
- **Manifestation:** `ENOTFOUND` errors, hostname-based connections failing
- **Resolution:** Verify DNS resolution from the failing node, check DNS TTL and caching

### 5. Port Exhaustion
- **Manifestation:** `EADDRINUSE` or gradual connection failures under high connection count
- **Resolution:** Increase ephemeral port range, enable connection pooling, reduce connection count

### 6. Leader Overloaded
- **Manifestation:** All workers showing heartbeat failures simultaneously
- **Resolution:** Check leader CPU/memory, reduce worker count per leader, consider leader scaling

## Resolution Steps

### For Worker↔Leader connectivity:
1. **Verify `CRIBL_DIST_MASTER_URL`** — Is it correct and reachable from the worker?
2. **Check TLS** — Certs valid? CA trusted? SAN matches?
3. **Check network path** — Can worker reach leader port 9000?
4. **If behind proxy:** Verify proxy passes HTTP/2, idle timeout > heartbeat interval
5. **If stuck sender:** Restart the affected worker to clear wedged transport

### For destination connectivity:
1. **Verify destination is healthy** — Is it accepting connections from other clients?
2. **Check credentials** — Authentication tokens, API keys, certificates
3. **Check network** — Firewall, security groups, NACLs between worker and destination
4. **Check payload** — Format requirements, size limits, schema validation
5. **Enable PQ** — Buffer during outages to prevent data loss

### For Outpost proxy issues:
1. **Verify Outpost is running** — Check `CRIBL_OUTPOST_LISTENER_URL` configuration
2. **Check Outpost→Leader connectivity** — Same checks as Worker→Leader
3. **Check Worker→Outpost connectivity** — Workers must reach the Outpost listener

## Prevention

- **Monitor heartbeat success rate** — Alert on >2 consecutive failures
- **Certificate monitoring** — Alert 30 days before expiry
- **Connection health dashboard** — Track connection state per worker
- **Proxy configuration audit** — Ensure idle timeouts exceed heartbeat intervals
- **Use HTTPS in production** — But verify TLS certificates are valid and not expired
- **Document network requirements** — Ports, protocols, and paths needed for Cribl communication
- **For Edge deployments:** Account for 60s heartbeat in all timeout/stale-detection logic

## Related Context

- See CONTEXT-CORE.md § Deployment Topology (leader, worker, heartbeat)
- See CONTEXT-DISTRIBUTED.md § Worker Status, § Heartbeat Constants
- See CONTEXT-EDGE.md § Outpost (proxy behavior)
- See LOG-ANATOMY.md § Key Log Patterns → Heartbeat Failures, Connection State Changes
- docs.cribl.io: Distributed Deployment, TLS Configuration, Network Requirements (version-dependent)

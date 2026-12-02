# Playbook: Edge-Specific Issues

## Symptoms

**User-language reports:**
- "Edge node not collecting data"
- "Edge agent offline / not connecting to leader"
- "Windows event log collection not working"
- "K8s logs not being collected"
- "File collector missed data"
- "Fleet shows nodes as disconnected"

**Technical manifestation:**
- Edge node not heartbeating (>3 missed at 60s interval = >180s gap)
- Collector errors in cribl.log
- `in_events = 0` on configured collectors
- Fleet connectivity issues on leader dashboard
- Platform-specific collector failures (WMI errors, permission denied, etc.)

## Immediate Checks (First 5 Minutes)

1. **Is the Edge node heartbeating?**
   - Edge heartbeat interval = **60 seconds** (NOT 10 seconds like Stream)
   - >180s without heartbeat = likely down
   - Check leader for this node's status

2. **Is it an Edge deployment?** — Verify before applying Stream assumptions
   - Check for `CRIBL_EDGE=1` in environment
   - Fleet (not Worker Group) terminology applies
   - Cannot aggregate from remote hosts (local collection only)

3. **Platform** — What OS is this Edge node running on?
   - Linux: filesystem-based collectors (/proc, /sys, /etc)
   - Windows: WMI-based collectors (requires permissions)
   - macOS: Unified Log, platform APIs
   - K8s: DaemonSet deployment, container runtime detection

4. **Collector type** — Which collector is failing?
   - Is this collector type supported on the current platform?
   - Does it require special permissions (root, WMI access)?

5. **Connectivity** — Can the Edge node reach the leader?
   - Check `CRIBL_DIST_MASTER_URL` or Outpost configuration
   - Network-restricted environments may need an Outpost proxy

## Investigation Flow

### Step 1: Verify Edge vs. Stream

Edge and Stream have different architectures:
- Edge collects **locally only** — cannot receive data pushed from remote hosts
- Edge uses **Fleets** (not Worker Groups)
- Edge heartbeats every **60 seconds** (Stream = 10 seconds)
- Edge has platform-specific collectors not available in Stream

If the customer needs multi-source aggregation from remote hosts → they need Stream, not Edge.

### Step 2: Check Edge Node Health

| Check | How | What It Means |
|---|---|---|
| Process running | Check for cribl process | Edge agent may have crashed |
| Heartbeat | Leader fleet status | Node connected and reporting |
| Config version | Compare to leader's deployed version | Config may be outdated |
| Disk space | Check available disk | Log collection and PQ need space |
| Permissions | Check process user/group | Collectors may need elevated permissions |

### Step 3: Platform-Specific Collector Diagnosis

#### Windows Collectors
```json
{"time":"2026-05-15T09:00:01Z","cid":"w0","channel":"input:windows_event_log:main","level":"error","message":"WMI query failed","reason":{"name":"WMIError","message":"Access denied"}}
```

Common Windows issues:
- **WMI access denied** — Service account lacks WMI permissions
- **WMI class not available** — Required Win32_* class not present on this Windows edition
- **Event Log permissions** — Account needs "Read" on the target event log channel
- **SID resolution failures** — Cannot resolve SIDs to usernames (network/DC issue)

#### Linux Collectors
```json
{"time":"2026-05-15T09:00:01Z","cid":"w0","channel":"input:file:syslog","level":"error","message":"permission denied","reason":{"name":"EACCES","message":"open '/var/log/secure': permission denied"}}
```

Common Linux issues:
- **Permission denied on /proc or /sys** — Need root or appropriate capabilities
- **iptables requires root** — Must run as root or with CAP_NET_ADMIN
- **journald socket access** — Requires membership in `systemd-journal` group
- **File not found** — Log file doesn't exist at expected path (check `CRIBL_EDGE_FS_ROOT`)

#### Kubernetes
```json
{"time":"2026-05-15T09:00:01Z","cid":"w0","channel":"input:kube_logs:default","level":"error","message":"KubernetesNotPresentError","reason":{"name":"Error","message":"K8s environment not detected"}}
```

Common K8s issues:
- **Not in cluster** — Edge not deployed as DaemonSet / missing service account
- **Container runtime detection** — Cannot detect Docker vs. containerd
- **RBAC** — Service account lacks permissions to query K8s API
- **Pod name resolution** — `CRIBL_K8S_POD` not set or incorrect

### Step 4: File Collection Issues

Two file collector types with very different behaviors:

| Collector | Behavior | Use Case |
|---|---|---|
| **FileCollector** (stateful) | Tracks position (inode, hash, offset); resumes from the last saved position | Tailing active logs |
| **StatelessFileCollector** | Always reads from beginning; no state | Config files, one-time reads |

Common file collection issues:
- **Log rotation missed** — File rotated between collection cycles; check inode tracking
- **Glob pattern mismatch** — Discovery pattern doesn't match actual file paths
- **Stateless re-reading** — Using StatelessFileCollector for tailing = duplicate data on every cycle

`[GOTCHA]` StatelessFileCollector always reads from the beginning of files. Do NOT use
for tailing high-volume logs where checkpoint-based resumption is needed.

### Step 5: Fleet/Leader Connectivity

For network-restricted Edge deployments:
1. **Direct connection** — Edge → Leader via `CRIBL_DIST_MASTER_URL`
2. **Through Outpost** — Edge → Outpost → Leader (for restricted networks)

Outpost configuration:
- `CRIBL_OUTPOST_LISTENER_URL` — Overrides `outpost.yml` listener config
- Edge nodes connect to Outpost instead of Leader directly
- Outpost proxies heartbeats, config bundles, and metrics

Check:
- Can Edge node resolve and reach the leader/outpost hostname?
- Are required ports open (default 9000)?
- Is TLS configured correctly between Edge and leader/outpost?

## Common Root Causes

### 1. Heartbeat Timeout Misconfiguration
- **Manifestation:** Edge nodes flapping between healthy and down
- **Resolution:** Ensure stale-detection threshold is >180s (at least 3× the 60s heartbeat interval)

### 2. Permission Issues
- **Manifestation:** Collector errors with "access denied" or "permission denied"
- **Resolution:** Run Edge with appropriate permissions (root/Administrator, or specific capabilities)

### 3. Platform Mismatch
- **Manifestation:** Collector type not supported on this OS
- **Resolution:** Use platform-appropriate collectors (Windows events on Windows, journal on Linux with systemd)

### 4. CRIBL_EDGE_FS_ROOT Misconfiguration
- **Manifestation:** File paths not found, especially in containers
- **Resolution:** In containers/K8s, verify `CRIBL_EDGE_FS_ROOT=/hostfs` and host filesystem is mounted

### 5. Network Restriction
- **Manifestation:** Edge cannot reach leader, heartbeats fail
- **Resolution:** Deploy Outpost proxy in the Edge network, configure Edge to connect through Outpost

### 6. K8s Service Account Missing RBAC
- **Manifestation:** K8s-specific collectors fail with permission errors
- **Resolution:** Grant appropriate ClusterRole/ClusterRoleBinding to the Edge service account

## Resolution Steps

### For offline Edge nodes:
1. **Verify process is running** on the Edge host
2. **Check `CRIBL_DIST_MASTER_URL`** — correct leader/outpost URL?
3. **Check network path** — DNS resolution, port access, TLS
4. **Check leader** — Is the fleet configured? Is the leader healthy?
5. **If behind firewall:** Deploy Outpost proxy

### For collector failures:
1. **Identify the collector type** and its platform requirements
2. **Check permissions** — Does the Edge process have required access?
3. **Check platform** — Is this collector type supported on this OS/version?
4. **Check configuration** — Correct paths, patterns, credentials?
5. **Test with Edge REST endpoints:**
   - `/edge/ls` — Verify file exists
   - `/edge/fileInspect` — Preview file contents
   - `/edge/metrics` — Check system state

### For K8s deployments:
1. **Verify DaemonSet is healthy** — All pods running?
2. **Check service account** — RBAC permissions present?
3. **Check container runtime** — Docker or containerd auto-detection working?
4. **Verify hostPath mounts** — `/hostfs` mounted correctly for file collection?
5. **Check `CRIBL_K8S_POD`** — Set correctly for pod discovery?

## Prevention

- **Account for 60s heartbeat** in all monitoring/alerting thresholds
- **Deploy Outpost** proactively in network-restricted environments
- **Test permissions** before production deployment (use Edge REST endpoints)
- **Use DaemonSet for K8s** — Ensures one Edge per node, handles scheduling
- **Document platform requirements** per collector type
- **Monitor fleet connectivity** from leader dashboard
- **Use FileCollector (stateful)** for log tailing, never StatelessFileCollector
- **Mount host filesystem** correctly in container deployments (`/hostfs`)

## Related Context

- See CONTEXT-EDGE.md (full Edge architecture, collectors, K8s, platforms)
- See CONTEXT-CORE.md § Product Lines → Cribl Edge, § Deployment Topology → Fleet
- See CONTEXT-DISTRIBUTED.md § Heartbeat Constants (Edge = 60s)
- See CONTEXT-CONFIG.md § Edge-Specific Environment Variables
- docs.cribl.io: Cribl Edge, Fleet Management, Edge Deployment (version-dependent)

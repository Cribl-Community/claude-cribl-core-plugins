# Cribl Edge Context

Edge-specific terminology: collectors, K8s integration, fleet management, platform detection.

Based on Cribl Edge behavior as of version 4.x (validated May 2026).

---

## 1. Edge-Specific Concepts (not in core CONTEXT-CORE.md)

**EdgeElection**
Leader election mechanism for Edge nodes within a fleet. Coordinates which Edge instance
is primary when multiple Edge nodes share a context.

**Outpost**
Lightweight relay/control-plane proxy that sits between managed Edge/Stream workers and
an upstream Leader. Proxies connections and heartbeat channels. Used in network-restricted
environments where workers can't reach the Leader directly.

Outpost handles:
- Socket-level proxying (HTTP and ND-JSON connections)
- Heartbeat/control channel establishment to Leader
- Listener configuration resolution

Key env vars for Outpost:
- `CRIBL_OUTPOST_LISTENER_URL` — Overrides `outpost.yml` listener config
- `CRIBL_DIST_MASTER_URL` — Overrides `instance.yml` distributed.master

**Bundle Manager**
Manages configuration bundles for worker nodes: download, validation, activation.
Appears in logs as channel `BundleMgr`.

---

## 2. Platform Detection

| Constant / Variable | Meaning |
|---|---|
| `CRIBL_EDGE` | Set to `'1'` when running in Edge context |
| `CRIBL_EDGE_FS_ROOT` | Filesystem root for Edge; defaults to `/hostfs` (container/K8s) or `/` (native) |
| `CRIBL_K8S_POD` | K8s pod name for pod discovery |

**Platform** utility — detects Windows vs. Linux vs. macOS at runtime. Used throughout
edge collectors to route to platform-specific implementations.

---

## 3. Event Collectors

Edge nodes run data collectors specific to their platform. Collectors are categorized by
platform and data type.

### Windows Event Collectors
| Collector | Description |
|---|---|
| Windows Event Log | Primary Windows Event Log (WEL) collector; reads from Windows Event Log API |
| Windows Firewall | Windows Firewall rules via WMI (Win32_NetFirewallProfile) |
| Windows Services | Windows services via WMI (Win32_Service) |
| Windows Users/Groups | Local users/groups via WMI (Win32_UserAccount, Win32_Group) |
| Windows DNS Resolver | DNS resolver config via WMI |
| Windows Login Users | Logged-in users via Windows Terminal Services API |
| Windows Listening Ports | Listening ports (WMI or non-WMI variant) |
| Windows Disk | Disk info via WMI (Win32_LogicalDisk) |

### Linux Event Collectors
| Collector | Description |
|---|---|
| DNS Resolver (Linux) | DNS config from `/etc/resolv.conf` |
| Network Interfaces | Network interfaces from `/sys/class/net` |
| iptables | iptables firewall rules; requires root/sudo |
| Linux Services | systemd services |
| Users/Groups (Linux) | Users/groups from `/etc/passwd`, `/etc/group` |
| Disk (Linux) | Disk info from `/proc/diskstats` |
| Listening Ports (Linux) | Listening ports from `/proc/net/tcp` |
| Last Login | User login history from `/var/log/lastlog` (binary format) |
| Journal | systemd journal logs; reads from journald socket |

### Cross-Platform Collectors
| Collector | Description |
|---|---|
| Hosts File | `/etc/hosts` entries |
| Route Table | Routing table entries |
| Metadata State | System metadata state |

### Metrics Collectors
Platform-specific metrics via native APIs:
- **Windows**: WMI-based (CPU, memory, disk, network, process, system) — requires Win32_PerfFormattedData_* WMI classes
- **macOS (Darwin)**: host_statistics, vm_statistics, getfsstat, getifaddrs, sysctl, proc_pidinfo
- **Kubernetes**: Queries K8s API server for container metrics

---

## 4. Log Collection (File-Based)

| Capability | Description |
|---|---|
| Stateful File Collection | Tracks file position + state across restarts (inode, hash, offset) |
| Stateless File Collection | Reads from beginning each time; no state tracking |
| Log Discovery | Auto-discovers log files matching glob patterns; watches filesystem for changes |
| Log Fingerprinting | Fingerprints log files to detect rotation and identity changes |
| State Persistence | Persists log collection state to disk |

`[GOTCHA]` Stateless File Collector always reads from the beginning of files. Do not use
for tailing high-volume logs where checkpoint-based resumption is needed.

---

## 5. Kubernetes Integration

| Capability | Description |
|---|---|
| K8s API access | Connects to Kubernetes API server for cluster metadata |
| Kubelet API access | Node-local queries via Kubelet |
| API initialization | Supports InCluster, Kubeconfig, or local Kubelet discovery |
| Environment detection | Discovers local K8s environment; queries API + cgroup info |
| Container runtime abstraction | Supports both Docker (socket) and containerd (gRPC) |

If the K8s environment is not detected, Edge logs a detection error and disables
K8s-specific collectors.

Edge is typically deployed as a **DaemonSet** in Kubernetes, ensuring one Edge agent per
cluster node. Standard manifests: `cribl-edge-daemonset.yml`, `cribl-edge-eks-deploy.yml`.

---

## 6. Storage & Persistence

| Capability | Description |
|---|---|
| Disk spooling | Disk-based ring buffer for event spooling when memory is full |
| State persistence | Persists log collection state (file position, inode, hash) |

---

## 7. Edge-Specific REST Endpoints

Edge nodes expose additional REST endpoints (not present on standard Stream workers)
for local system inspection. These are accessible via the Edge UI and include endpoints
for log discovery, file inspection, directory listing, system metrics, metadata,
process listing, and container/Kubernetes operations.

These endpoints are mounted under the `/edge/` path prefix.

---

## 8. Windows-Specific Components

| Component | Description |
|---|---|
| WMI | Windows Management Instrumentation client |
| WTS | Windows Terminal Services API (logged-in users) |
| Event Reader | Reads Windows Event Log events |
| SID Lookup | Resolves Windows SIDs to usernames |
| Well-Known SID Prefixes | Enum mapping well-known SID prefixes to account names |

---

## 9. macOS-Specific Components

| Component | Description |
|---|---|
| Log Store | macOS Unified Log store accessor |
| Log Enumerator | Enumerates macOS Unified Log entries |
| Predicate | Predicate parser for macOS log queries |

---
Last updated: May 2026 | Cribl version: 4.x

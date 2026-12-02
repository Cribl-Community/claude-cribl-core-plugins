# Cribl Configuration Context

CRIBL_* environment variables and process roles.

Based on Cribl Stream/Edge behavior as of version 4.x (validated May 2026).

---

## 1. CRIBL_ROLE Values

`CRIBL_ROLE` is set on child processes by the API Process at fork time. Values are
**uppercase** strings:

| Value | Meaning |
|---|---|
| `LEADER` | Worker Process with config-write authority (w0 in unmanaged modes only) |
| `WORKER` | Worker Process with read-only config access (w1+ always; w0 in managed modes) |
| `CONFIG_HELPER` | Config Helper process serving a Worker Group |
| `SEARCH_COORDINATED_EXECUTOR` | Search coordinator process |
| `SEARCH_FEDERATED_EXECUTOR` | Search federated executor process |

`[GOTCHA]` The glossary value `'standalone'` is NOT a valid CRIBL_ROLE. Valid roles are
the five uppercase values above. `'standalone'` is a deployment type, not a role.
`[GOTCHA]` CRIBL_ROLE values are uppercase (`LEADER`, `WORKER`). The deployment mode
string `'master'` in cribl.yml maps to the leader role but is a different concept.

---

## 2. Key CRIBL_* Environment Variables

Variables with "no hardcoded default" means the application relies on deployment/container
setup to provide the value.

### Identity & Deployment

| Variable | Default | Notes |
|---|---|---|
| `CRIBL_HOME` | none | No hardcoded default; commonly `/opt/cribl` on-prem, varies in containers |
| `CRIBL_WORKER_ID` | auto-generated | Worker identifier; set by API Process at fork |
| `CRIBL_WORKER_LABEL` | `w0`, `w1`... | Human-readable WP label |
| `CRIBL_GROUP_ID` | none | Worker Group assignment |
| `CRIBL_ROLE` | none | One of: LEADER, WORKER, CONFIG_HELPER, SEARCH_COORDINATED_EXECUTOR, SEARCH_FEDERATED_EXECUTOR |

### API & Networking

| Variable | Default | Notes |
|---|---|---|
| `CRIBL_API_PORT` | 9000 | REST API server port |

### Worker Scaling

| Variable | Default | Notes |
|---|---|---|
| `CRIBL_MAX_WORKERS` | none | If set, overrides max WP count; if unset, uses license limit |
| `CRIBL_WORKER_COUNT` | 0 (unset) | When unset, count comes from config + CPU limit |
| `CRIBL_K8S_CPU_LIMIT` | none | K8s millicores; converted: `ceil(limit/1000)` |

### Distributed

| Variable | Default | Notes |
|---|---|---|
| `CRIBL_DIST_MASTER_URL` | none | Leader URL for workers to connect to |
| `CRIBL_OUTPOST_LISTENER_URL` | none | Overrides outpost.yml listener config |

### Edge-Specific

| Variable | Default | Notes |
|---|---|---|
| `CRIBL_EDGE` | '1' when Edge | Set to '1' in Edge process context |
| `CRIBL_EDGE_FS_ROOT` | `/hostfs` (container) or `/` | Host filesystem root for container/K8s Edge deployments |
| `CRIBL_K8S_POD` | none | K8s pod name for pod discovery |

### Debug & Logging

| Variable | Default | Notes |
|---|---|---|
| `CRIBL_DEBUG` | false | Enable debug logging verbosity |
| `CRIBL_LOG_LEVEL` | info | debug / info / warn / error |


---
Last updated: May 2026 | Cribl version: 4.x

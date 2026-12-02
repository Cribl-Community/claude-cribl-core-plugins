# Deployment Contexts — Applicability Matrix

Identify the user's deployment context before giving commands, API calls or config, and call out any capability that does not apply to it. This matrix is a starting point, not the source of truth: when an answer hinges on one cell (availability, licence tier, minimum version), confirm it in the official docs before stating it, and let the docs win if they disagree.

## The four contexts
1. **Cribl.Cloud** — Cribl-hosted Leader + Workers (optionally **hybrid** Workers the customer runs on-prem). Management plane = Organization/Workspace.
2. **Standalone (single-instance)** — one node is both control and data plane. No Leader/Worker split. Config path `$CRIBL_HOME/local/cribl/`.
3. **Distributed** — customer-managed Leader + Worker Nodes (on-prem or hybrid), driven by UI / API / SDK / Terraform.
4. **Distributed + classic GitOps** — distributed, plus the Stream GitOps feature: prod Leader is read-only, promotion via `POST /version/sync`. **On-prem only.**

## Capability applicability

| Capability | Cribl.Cloud | Standalone | Distributed | Distributed + GitOps |
|---|---|---|---|---|
| Sources/Destinations/Pipelines/Routes | Yes | Yes | Yes | Yes |
| Packs (build/import/export/upgrade) | Yes | Yes | Yes | Yes |
| Packs-from-Git (version + promote) | Yes | Yes (local repo) | Yes | Yes |
| Multiple Worker Groups / Fleets | Yes (Enterprise) | No (`default` only) | Yes (Enterprise) | Yes (Enterprise) |
| Commit | Yes | Yes (single call) | Yes | Yes |
| Deploy (Commit & Deploy) | Yes | N/A (no Workers to deploy to) | Yes | Yes (prod via `/version/sync`) |
| Remote Git repo | No (Cloud has no external remote) | Yes (Enterprise, on-prem) | Yes (Enterprise) | Yes (required) |
| Classic GitOps (`/version/sync`, prod read-only) | No | No | Optional | Yes (this IS the mode) |
| Cribl as Code — Terraform | Yes (all resources) | Yes (Workspace resources only) | Yes (Workspace resources only) | Yes (recommended migration target) |
| Cribl as Code — Python SDK / API | Yes (control + mgmt plane) | Yes (control plane) | Yes (control plane) | Yes (control plane) |
| RBAC (Members/Permissions) | Yes | No (all users admin) | Yes (Enterprise) | Yes (Enterprise) |
| Legacy Roles/Policies | No (Cloud uses Members/Perms) | Enterprise only | Enterprise only | Enterprise only |
| SSO/SAML/OIDC | Yes | Setup only, no group->role mapping | Yes (Enterprise) | Yes (Enterprise) |
| Leader HA / failover | Managed by Cribl | N/A | Yes (self-managed) | Yes (self-managed) |
| Collectors (scheduled/ad-hoc) | Yes | Yes | Yes (Leader-orchestrated) | Yes |
| Cribl Lake | Yes (Cloud only) | No | No | No |
| Cribl Search (search-in-place) | Yes (Cloud only) | No | No | No |
| Metrics in Search (Preview) | Yes (Cloud only) | No | No | No |
| Cribl Detect (Preview) | Yes (Cloud only) | No | No | No |
| Cribl Insights | Yes (Enterprise Cloud) | No | No | No |
| Cribl AI (Billy) | Yes (Cloud only) | No | No | No |
| Cribl Guard (PII detection) | Yes | Yes | Yes | Yes |
| Cribl Apps (App Platform) | Yes (Cloud only) | No | No | No |
| LLM Observability | Yes (Stream + Search) | Yes (Stream only) | Yes (Stream only) | Yes (Stream only) |
| MCP server (embedded, in Leader) | Yes | Yes (the single node is the Leader) | Yes (v4.19.0+) | Yes (v4.19.0+) |

## Context adaptation rules (apply to every answer)
- **Base URL / API host:** Cloud -> `https://${workspace}-${org}.cribl.cloud/api/v1`; on-prem/standalone -> `https://${hostname}:${port}/api/v1`. Group context adds `/m/${group}` (single-Group/standalone uses `default`).
- **Auth:** Cloud -> API Credential (Client ID/Secret) via `login.cribl.cloud/oauth/token` (24h). On-prem/standalone -> `POST /auth/login` (TTL per Auth token TTL).
- **Commit vs deploy:** Standalone = a single `POST /version/commit` (nothing to deploy). Distributed/Cloud = commit **then** deploy the Worker Group. GitOps prod = merge PR then `POST /version/sync`.
- **Grouping:** Standalone and non-Enterprise = the single `default` group only; do not instruct the user to create additional Worker Groups/Fleets.
- **RBAC/SSO:** On standalone or non-Enterprise, all users are admins and IdP group->role mapping is unavailable — say so instead of giving RBAC steps.
- **GitOps:** Only propose classic GitOps for on-prem distributed. For Cloud or standalone, route to Packs-from-Git or Terraform/SDK instead.
- **Lake:** Only available in Cribl.Cloud. Do not propose it elsewhere.
- **Detect / Insights / AI / Apps:** Cloud-only. Do not propose for on-prem or standalone.
- **Guard:** Available in all contexts (runs as a Pipeline Function on Worker Processes).
- **LLM Observability:** Stream-side (OTel Source + routing) works everywhere; Search-side analysis requires Cloud.
- **Terraform scope:** On-prem/standalone Terraform manages Workspace resources only (Sources, Destinations, Routes, Pipelines, Packs). Search, Lake, and Workspace-management are Cloud-only.
- **Config paths:** Standalone `$CRIBL_HOME/local/cribl/`; distributed Leader `$CRIBL_HOME/groups/<group>/local/cribl/` (Workers pull to `$CRIBL_HOME/local/cribl/`).

---
Based on Cribl 4.x.

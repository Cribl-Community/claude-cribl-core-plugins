# Cribl Cloud Context

Cribl.Cloud-specific terminology: org/workspace/tenant hierarchy, RBAC, billing, and
workspace resources.

This module focuses on product-facing Cribl.Cloud terminology.

Based on Cribl Cloud behavior as of version 4.21.x (validated November 2026).

---

## 1. Tenant / Org / Workspace Hierarchy

| Term | Type | Meaning |
|---|---|---|
| **organizationId** | UUID | Top-level billing entity. All workspaces and resources belong to an organization. |
| **tenantId** | UUID | Workspace-scoped isolation key. Each workspace has a unique tenantId. **Not the same as organizationId.** |
| **workspaceId** | Human-readable string | URL-safe workspace name. Format: `^[a-z0-9]*$` (lowercase alphanumeric only). Length: 4–41 chars. |
| **accountId** | UUID | Legacy alias for organizationId in some older APIs. Deprecated in favor of organizationId. |

`[GOTCHA]` `tenantId` ≠ `organizationId`. Logs frequently conflate these.
`tenantId` is workspace-scoped; `organizationId` is org-scoped. Always check context.
`[GOTCHA]` `workspaceId` must match `^[a-z0-9]*$` — hyphens, underscores, and uppercase
are rejected at the API boundary. Common source of provisioning failures.

`workspaceId` must be lowercase alphanumeric, between 4 and 41 characters.

---

## 2. Workspace Lifecycle

Cribl.Cloud workspaces pass through provisioning before they become available for use.
Availability states are tracked separately from the organization and tenant identifiers.

Terminal states: `AVAILABLE`, `AVAILABLE_DEGRADED`, `SUSPENDED`, `DELETED`.

`[GOTCHA]` Some provisioning states are transient and may not persist in application logs.
When a workspace appears stuck, verify the most recent lifecycle transition rather than
assuming the last visible state is current.

---

## 3. RBAC Roles

Roles operate at three scopes:

**Org-level roles**: `ORG_ADMIN`, `ORG_BILLING_ADMIN`, `ORG_USER_ADMIN`,
`ORG_AUDIT_VIEWER`, `ORG_MEMBER`

**Workspace-level roles**: `WORKSPACE_ADMIN`, `WORKSPACE_DEVELOPER`,
`WORKSPACE_OPERATOR`, `WORKSPACE_VIEWER`, `WORKSPACE_MEMBER`

**Product-level roles**: `STREAM_ADMIN`, `STREAM_DEVELOPER`, `EDGE_ADMIN`,
`EDGE_OPERATOR`, `LAKE_ADMIN`, `LAKE_VIEWER`

Access control relations are directional — reversed relations do not imply access.
`[GOTCHA]` Directionality failures can look like missing permissions with no obvious error.
When debugging RBAC issues, verify the relation direction, not just its existence.

---

## 4. Authentication

| Component | Description |
|---|---|
| Identity provider | Single sign-on entry point for Cribl.Cloud users |
| Custom claims | `criblId`, `organizationId`, `roles[]`, `workspaceIds[]`, `groups[]` |
| `criblId` | Custom claim used for audit trails and RBAC lookups |

`[GOTCHA]` If custom claims are missing, check identity claim-mapping configuration.
Claims are injected at login time; existing sessions won't pick up claim changes until re-login.

---

## 5. Billing

| Category | Description |
|---|---|
| **Products** | Stream, Edge, Lake, Search, Detect, Insights, Guard, AI, Apps, Cloud platform, Support |
| **Billing dimensions** | Ingestion volume (GB), storage (GB), compute (node-hours), workspace count |
| **Invoice States** | DRAFT → ISSUED → PAID |

---

## 6. Workspace Resources

| Resource | Type | Billing |
|---|---|---|
| **Worker Group** | Stream compute | Per-node-hour |
| **Search Fleet** | Managed search cluster | Per-node-hour |
| **Fast Search** | Managed search cluster | Per-node-hour |
| **Local Search** | Workspace-local search storage | Per-GB-month |
| **Cribl Lake Bucket** | Object storage | Per-GB-month |
| **Insights** | Monitoring/analytics metrics | Per-usage |
| **Detect** | Security detection compute | Per-usage |
| **Guard** | Sensitive-data detection | Per-usage |

`[GOTCHA]` Fast Search and Search Fleet are distinct resources. Customers frequently
confuse them. Check the product slug in billing events to distinguish which is in use.

---

## 7. Isolation

Workspace resources are isolated from one another.

`[GOTCHA]` Connectivity restrictions between isolated resources can produce timeouts rather
than explicit errors. If a component cannot reach another, verify the isolation boundary
before assuming a service-side failure.

---

## 8. Cribl.Cloud Government (FedRAMP)

A regulated deployment option for government workloads. Separate environment with
compliance controls. Same product capabilities as commercial Cloud but with additional
security/audit requirements.

`[GOTCHA]` FedRAMP/Government Cloud is a separate environment — not all features may be
available at the same version as commercial Cloud. Check release notes for availability.

---
Last updated: November 2026 | Cribl version: 4.21.x

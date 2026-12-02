# Cribl Search & Lake Context

KQL operators, compute engines, Lake architecture, error classes.

This module focuses on product-facing Search and Lake terminology.

Based on Cribl Search/Lake behavior as of version 4.21.x (validated November 2026).

---

## 1. Compute Engines

| Engine | Description | Status |
|---|---|---|
| `v1` | Legacy managed compute | Deprecated; rarely used |
| `v2` | Current distributed compute | Primary engine for federated queries |
| `lakehouse` | Managed Lake compute + storage | Requires Lake provisioning |
| `local` | Local development engine | Development only |
| `federated_v2` | Next-gen federated compute | Faster queries, Datatypes v2, DDSS/SmartStore support |

Compute engine is selected per-query based on the dataset and configuration.

---

## 2. KQL

Cribl Search uses KQL. Not all operators are supported. The following are confirmed
supported in Cribl Search.

### Data-Generating Operators

| Operator | Description |
|---|---|
| `search` | Full-text search; supports `in (dataset)` clause |
| `find` | Field-based search; supports `where` clause and field projection |
| `print` | Generate synthetic rows (testing) |
| `externaldata` | Load from external data source |
| `cribl` | Cribl-specific extensions |
| `range` | Generate numeric range rows |
| `dataset` | Reference a named dataset (implicit data source) |

### Data-Consuming Operators (confirmed)

| Operator | Description |
|---|---|
| `where` | Filter rows by expression |
| `project` | Select/rename columns (`project-smart` auto-selects relevant fields) |
| `project-away` | Exclude columns |
| `project-rename` | Rename columns |
| `extend` | Add computed columns |
| `summarize` | Aggregate by group (`summarize agg=func() by groupCol`) |
| `sort` | Order rows |
| `limit` | Restrict row count |
| `top` | Get top N rows by value |
| `distinct` | Remove duplicate rows |
| `dedup` | Remove consecutive duplicates |
| `count` | Count rows |
| `join` | Join two datasets (inner/left/right) |
| `union` | Combine datasets |
| `pivot` | Pivot rows to columns |
| `render` | Render visualization |
| `mv-expand` | Expand multi-valued columns |
| `lookup` | Lookup from reference table |
| `export` | Export results to destination |
| `send` | Send results to destination |
| `eventstats` | Add aggregated column to each row |
| `timestats` | Time-based aggregation |
| `extract` | Extract fields via regex |
| `centralize` | Force coordinator pipeline |

### Dot Commands

| Command | Description |
|---|---|
| `.show objects` | List objects in dataset |
| `.show queries` | List running/queued queries |
| `.cancel query` | Cancel specific query by ID |
| `.show stats` | Show queue statistics |
| `.show compute` | Show compute allocation |
| `.scale` | Enable/disable compute scaling |
| `.collect metadata` | Trigger metadata collection job |
| `.generate stats` | Generate timeline/field stats |

---

## 2a. Metrics in Search (Preview)

Cribl Search now supports ingesting and querying **metrics** alongside logs:
- Ingest Prometheus, OpenTelemetry (OTel), and Datadog metrics
- **Metrics Explorer** with PromQL support for interactive metric querying
- **Metrics catalog** for metric name discovery and browsing
- **Grafana-compatible endpoint** — migrate existing Grafana dashboards and alerting rules
  directly to Cribl Search
- **Monitors & alerts** on metric conditions (thresholds, anomalies)

`[GOTCHA]` Metrics in Search is Preview. PromQL coverage may not be 100% — test complex
queries before migrating production Grafana dashboards.

---

## 2b. Federated Search v2

Next-generation federated query engine with significant performance and format improvements:
- **Datatypes v2** — new schema system replacing v1; closer-to-data filtering and parsing
- Natively supports Splunk **DDSS** and **SmartStore** partitioning
- Supports Parquet, NDJSON, CSV, and Journal formats
- Faster query execution via improved predicate pushdown and partition pruning

`[GOTCHA]` Datatypes v1 and v2 are not interchangeable. DDSS Lake Datasets pair with
a Splunk Journal Datatype on Datatypes v2.

---

## 2c. New Federated Backends

Cribl Search now federates queries to additional external data sources:

| Backend | Type |
|---|---|
| ClickHouse | Database |
| OpenSearch | Search engine |
| Prometheus | Metrics store |
| Snowflake | Data warehouse |
| Microsoft Graph API | Cloud API |
| Azure Data Explorer | Analytics |
| Zoom | Cloud API |
| Okta | Identity API |
| Generic HTTP API | Any REST endpoint |

---

## 3. Search Job Status

| Status | Meaning |
|---|---|
| `new` | Created, not started |
| `running` | Actively executing |
| `completed` | Finished successfully; results available |
| `failed` | Error occurred |
| `canceled` | User-cancelled |
| `queued` | Waiting for resources |

---

## 4. Search Error Categories

Error categories returned in search job failures:

| Category | Meaning |
|---|---|
| `UNSUPPORTED` | Feature/operator not supported |
| `INTERNAL_ERROR` | Unexpected internal failure |
| `INTERNAL_SERVICE_ERROR` | Internal dependency failure |
| `EXTERNAL_SERVICE_ERROR` | User's data source failure |
| `RESOURCE_LIMIT_ERROR` | Memory/CPU/result size quota exceeded |
| `TIMEOUT_ERROR` | Query exceeded max duration |
| `QUERY_CANCELLED_ERROR` | User clicked cancel |
| `QUERY_EXECUTION_ERROR` | Runtime execution failure |
| `USER_CONFIG_ERROR` | Invalid dataset/datasource configuration |
| `USER_QUERY_ERROR` | Invalid KQL syntax |

---

## 5. Lake Architecture

**Cribl Lake** — Cribl.Cloud-only long-term storage. Receives data via Stream (Cribl Lake
Destination) or the new **Cribl Search Destination** (sends logs/metrics directly to Search;
no double-billing within the same org), stores in open formats, and integrates with Search
for in-place querying.

### Dataset Formats (DDSS / open)

| Format | Description |
|---|---|
| `NDJSON` | Newline-delimited JSON (one object per line) |
| `Parquet` | Columnar; efficient for analytics |
| `DDSS` | Splunk Dynamic Data Self Storage archives, written by Splunk Cloud through the Lake *Splunk Cloud Self Storage* source |
| `Delimited` | CSV/TSV with configurable delimiter |

### Retention & Lakehouse TTL

**Lake Dataset retention**: 1 day–10 years (3,650 days) supported.
**Lakehouse accelerated cache TTL**: 1–365 days.
`[GOTCHA]` The 3,650-day limit applies to *Lake Dataset* storage retention. The *Lakehouse
cache layer* is capped at 365 days. These are different things. Lakehouse accelerates
queries against cached data; the underlying Lake Dataset can persist much longer.

Constants:
- Lakehouse cache TTL: 1–365 days (not 3,650 — that limit is for Lake Dataset storage)

### Key Lake Concepts

| Term | Meaning |
|---|---|
| **Dataset** | Named collection of data within Lake; can span multiple storage locations |
| **LakeDataset** | Dataset instance tracking retention, acceleration, format |
| **Accelerated Dataset** | Dataset with indexed fields for faster queries |
| **Lakehouse** | Accelerated cache layer for faster Lake queries; distinct from the Lake storage itself |
| **Direct Access** | HTTP ingest endpoint for Lake; accepts supported HTTP ingest clients |
| **Replay** | Collector Source in Stream that re-ingests data from Lake |
| **BYOS** | Bring Your Own Storage — customer-provided object storage backing a Lake Dataset |
| **Manifest Mode** | Uses object inventory listings for faster object enumeration |
| **Cribl Search Destination** | New Stream destination that sends logs/metrics to Search directly |
| **Search Sources** | 12+ source types that feed Lakehouse directly (Cribl HTTP, Datadog Agent, Elasticsearch API, OTel, Prometheus Remote Write, Raw HTTP/TCP, Splunk HEC/TCP, Syslog, WEF, Wiz Webhook) |

`[GOTCHA]` In-Lake Lakehouses are being deprecated in favor of Cribl Search lakehouse
engines. Plan new accelerations on Search lakehouse engines; existing in-Lake Lakehouses
continue to function.

---

## 6. Search Storage Tiers

| Tier | Storage | Use Case |
|---|---|---|
| **Hot** | SSD | Recent data; high query performance |
| **Warm** | HDD | Older data; moderate performance |
| **Cold** | Object storage | Archived data; infrequent access |
| **Cache Lane** | Accelerated cache | Lakehouse accelerated layer |

---

## 7. Search Operational Limits

Search has internal limits to protect stability. Key behavioral implications:
- Individual search tasks have a max data size (single-digit MB range)
- Per-task in-memory buffering is capped (tens of thousands of rows)
- Partial metadata lookback is limited to 24 hours
- Per-dataset task concurrency is capped
- Metadata collection has a concurrency ceiling
- Large artifacts are processed via streaming rather than full memory load

When queries hit these limits, they may return partial results or
`RESOURCE_LIMIT_ERROR` errors. Splitting queries by time range or dataset often resolves this.

---
Last updated: November 2026 | Cribl version: 4.21.x

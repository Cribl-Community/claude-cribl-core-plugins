# Playbook: Search & Lake Issues

## Symptoms

**User-language reports:**
- "Search query is failing / timing out"
- "Search returns no results"
- "Resource limit error"
- "Dataset not found / not accessible"
- "Lake data not appearing in Search"
- "Query is slow"

**Technical manifestation:**
- Search error category messages in logs
- Query status stuck in `queued` or `running`
- `TIMEOUT_ERROR` — query exceeded max duration
- `RESOURCE_LIMIT_ERROR` — memory/CPU/result size quota exceeded
- `USER_QUERY_ERROR` — KQL syntax errors
- Dataset enumeration returning empty results

## Immediate Checks (First 5 Minutes)

1. **Error category** — What error category is reported?
   - `USER_QUERY_ERROR` = KQL syntax problem (fix the query)
   - `TIMEOUT_ERROR` = Query too slow (optimize or increase timeout)
   - `RESOURCE_LIMIT_ERROR` = Quota exceeded (reduce scope or increase resources)
   - `EXTERNAL_SERVICE_ERROR` = Data source unreachable (check connectivity)
   - `USER_CONFIG_ERROR` = Dataset/datasource misconfigured

2. **Query status** — What state is the query in?
   - `queued` = Waiting for compute resources (capacity issue)
   - `running` = Executing (may timeout)
   - `failed` = Check error message for details
   - `canceled` = User or system cancelled

3. **Compute engine** — Which engine is being used?
   - `v2` = Federated (queries external sources directly)
   - `lakehouse` = Managed Lake compute + cache
   - Check if the correct engine is selected for the dataset type

4. **Data existence** — Does the data exist in the expected location?
   - Use `.show objects` to verify dataset contents
   - Check time range — is data within retention period?

5. **Scope** — All queries failing or specific ones?
   - All = Compute infrastructure issue
   - Specific = Query or dataset-specific problem

## Investigation Flow

### Step 1: Classify by Error Category

| Category | Meaning | First Action |
|---|---|---|
| `USER_QUERY_ERROR` | Invalid KQL syntax | Review query, check for unsupported operators |
| `TIMEOUT_ERROR` | Query ran too long | Narrow time range, reduce data volume, simplify query |
| `RESOURCE_LIMIT_ERROR` | Exceeded memory/CPU/result quota | Reduce result set, use `limit`, summarize earlier |
| `EXTERNAL_SERVICE_ERROR` | External data source problem | Check connectivity to the data source |
| `INTERNAL_SERVICE_ERROR` | Internal dependency failure | Check compute health, retry |
| `USER_CONFIG_ERROR` | Dataset/datasource misconfigured | Verify dataset configuration |
| `UNSUPPORTED` | Operator/feature not supported | Check Cribl Search KQL compatibility |
| `QUERY_EXECUTION_ERROR` | Runtime execution failure | Check data format compatibility |

### Step 2: Missing Results Investigation

If the query completes but returns fewer/no results:

1. **Check upstream operators** — `distinct`, `summarize`, `top`, `limit` reduce rows
   - These operators legitimately reduce result count
   - Sink operators do NOT enforce caps — if results are missing, look upstream

2. **Check time range** — Is the query searching the correct time window?
   - Lake data may not be immediately available after ingestion
   - Check dataset retention — data beyond retention period is gone

3. **Check dataset scope** — Is the query pointing to the right dataset?
   - `search in (dataset_name)` — verify the dataset name
   - For Lake: verify data format matches expectations (NDJSON, Parquet, DDSS)

4. **Check metadata** — Is metadata current?
   - Run `.collect metadata` if metadata is stale
   - Metadata drives object enumeration; stale metadata = missed objects

### Step 3: Timeout Investigation

If queries are timing out:

1. **Narrow the time range** — Reduce data volume scanned
2. **Check data volume** — How much data is being processed?
   - Each search task has a max data size (single-digit MB)
   - Per-task row buffering is capped (tens of thousands)
   - Per-dataset task concurrency is limited
3. **Simplify the query** — Remove expensive operations:
   - Cross-dataset joins
   - Large `mv-expand` operations
   - Complex regex in `extract`
   - High-cardinality `summarize` groupings
4. **Check compute resources** — Are enough executors available?
   - Metadata collection has a concurrency ceiling

### Step 4: Resource Limit Investigation

If hitting resource limits:

1. **Add `limit` earlier in the query** — Reduce rows processed
2. **Use `project` to select only needed columns** — Reduce memory per row
3. **Use `summarize` to aggregate** — Reduce result set size
4. **Break into smaller queries** — Reduce time range per query
5. **Check result size** — Very large result sets may need streaming download

### Step 5: Lake-Specific Issues

| Issue | Check | Resolution |
|---|---|---|
| Data not in Lake | Stream output to Lake configured? | Verify Cribl Lake destination in Stream |
| Wrong format | Expected Parquet but got NDJSON | Check dataset format configuration |
| Stale accelerated cache | Query returns old data | Check Lakehouse cache TTL, force refresh |
| Retention expired | Data beyond retention period | Data is gone; adjust retention for future |
| BYOS access issue | Can't read customer storage | Verify storage credentials and permissions |

Lakehouse cache TTL: max 365 days
Lake Dataset retention: max 3,650 days (10 years)
These are different — Lakehouse accelerates queries, Lake stores the data.

## Common Root Causes

### 1. KQL Syntax Error
- **Manifestation:** `USER_QUERY_ERROR` immediately on query submission
- **Resolution:** Fix KQL syntax; check for unsupported operators (see CONTEXT-SEARCH-LAKE.md § KQL)

### 2. Query Too Broad
- **Manifestation:** `TIMEOUT_ERROR` or `RESOURCE_LIMIT_ERROR`
- **Resolution:** Narrow time range, add filters earlier in pipeline, use `limit`

### 3. Stale Metadata
- **Manifestation:** Query returns no results but data exists in storage
- **Resolution:** Run `.collect metadata` to refresh object enumeration

### 4. Compute Resource Exhaustion
- **Manifestation:** Queries stuck in `queued` state, long wait times
- **Resolution:** Wait for other queries to complete, increase compute resources, reduce concurrent queries

### 5. Data Source Connectivity
- **Manifestation:** `EXTERNAL_SERVICE_ERROR` for federated queries
- **Resolution:** Verify network path to external source, check credentials, verify source is available

### 6. Dataset Format Mismatch
- **Manifestation:** `QUERY_EXECUTION_ERROR` with parsing errors
- **Resolution:** Verify dataset format setting matches actual data format on storage

## Resolution Steps

### For syntax errors:
1. **Check operator support** — Verify the operator is in the supported KQL list
2. **Check column names** — Verify fields exist in the dataset
3. **Test incrementally** — Build query step by step, validating each pipe stage

### For timeouts:
1. **Reduce time range** — Start with last hour, expand if successful
2. **Add `where` early** — Filter rows before expensive operations
3. **Use `project`** — Select only needed columns
4. **Avoid cross-dataset joins** on large datasets
5. **Check if Lakehouse acceleration** would help (caches frequently-queried data)

### For resource limits:
1. **Add `limit N` clause** — Cap result set size
2. **Use `summarize`** — Aggregate before returning
3. **Break into multiple queries** — Smaller chunks stay within limits
4. **Use `project-away`** — Remove unneeded columns to reduce memory

### For missing data:
1. **Verify data path** — Stream → Lake Destination → Lake Storage → Search Dataset
2. **Check retention** — Is data still within retention period?
3. **Refresh metadata** — `.collect metadata`
4. **Check format** — Does dataset format match stored data?

## Prevention

- **Set appropriate timeouts** — Based on expected query complexity
- **Use Lakehouse acceleration** for frequently-queried datasets
- **Monitor compute utilization** — Scale before hitting capacity
- **Document supported KQL operators** — Prevent syntax errors
- **Set up metadata collection schedule** — Keep enumeration current
- **Right-size retention** — Balance between storage cost and data availability
- **Use `limit` in exploratory queries** — Prevent accidental resource exhaustion

## Related Context

- See CONTEXT-SEARCH-LAKE.md (full KQL reference, error categories, Lake architecture)
- See CONTEXT-CORE.md § Product Lines → Cribl Search, Cribl Lake
- docs.cribl.io: Cribl Search, KQL Reference, Cribl Lake, Datasets (version-dependent)

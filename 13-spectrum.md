# Querying the S3 data lake from Redshift: Spectrum on RA3, the integrated engine on RG and Serverless

Redshift can run SQL on files in Amazon S3 without loading them, through external schemas and external tables registered in the AWS Glue Data Catalog. The SQL is the same on every deployment type. What differs is **which engine scans S3 and how you pay for it**:

- **RA3 provisioned:** the scan runs on **Redshift Spectrum**, a separate AWS-managed fleet outside your cluster, billed **per TB scanned**.
- **RG provisioned and Serverless:** the scan runs on an **integrated data lake query engine** on your own nodes or RPUs. There is **no per-TB fee**. You pay only for the compute time you already pay for.

---

## 1. Big picture

A data lake query uses three parts:

1. **Data files in S3**, ideally Parquet or Iceberg, partitioned by the columns you filter on.
2. **A catalog** (Glue Data Catalog, optionally governed by Lake Formation, or a Hive metastore) that holds the table definitions and partitions.
3. **A Redshift warehouse** with an external schema that points at a catalog database. The warehouse can join external tables with its own local tables in one query.

### Terminology: "Spectrum" means two things

| Meaning | RA3 | RG | Serverless |
|---|---|---|---|
| The **SQL feature**: `CREATE EXTERNAL SCHEMA`, external tables, partitions, the docs section called "Redshift Spectrum" | Yes | Yes | Yes |
| The **separate scan fleet** and its per-TB charge | Yes | No | No |

When people say "Serverless doesn't need Spectrum", they mean the second row. You still write the same external-schema SQL on Serverless and RG.


---

## 2. How a data lake query runs

### RA3 + Spectrum

1. The leader node plans the query and reads table and partition metadata from Glue.
2. It prunes partitions that don't match the `WHERE` clause.
3. It sends the S3 part of the plan to the **Spectrum fleet**, which can scale to thousands of instances on its own.
4. The fleet reads the files and applies filters, `GROUP BY`, aggregates, `LIKE` and string functions. `DISTINCT` and `ORDER BY` are not pushed down.
5. Only the filtered and pre-aggregated rows return to the compute nodes, which do joins with local tables, the final aggregation and sorting.

### RG and Serverless: integrated engine

Steps 1 and 2 are the same. The nodes (RG) or RPUs (Serverless) then read the S3 files themselves and do all the work. Nothing runs outside your cluster or workgroup.

AWS notes that RG can be **slower than RA3 + Spectrum** for some lake queries, because Spectrum scales separately with dedicated compute. The documented fix is to add RG nodes or move to a larger RG size. Serverless scales RPUs up to MaxRPU instead.

### Is S3 data loaded into the warehouse?

No. S3 data passes through compute but isn't stored in Redshift.

| Question | RA3 + Spectrum | RG | Serverless |
|---|---|---|---|
| Where do the raw files get read? | Spectrum fleet | Your nodes | Your RPUs |
| What reaches your compute? | Filtered, pre-aggregated rows | All rows read from S3, then filtered on the nodes | Same as RG |
| Memory and temp disk | Intermediate rows use node memory and spill to temporary disk space for the length of the query | Same | Same |
| Written to Redshift Managed Storage (RMS)? | No | No | No |
| Storage charge for queried data | None | None | None |

S3 data only lands in Redshift when you put it there: `COPY`, `INSERT INTO local_table SELECT ... FROM external_table`, a **materialized view** on an external table, or the result cache for repeated identical queries.

---

## 3. RA3 vs RG vs Serverless

| Dimension | RA3 + Spectrum | RG provisioned | Serverless |
|---|---|---|---|
| Engine that scans S3 | Spectrum fleet, outside your VPC | Integrated engine on the cluster nodes, inside your VPC | Integrated engine on the workgroup RPUs, inside your VPC |
| Lake scan fee | **USD 5.00 per TB** scanned in Singapore, rounded up to the next MB, 10 MB minimum per query. DDL and failed queries are free | None | None |
| Compute you pay for | Node-hours, unchanged by lake queries | Node-hours. Lake queries share CPU and memory with warehouse queries | RPU-seconds while queries run, 60-second minimum. Big scans run longer or scale RPUs |
| Scan capacity | Scales apart from the cluster | Fixed: add nodes or use a larger size | Scales automatically up to MaxRPU |
| S3 bucket in another Region | Not supported. Bucket and cluster must be in the same Region | Supported, with inter-Region data transfer charges | Supported, with inter-Region data transfer charges |
| Enhanced VPC routing (EVR) | Needs S3 gateway and Glue interface endpoints, but the scan traffic from the fleet to S3 still doesn't pass through your VPC and isn't in VPC flow logs | Same endpoints. S3 and Glue traffic flows through them from inside your VPC | Same as RG |
| Bucket policy that allows only specific VPC endpoints | Can't read the bucket. Restrict by principal instead | Can read it with EVR on | Can read it with EVR on |
| Cost guardrails | Usage limit on `spectrum` / `data-scanned` (TB per day, week or month). QMR rule on `spectrum_scan_size_mb` | Node count, pause and resume, QMR on execution time | MaxRPU, Max RPU-hours usage limit, QMR on `max_query_execution_time` |
| External table SQL | Same | Same | Same |

Sources: [Querying your data lake](https://docs.aws.amazon.com/redshift/latest/gsg/data-lake.html), [Spectrum limitations](https://docs.aws.amazon.com/redshift/latest/dg/c-spectrum-considerations.html), [Data lake tables with EVR](https://docs.aws.amazon.com/redshift/latest/mgmt/spectrum-enhanced-vpc.html).

### Scenarios

- **24/7 BI cluster with heavy local workload and a few ad-hoc history queries a week.** RA3 with reserved nodes is fine. The scan fee stays small if the lake is Parquet and partitioned. Moving to RG removes the fee.
- **24/7 cluster where most queries join with lake or Iceberg tables.** Choose RG. Size it for the lake scans as well, because they now use your nodes.
- **Nightly ELT plus BI during office hours, 10 years of history in S3 read monthly.** Choose Serverless. Idle hours cost nothing and monthly history scans have no separate bill.
- **Analysts running unbounded queries on raw CSV.** On RA3, set a Spectrum usage limit with `disable` as the breach action. On Serverless, set MaxRPU and a Max RPU-hours limit. On any deployment, convert the CSV to Parquet.
- **Data in an S3 bucket in another Region.** Use RG or Serverless, or copy the data into a same-Region bucket if you read it often, since transfer is charged on every query.

---

## 4. Cost

### What is billed

| Charge | RA3 + Spectrum | RG | Serverless |
|---|---|---|---|
| Spectrum fleet servers | Not billed as servers. The scan fee covers them | Not used | Not used |
| Bytes scanned in S3 | USD 5.00 per TB | None | None |
| Compute | Node-hours | Node-hours | RPU-hours at USD 0.45, per second |
| S3 storage and requests (GET, LIST) | Standard S3 rates | Same | Same |
| Glue Data Catalog | Standard Glue rates (objects stored and requests, after the free tier) | Same | Same |
| KMS, for KMS-encrypted data | Standard KMS rates | Same | Same |
| Data transfer, same Region | None | None | None |
| Data transfer, other Region | Not possible | Inter-Region transfer rate | Inter-Region transfer rate |

### Cost of loading versus querying

| Action | Cost |
|---|---|
| Query an external table | Compute time, plus the per-TB fee on RA3. No storage charge |
| `COPY` from S3 into a local table | Compute time. Then RMS at USD 0.0261 per GB-month |
| `INSERT INTO local SELECT ... FROM external` | Compute time, plus the per-TB fee on RA3. Then RMS |
| Materialized view on an external table | Compute to create and refresh, plus RMS for the stored result. Refresh scans S3 again (per-TB fee on RA3) |

### Worked example: same workload on each deployment (Singapore, on-demand, 30 days)

5 TB of Parquet in S3. Lake queries scan 20 TB per month. RA3 and RG run 2 nodes for 720 hours. Serverless runs 8 RPU for 120 active hours (4 hours a day).

| | RA3 + Spectrum | RG provisioned | Serverless |
|---|---|---|---|
| Compute | 2 × 0.652 × 720 = 938.88 | 2 × 0.4564 × 720 = 657.22 | 8 × 120 × 0.45 = 432.00 |
| Lake scan | 20 × 5.00 = 100.00 | 0.00 | 0.00 (inside RPU-hours) |
| S3 storage | 5,120 GB × 0.025 = 128.00 | 128.00 | 128.00 |
| **Total USD per month** | **1,166.88** | **785.22** | **560.00** |

S3 requests, Glue and RMS for local tables are left out. The Serverless row assumes the workgroup stays at base capacity. If lake scans push it above 8 RPU, the extra RPU-hours are billed at the same rate.

### File layout drives cost on every deployment

Same query, 1 TB of order history (20 columns, 60 monthly partitions, about 4:1 compression), run 100 times a day for 30 days on RA3:

| Layout | Scanned per run | Per run (USD) | Per month (USD) |
|---|---|---|---|
| CSV, no partitions | 1 TB | 5.00 | 15,000.00 |
| GZIP CSV | 0.25 TB | 1.25 | 3,750.00 |
| Parquet, all partitions, 2 columns read | 25.6 GB | 0.125 | 375.01 |
| Parquet, 1 partition, 2 columns read | 0.43 GB | 0.002 | 6.25 |

On RG and Serverless there is no per-TB fee, but the same ratios apply to scan work. A raw CSV lake slows other workloads on RG and raises the RPU bill on Serverless.

---

## 5. Spectrum vs Athena

Both run SQL on S3 through the Glue Data Catalog. Spectrum is a feature inside a Redshift warehouse. Athena is a standalone serverless service that needs no warehouse.

| Dimension | Redshift data lake queries (Spectrum / integrated engine) | Amazon Athena |
|---|---|---|
| Needs a Redshift warehouse | Yes | No |
| Engine | Redshift's optimizer and engine | Engine v3 (Trino), DuckDB engine (preview), Apache Spark for notebooks |
| Join with warehouse tables | Native, in one query | Only through a federated connector (Lambda), slower and billed extra |
| Pricing in Singapore | RA3: USD 5.00 per TB plus node-hours. RG and Serverless: compute only | Engine v3: USD 5.00 per TB, 10 MB minimum, or Capacity Reservations at USD 0.37 per DPU-hour. Spark: USD 0.45 per DPU-hour. DuckDB (preview): USD 0.35 per DPU-hour in the us-east-1 example |
| Workload control | WLM, query monitoring rules, usage limits | Workgroups with per-query and per-workgroup data limits |
| Writes to the lake | `UNLOAD`, `CREATE EXTERNAL TABLE AS`, `INSERT` into external tables, Iceberg writes | CTAS, `INSERT INTO`, Iceberg `MERGE`, `UPDATE`, `DELETE` |
| Best at | Warehouse plus lake queries | Ad-hoc lake queries, log analysis, teams without a warehouse |

**Scenarios:**
- **Security team queries CloudTrail and VPC Flow Logs a few times a week.** Athena. No warehouse to run.
- **BI joins 5 years of sales history in S3 with current customer and product tables in Redshift.** Redshift. One engine, no data movement.
- **Both teams use the same lake.** Both engines, one copy of the data, shared Glue tables.

---

## 6. Use cases and patterns

| Pattern | When to use it |
|---|---|
| **Hot/cold tiering** | Keep recent months in local tables and history in S3. Expose both with one late-binding view |
| **Big fact in S3, small dimensions local** | AWS's own recommendation. The lake scan filters the fact, and the join with small local dimensions is cheap |
| **Shared lake** | Athena, EMR, Glue, SageMaker and several Redshift warehouses read the same files. Catalog changes are visible to all at once |
| **Explore before ingesting** | Query a new raw dataset to decide whether it's worth a `COPY` pipeline |
| **ELT from the lake** | `INSERT INTO local SELECT ... FROM lake.raw` transforms in SQL |
| **Write back to the lake** | `UNLOAD ... FORMAT AS PARQUET PARTITION BY`, `CREATE EXTERNAL TABLE AS`, or `INSERT` into an external table, so other engines can read Redshift results |
| **Open table formats** | Read and write Apache Iceberg; read Hudi and Delta Lake. See [10-iceberg.md](10-iceberg.md) |
| **Materialized view over the lake** | A dashboard reads the same lake data many times a day. The view stores the result in RMS and refreshes incrementally in many cases |

### Hot/cold tiering

```sql
-- Hot: current month in RMS. Cold: history in S3, partitioned by order_month.
CREATE VIEW sales.order_lines_all AS
SELECT order_id, product_id, amount, order_month FROM public.order_lines_current
UNION ALL
SELECT order_id, product_id, amount, order_month FROM lake.order_lines
WITH NO SCHEMA BINDING;   -- required for views that reference external tables

-- Filter on order_month so the S3 side prunes partitions.
SELECT p.category, SUM(l.amount)
FROM sales.order_lines_all l
JOIN public.products p ON p.product_id = l.product_id
WHERE l.order_month BETWEEN '2025-01' AND '2026-11'
GROUP BY 1;
```

To age data out of the hot tier, `UNLOAD` the oldest month to the lake path as Parquet, add the partition, then delete it from the local table.

```sql
UNLOAD ('SELECT order_id, product_id, amount, order_month
         FROM public.order_lines_current WHERE order_month = ''2026-10''')
TO 's3://<bucket>/lake/order_lines/'
IAM_ROLE default
FORMAT AS PARQUET
PARTITION BY (order_month);

ALTER TABLE lake.order_lines ADD IF NOT EXISTS
  PARTITION (order_month = '2026-10')
  LOCATION 's3://<bucket>/lake/order_lines/order_month=2026-10/';
```

### Materialized view over the lake

```sql
CREATE MATERIALIZED VIEW mv_monthly_product_sales AS
SELECT order_month, product_id, SUM(amount) AS revenue, COUNT(*) AS lines
FROM lake.order_lines
GROUP BY 1, 2;

REFRESH MATERIALIZED VIEW mv_monthly_product_sales;
```

Refresh behaviour to know:
- Refresh is incremental on Iceberg tables after `INSERT`, `DELETE`, `UPDATE` or compaction.
- On standard (non-Iceberg) lake tables, a view **with aggregation** falls back to a full recompute after files are deleted or overwritten in S3.
- Redshift doesn't create automatic materialized views from queries on external tables, and automatic query rewrite works only for views on Iceberg tables.
- Lake Formation permission changes are **not** checked when someone queries the view. If you revoke access to the lake table, also revoke access to the view.

### Anti-patterns

- Dashboards scanning the same lake data many times a day. Load it or build a materialized view.
- Small, frequent updates. External tables don't support `UPDATE` or `DELETE`; use Iceberg or local tables.
- Raw CSV or JSON with thousands of small files.
- Queries that rely on `DISTINCT` or `ORDER BY` over huge external tables. Neither is pushed down, so all the rows come back to your compute first.
- Large dimensions in S3 that are joined on every query.

---

## 7. Setup

The SQL is the same on RA3, RG and Serverless.

### 7.1 IAM role

Attach a role to the cluster or namespace (or set it as the default role) with:
- `s3:GetObject` and `s3:ListBucket` on the lake prefixes only. Add `s3:PutObject` only if you write back with `UNLOAD` or `INSERT`.
- Glue read actions (`glue:GetDatabase`, `glue:GetTable`, `glue:GetTables`, `glue:GetPartitions`) on the lake databases. Add create and update actions only if Redshift creates tables or partitions.
- A trust policy that allows only `redshift.amazonaws.com` to assume it.

On RA3, don't block S3 presigned URLs. Spectrum uses one per file, valid for 1 hour. If a bucket policy checks `s3:signatureAge`, allow at least 3,600,000 ms.

### 7.2 External schema and table

```sql
CREATE EXTERNAL SCHEMA lake
FROM DATA CATALOG
DATABASE 'retail_lake'
IAM_ROLE default
CREATE EXTERNAL DATABASE IF NOT EXISTS;

CREATE EXTERNAL TABLE lake.order_lines (
  order_id    BIGINT,
  product_id  INT,
  quantity    INT,
  amount      DECIMAL(12,2)
)
PARTITIONED BY (order_month VARCHAR(7))
STORED AS PARQUET
LOCATION 's3://<bucket>/lake/order_lines/'
TABLE PROPERTIES ('numRows' = '1200000000');

ALTER TABLE lake.order_lines ADD IF NOT EXISTS
  PARTITION (order_month = '2026-11')
  LOCATION 's3://<bucket>/lake/order_lines/order_month=2026-11/';
```

If a Glue crawler or another engine already registered the tables, only the `CREATE EXTERNAL SCHEMA` is needed.

### 7.3 Permissions

Without Lake Formation, permissions are granted on the **external schema**, not on individual external tables. Users also need `TEMP` on the database.

```sql
GRANT USAGE ON SCHEMA lake TO ROLE analyst;
GRANT TEMP ON DATABASE dev TO ROLE analyst;
```

For table-, column- or row-level control, register the lake with Lake Formation and grant there.

### 7.4 Check the setup

```sql
SELECT schemaname, tablename, location FROM svv_external_tables WHERE schemaname = 'lake';
SELECT * FROM svv_external_partitions WHERE tablename = 'order_lines' LIMIT 5;
```

BI tools that read `PG_TABLE_DEF` or `information_schema` don't see external tables. Point them at `SVV_EXTERNAL_TABLES` and `SVV_EXTERNAL_COLUMNS`.

---

## 8. Best practices

### Data layout (largest effect on cost and speed)

1. Store files as **Parquet or ORC**, compressed. Columnar files let the engine read only the columns the query needs.
2. **Partition by the most common filters**, such as date or region, and always filter on the partition column. Don't partition on high-cardinality columns that create millions of tiny partitions.
3. Keep **files larger than 64 MB and of similar size**. Compact small files, or use Iceberg compaction.
4. For data that changes, use **Iceberg** instead of rewriting folders of plain Parquet.

### Query design

5. Select only the columns you need. No `SELECT *` on external tables.
6. Write filters and aggregates that can be pushed down: comparisons, `LIKE`, `GROUP BY`, `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, string functions.
7. Run `EXPLAIN`. On RA3, check that the filter sits under `S3 Seq Scan` and aggregation shows as `S3 HashAggregate`. A filter above `S3 Query Scan` means it ran on the cluster after the scan.
8. Keep large facts in S3 and small, frequently joined dimensions in local tables.

### Statistics

9. Set `TABLE PROPERTIES ('numRows' = ...)` on external tables, or generate **Glue column statistics**, which Redshift uses automatically. Without statistics the planner assumes the external table is the large side of every join.

### Cost guardrails

10. **RA3:** create a Spectrum usage limit and a QMR rule.

```bash
aws redshift create-usage-limit --region ap-southeast-1 \
  --cluster-identifier <cluster> \
  --feature-type spectrum --limit-type data-scanned \
  --amount 1 --period daily --breach-action disable   # 1 TB per day; or log / emit-metric
```

In the WLM configuration, add a rule such as `spectrum_scan_size_mb > 500000` with action `abort` for ad-hoc queues.

11. **Serverless:** set MaxRPU on the workgroup and a compute usage limit in RPU-hours. Add a QMR rule on `max_query_execution_time`. Serverless QMR has no Spectrum-specific metric.

```bash
aws redshift-serverless create-usage-limit --region ap-southeast-1 \
  --resource-arn <workgroup-arn> \
  --usage-type serverless-compute \
  --amount 50 --period daily --breach-action log   # RPU-hours; or emit-metric / deactivate
```

12. **RG:** there is no scan meter to cap. Watch node CPU and queue time, and isolate heavy lake workloads in a separate WLM queue or a separate warehouse that reads the same lake.

### Monitoring

13. Track scan volume per query and per day. On S3 queries, `returned_bytes` is the bytes scanned.

```sql
SELECT TRUNC(start_time) AS day,
       COUNT(DISTINCT query_id) AS queries,
       ROUND(SUM(returned_bytes) / 1024.0^4, 3) AS tb_scanned,
       ROUND(SUM(returned_bytes) / 1024.0^4 * 5.00, 2) AS est_usd_on_ra3
FROM sys_external_query_detail
WHERE source_type = 'S3'
GROUP BY 1 ORDER BY 1 DESC;

-- Partition pruning per query: qualified should be much smaller than total
SELECT query_id, table_name, total_partitions, qualified_partitions, scanned_files
FROM sys_external_query_detail
WHERE source_type = 'S3'
ORDER BY start_time DESC LIMIT 20;
```

The RA3 estimate ignores per-query rounding and the 10 MB minimum. Use Cost Explorer for the billed amount.

### Security and networking

14. Use a least-privilege IAM role per warehouse, scoped to lake prefixes and Glue databases.
15. Use Lake Formation for fine-grained permissions. Without it you can only grant on the whole external schema.
16. With EVR on, create an **S3 gateway endpoint** and a **Glue interface endpoint** (plus a Lake Formation interface endpoint if Lake Formation governs the tables). Without them, lake queries fail or go through NAT. See [07-sls-evr-data-transfer.md](07-sls-evr-data-transfer.md).
17. On RA3, audit lake reads with CloudTrail S3 data events or S3 server access logs, because Spectrum traffic doesn't appear in VPC flow logs.

---

## 9. Limitations and pitfalls

- **Same Region on RA3:** RA3 + Spectrum can't read a bucket in another Region. RG and Serverless can, and pay transfer on every query.
- **No `UPDATE` or `DELETE`** on external tables. `INSERT` works.
- **Permissions are per schema** unless Lake Formation is used.
- **RG can be slower than RA3 + Spectrum** on large scans. Size RG for the lake workload, not only the warehouse.
- **Serverless still pays for scans** through RPU time. A bad layout shows up as a higher RPU bill, not a scan fee.
- **Canceled queries:** on Serverless, you pay for the time the query ran. On RA3, failed queries have no scan charge.
- **Materialized views on the lake** can fall back to full recompute (see section 6) and don't re-check Lake Formation permissions.
- **Bucket policies limited to specific VPC endpoints** block RA3 + Spectrum. Restrict by principal instead.

---

## Sources

- [Amazon Redshift Spectrum overview](https://docs.aws.amazon.com/redshift/latest/dg/c-spectrum-overview.html)
- [Querying your data lake (integrated engine on RG and Serverless)](https://docs.aws.amazon.com/redshift/latest/gsg/data-lake.html)
- [Redshift Spectrum limitations](https://docs.aws.amazon.com/redshift/latest/dg/c-spectrum-considerations.html)
- [Spectrum query performance](https://docs.aws.amazon.com/redshift/latest/dg/c-spectrum-external-performance.html)
- [Materialized views on external data lake tables](https://docs.aws.amazon.com/redshift/latest/dg/materialized-view-external-table.html)
- [Querying data lake tables with enhanced VPC routing](https://docs.aws.amazon.com/redshift/latest/mgmt/spectrum-enhanced-vpc.html)
- [Provisioned clusters and RG node types](https://docs.aws.amazon.com/redshift/latest/mgmt/working-with-clusters.html)
- [Serverless billing](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-billing.html)
- [WLM query monitoring rules](https://docs.aws.amazon.com/redshift/latest/dg/cm-c-wlm-query-monitoring-rules.html)
- [SYS_EXTERNAL_QUERY_DETAIL](https://docs.aws.amazon.com/redshift/latest/dg/SYS_EXTERNAL_QUERY_DETAIL.html)
- [CreateUsageLimit (provisioned)](https://docs.aws.amazon.com/redshift/latest/APIReference/API_CreateUsageLimit.html) and `aws redshift-serverless create-usage-limit help`
- [Redshift pricing](https://aws.amazon.com/redshift/pricing/) and [Athena pricing](https://aws.amazon.com/athena/pricing/)
- Public price lists for ap-southeast-1: AmazonRedshift (2026-11-25), AmazonS3 (2026-11-29), AWSGlue (2026-12-01), AmazonAthena (2026-12-01), under https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/
- Related docs in this repo: [04-pricing.md](04-pricing.md), [07-sls-evr-data-transfer.md](07-sls-evr-data-transfer.md), [09-mv.md](09-mv.md), [10-iceberg.md](10-iceberg.md)

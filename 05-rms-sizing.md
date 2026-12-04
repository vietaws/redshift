# RMS sizing per deployment type

RMS holds **all** stored data, and you pay for all of it. On provisioned clusters, total stored data must fit within the per-node RMS limit × the node count. On Serverless, it must fit within the limit for the workgroup's base RPU. The amount of data your queries touch doesn't change either limit. It only drives compute sizing.

Facts were checked against AWS documentation on 2026-11-30. Sources are listed at the end. Default Region for prices and commands: **ap-southeast-1 (Singapore)**, where RMS costs $0.0261 per GB-month (price list 2026-11-25). For example, 50 TB stored costs about $1,336 a month.

## 1. Two separate sizing checks

| Check | Question | Provisioned | Serverless |
|---|---|---|---|
| Storage | Can the warehouse hold all the data, plus growth? | Node count × per-node RMS limit ≥ stored data | Base RPU's RMS limit ≥ stored data |
| Compute | Can it process the daily working set fast enough? | Node type and count from data processed per day and concurrency | Base and max RPU from query complexity and concurrency |

Pick the configuration that passes **both** checks.

- **Per-node limit is a cap, not a buy:** you don't purchase local disk to match it. Local SSD is a cache, and the per-node limit is the most data that node can own in RMS.
- **The working set doesn't need to fit in cache:** when the SSD cache is full, cold blocks are evicted and re-fetched from S3 on demand. A query over uncached data is slower on the first run, and you don't need more nodes for it. Add nodes when the hot working set keeps swapping, joins spill to disk, or stored data approaches the limit.

## 2. Provisioned RMS limits for common configurations

| Configuration | Per-node limit | Max RMS per cluster |
|---|---|---|
| 1 × rg.large (single-node) | 1 TB | 1 TB |
| 2 × rg.large | 8 TB | 16 TB |
| 7 × rg.large | 8 TB | 56 TB |
| 16 × rg.large (max) | 8 TB | 128 TB |
| 2 × rg.xlarge | 32 TB | 64 TB |
| 4 × rg.xlarge | 32 TB | 128 TB |
| 2 × rg.4xlarge | 128 TB | 256 TB |
| 4 × rg.4xlarge | 128 TB | 512 TB |
| 2 × rg.12xlarge | 128 TB | 256 TB |
| 1 × ra3.xlplus (single-node) | 4 TB | 4 TB |
| 2 × ra3.xlplus | 32 TB | 64 TB |
| 2 × ra3.4xlarge | 128 TB | 256 TB |
| 2 × ra3.16xlarge | 128 TB | 256 TB |

Multi-AZ doesn't change these limits, because storage is shared across AZs.

## 3. Serverless RMS limits

| Base RPU | Max RMS per namespace |
|---|---|
| 4 | 32 TB (a few hundred MB used internally) |
| 8, 16, 24 | 128 TB (a few hundred MB used internally) |
| 32 or more | More than 128 TB. No upper limit is listed in the quotas |

No per-query data limit exists. Queries are bounded by memory (RPUs × 16 GB), the 24-hour timeout, and the 150,000 MB maximum cursor result set.

## 4. Worked example: 50 TB stored, about 2 TB queried per day

Each node owns its share of the **full** 50 TB, whether queried or not.

| Option | Data per node | Fits? | Comment |
|---|---|---|---|
| 4 × rg.large (32 TB total) | ~12.5 TB | **No** | Over the 8 TB per-node limit. Loads fail |
| 7 × rg.large (56 TB total) | ~7.1 TB | Barely | No room for growth |
| 2 × rg.xlarge (64 TB total) | ~25 TB | Yes | Smallest provisioned setup that fits. 14 TB headroom |
| 2–4 × rg.4xlarge (256–512 TB) | 12.5–25 TB | Yes | Typical start for daily ETL and BI. Benchmark, then resize |
| Serverless, base 4 | — | **No** | Limit is 32 TB |
| Serverless, base 8–24 | — | Yes | Up to 128 TB |
| Serverless, base 32 or more | — | Yes | Recommended for this size, wide tables or many users |

To size compute below what 50 TB requires:
- Move cold history to S3 as Parquet or Iceberg and query it as external tables. Only data loaded into Redshift counts against RMS.
- Or use Serverless, which bills compute only while queries run.

## 5. What affects how much RMS you use

| Factor | Effect |
|---|---|
| Compression (`ENCODE AUTO`, applied on write) | Stored and billed size is usually well below raw source size |
| `DISTSTYLE ALL` | Full copy on every node. Storage × node count |
| KEY distribution skew | One slice or node owns much more data than others. Watch `svv_table_info.skew_rows` |
| Classic resize | Used storage can rise after it, because of extra slices |
| Serverless migration from small provisioned clusters | Preallocated space can raise reported usage at first |
| Deleted or updated rows not vacuumed | Space isn't reclaimed until vacuum runs. Auto vacuum handles this over time |

## 6. When the limit is reached

- **Provisioned:** the per-node limit is hard. Writes and loads fail when storage is full, and reads still work. Nothing scales for you. Before you reach the limit:
  - Elastic resize to more nodes or a larger type, for example rg.large to rg.xlarge (8 TB to 32 TB per node). The target must have room for the existing data.
  - Or offload cold data to S3.
- **Serverless:** above 32 TB, a base of 4 RPU isn't allowed. Above 128 TB, the base must be 32 RPU or more. Raise the base with `update-workgroup --base-capacity`.

## 7. Monitoring storage

```sql
-- Size per table in 1 MB blocks, row counts and skew
select "schema", "table", diststyle, size as mb, tbl_rows, skew_rows
from svv_table_info
order by size desc;
```

| What | Provisioned | Serverless |
|---|---|---|
| Storage used | Console, CloudWatch `PercentageDiskSpaceUsed`, default disk-space alarm | CloudWatch `DataStorage` (dimension `Namespace`), `sys_serverless_usage.data_storage`, `svv_table_info`. Commands in [02-serverless-architecture.md](02-serverless-architecture.md#74-check-storage-used-by-the-namespace) |
| Snapshot storage | Console | CloudWatch `ServerlessUniqueSnapshotStorage` |
| Possible resize targets | `aws redshift describe-node-configuration-options --region ap-southeast-1 --cluster-identifier <name> --action-type resize-cluster` | n/a |

## Sources

- [Node types and RMS limits](https://docs.aws.amazon.com/redshift/latest/mgmt/working-with-clusters.html)
- [RG and RA3 considerations](https://docs.aws.amazon.com/redshift/latest/mgmt/managing-cluster-considerations.html)
- [Quotas (Serverless RMS limits)](https://docs.aws.amazon.com/redshift/latest/mgmt/amazon-redshift-limits.html#serverless-limits-account)
- [Serverless compute capacity](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-capacity.html)
- [Resizing a cluster](https://docs.aws.amazon.com/redshift/latest/mgmt/resizing-cluster.html)
- [Distribution styles](https://docs.aws.amazon.com/redshift/latest/dg/c_choosing_dist_sort.html)

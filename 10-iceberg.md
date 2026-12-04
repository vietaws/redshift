# Apache Iceberg: what it is, how it works on AWS, and how Redshift uses it

Apache Iceberg is an open **table format**. It adds a layer of metadata files on top of ordinary data files (usually Parquet) in Amazon S3, so that many engines can treat those files as one database table with ACID commits, `UPDATE`/`DELETE`/`MERGE`, schema and partition evolution, and time travel. The data stays in your S3 bucket in an open format, and Athena, Redshift, EMR, Glue, Firehose and non-AWS engines can all read and write the same copy.

## 1. File format vs table format

CSV, JSON and Parquet are **file formats**: each one defines how rows are laid out inside one file. Iceberg is a **table format**: it records which files make up a table, which version of the table they belong to, and what the schema and partitioning are. Iceberg does not replace Parquet. Its data files are Parquet (the default), ORC or Avro.

| Aspect | CSV / JSON / Parquet files | Iceberg table |
|---|---|---|
| What it describes | The bytes inside one file | A table made of many files, plus its history |
| Where the data lives | S3 objects | The same kind of S3 objects, normally Parquet |
| Schema | CSV has none. JSON describes itself per record. Parquet stores one per file | One table schema, changed explicitly. Columns are tracked by ID, so rename and reorder are safe |
| UPDATE / DELETE / MERGE | Only by rewriting files yourself | Supported, as ACID commits |
| Concurrent writers | Unsafe. Readers can see partly written data | Each commit is atomic. Each query reads one consistent snapshot |
| Partitioning | Folder layout such as `dt=2026-01-01/`, which queries must filter on | Hidden partitioning (for example `day(ts)`), and the scheme can change later |
| Time travel | No | Yes, query any snapshot that is still retained |
| Finding files at query time | The engine lists S3 prefixes, which gets slow at scale | The engine reads manifests that list files with column min/max stats, and skips files |

## 2. How an Iceberg table is laid out in S3

```
s3://<bucket>/iceberg/fact_orders/
├── data/                         Parquet files: the actual rows
│   ├── 00000-0-....parquet
│   └── 00001-0-....parquet
└── metadata/
    ├── 00002-....metadata.json   schema, partition spec, list of snapshots, current snapshot
    ├── snap-....avro             manifest list: the manifests in one snapshot
    └── ....-m0.avro              manifest: data file paths, row counts, column min/max
```

A **catalog** holds one pointer per table to the current `metadata.json`. On AWS this is normally the **AWS Glue Data Catalog**, which stores the pointer in the table parameter `metadata_location`. Amazon S3 Tables (section 6) has its own catalog.

```mermaid
flowchart LR
  G["Glue Data Catalog<br/>retail_lake.fact_orders<br/>metadata_location"] --> M["metadata.json<br/>(schema, snapshots)"]
  M --> L["manifest list<br/>(one per snapshot)"]
  L --> F1["manifest"] --> D1["data/*.parquet"]
  L --> F2["manifest"] --> D2["data/*.parquet"]
```

### What happens on one write

Uploading files to S3 does **not** create or change an Iceberg table. If you copy a Parquet file into `data/`, the table ignores it, because no manifest lists it. Only an Iceberg-aware engine changes the table:

1. The engine reads the source rows (CSV in S3, a database, a stream).
2. It writes new Parquet files under `data/`.
3. It writes a manifest for those files, with row counts and column stats.
4. It writes a new manifest list (the new snapshot) and a new `metadata.json`.
5. It swaps `metadata_location` in Glue to the new `metadata.json`, as one atomic catalog update. If another writer committed first, the commit fails and is retried.

Readers see the new data only after step 5. Old snapshots stay readable until snapshot retention removes them.

## 3. Glue Data Catalog: Hive-style table vs Iceberg table

Iceberg does not duplicate the Glue Data Catalog. They work together. Glue stores the table's name, its database, and the pointer. The Iceberg metadata in S3 stores everything else. Glue also keeps a copy of the column list so consoles and older tools can show it. That copy is the only overlap, and Iceberg-aware engines treat the S3 metadata as the source of truth.

The real comparison is a Glue table created by a **crawler** (Hive-style) against an **Iceberg** table registered in Glue:

| Aspect | Hive-style table (Glue crawler) | Iceberg table in Glue |
|---|---|---|
| What Glue stores | Schema, S3 location, and one Glue entry per partition | Name, `metadata_location` pointer, and a copy of the schema |
| Source of truth | Glue plus the S3 folder layout | Iceberg metadata files in S3 |
| How the schema is defined | The crawler samples files and infers it. It can pick wrong types or split one dataset into several tables | Declared in DDL and changed explicitly |
| When new data becomes visible | After a crawler run, `MSCK REPAIR TABLE`, `ALTER TABLE ADD PARTITION`, or with partition projection | As soon as the write commits |
| Finding files at query time | Glue `GetPartitions`, then an S3 listing per partition | Manifests with column stats. No S3 listing |
| Schema changes | Can break old files (for example renaming or reordering CSV columns) | Add, drop, rename, reorder and widen types safely |
| Partition changes | New folder layout means rewriting the data | Change the partition spec. Old data keeps its old layout |
| UPDATE / DELETE / MERGE | No | Yes |
| Readers during writes | Can see partial results | See a consistent snapshot |
| Time travel and rollback | No | Yes |
| Upkeep | Crawler schedules and their DPU-hours | Compaction, snapshot expiry and orphan-file cleanup (can be automated, section 6) |
| Engine support | Almost every engine and tool | Engines with Iceberg support: Athena (engine v3), EMR and Glue Spark, Redshift, Firehose, Flink, Trino, Snowflake and others |

### Scenarios

- **Raw landing zone where files arrive in unknown shapes (vendor drops, exports):** use a crawler to discover the schema. Keep it as a Hive-style bronze table.
- **Append-only logs partitioned by date and never updated:** a Hive-style table with partition projection is enough and needs no crawler.
- **CDC from RDS or DynamoDB, upserts, GDPR deletes, late-arriving data:** use Iceberg.
- **Streaming and batch jobs writing the same table, or tables with many partitions:** use Iceberg.
- **Curated silver and gold tables shared by Redshift, Athena and Spark:** use Iceberg.

## 4. Getting data into Iceberg

The source format does not matter, because the engine reads the source and rewrites the rows as Parquet. Anything the engine can read works: CSV, JSON, Parquet, ORC, Avro or text in S3, JDBC databases, Kafka, Kinesis, and CDC streams.

| Tool | Typical use |
|---|---|
| Athena SQL (`CREATE TABLE ... TBLPROPERTIES ('table_type'='ICEBERG')`, `INSERT`, `MERGE`, CTAS) | SQL loads from a raw Glue table over CSV or JSON |
| Redshift SQL (`CREATE TABLE ... USING ICEBERG`, CTAS, `INSERT`, `UPDATE`, `DELETE`, `MERGE`) | Writing lake tables from the warehouse, on provisioned and Serverless |
| AWS Glue ETL, Amazon EMR (Spark) | Batch ETL and large `MERGE INTO` jobs |
| Amazon Data Firehose (Apache Iceberg Tables destination) | Streaming without code, including insert, update and delete per record. Available in Singapore |
| Apache Flink (Managed Service for Apache Flink, EMR) | Low-latency streaming and CDC |

**Turning existing files into Iceberg without rewriting them.** Iceberg's Spark procedures `add_files`, `migrate` and `snapshot` write only metadata over existing **Parquet, ORC or Avro** files. CSV and JSON can't be registered this way and must be rewritten.

## 5. Iceberg in Amazon Redshift

Redshift reads and writes Iceberg tables cataloged in the Glue Data Catalog, and tables in S3 table buckets.

| Capability | Detail |
|---|---|
| Read | Through an external schema or three-part names (`awsdatacatalog.<db>.<table>`). New partitions and partition-spec changes are picked up automatically |
| Write | `CREATE TABLE ... USING ICEBERG`, CTAS, `INSERT`, `UPDATE`, `DELETE`, `MERGE`, `DROP TABLE`, multi-statement transactions. Provisioned and Serverless |
| Format versions | Reads v1, v2 and v3. Creates v2 by default, v3 with `'format-version'='3'` |
| Data files written | Parquet, `zstd` compression by default |
| Writing tables made by other engines | Only if the table is v2 or v3, Parquet by default, without metadata compression, and without Write-Audit-Publish |
| Time travel | `AS OF TIMESTAMP` after the table name. Read-only. Snapshot IDs are not supported |
| Loading into local tables | `INSERT INTO ... SELECT` or CTAS. `COPY` can't read Iceberg tables |
| Materialized views | Supported on Iceberg tables. Automatic query rewrite and automatic MVs are not |
| Lake Formation | Fine-grained access control is supported |
| Compute and cost | RG clusters and Serverless use their own compute, with no separate data lake charge. RA3 clusters use Redshift Spectrum and pay Spectrum pricing |
| Performance prerequisite | Generate column statistics for the tables in AWS Glue |
| Region of the bucket | Must match the Region of the cluster or workgroup |

### Example: raw CSV to an Iceberg table, then CDC upserts

The dataset from D02 is in `s3://${DATA_BUCKET}/small/<table>/csv/` and `.../parquet/`. Assume a Glue database `retail_lake` that already has a raw table `fact_orders_raw` over the Parquet copy, and a Redshift IAM role with Glue and S3 access.

```sql
-- 1. Map the Glue database into Redshift
CREATE EXTERNAL SCHEMA lake
FROM DATA CATALOG DATABASE 'retail_lake'
IAM_ROLE default;

-- 2. Create and fill an Iceberg table in one statement.
--    LOCATION must be an empty prefix in the same Region as Redshift.
CREATE TABLE lake.fact_orders
USING ICEBERG
LOCATION 's3://<data-bucket>/iceberg/fact_orders/'
PARTITIONED BY (bucket(16, order_id))
AS SELECT * FROM lake.fact_orders_raw;

-- 3. Apply the latest status per order from the CDC feed.
--    MERGE needs at most one source row per target row, so deduplicate first.
--    Redshift MERGE requires both WHEN clauses. New orders are inserted with
--    only the columns the CDC feed carries.
CREATE TEMP TABLE orders_latest AS
SELECT order_id, order_status
FROM (
  SELECT order_id, order_status,
         ROW_NUMBER() OVER (PARTITION BY order_id ORDER BY event_ts DESC) AS rn
  FROM lake.orders_cdc_raw
) WHERE rn = 1;

MERGE INTO lake.fact_orders USING orders_latest s
ON lake.fact_orders.order_id = s.order_id
WHEN MATCHED THEN UPDATE SET order_status = s.order_status
WHEN NOT MATCHED THEN INSERT (order_id, order_status) VALUES (s.order_id, s.order_status);

-- 4. Compare with the table as it was an hour ago
SELECT order_status, COUNT(*)
FROM lake.fact_orders AS OF TIMESTAMP (CURRENT_TIMESTAMP - INTERVAL '1 hour')
GROUP BY 1;
```

The same table can be created from Athena instead:

```sql
CREATE TABLE retail_lake.fact_orders (
  order_id bigint, customer_id int, employee_id int, order_date_key int,
  ship_country_id int, order_status string, channel string,
  item_count int, total_amount decimal(14,2))
PARTITIONED BY (bucket(16, order_id))
LOCATION 's3://<data-bucket>/iceberg/fact_orders/'
TBLPROPERTIES ('table_type' = 'ICEBERG');
```

Athena creates only Iceberg v2 tables, supports Parquet, ORC and Avro data files, and stores timestamps with millisecond precision.

`DROP TABLE` in Redshift only removes the Glue registration. The files stay in S3 until you delete them or an orphan-file job removes them.

The Glue table definitions for this repo's Iceberg tables are kept as Terragrunt in [tf-iceberg/terragrunt.hcl](tf-iceberg/terragrunt.hcl). Its comments explain the Iceberg schema rules that matter for infrastructure code: column IDs are permanent, new columns take the next unused ID, and only type widening (`int` to `bigint`, `float` to `double`, larger decimal precision) is allowed.

## 6. Table maintenance

Every commit adds files. Without maintenance, small files slow down reads, and old snapshots and failed writes keep storage growing.

| Task | What it does | AWS option |
|---|---|---|
| Compaction | Merges small data files into larger ones. Strategies: binpack (default), sort, Z-order | Glue Data Catalog table optimizer |
| Snapshot retention | Expires old snapshots and the files only they reference. Limits how far back time travel goes | Glue Data Catalog table optimizer |
| Orphan file deletion | Removes files no snapshot references, for example from failed jobs or uncommitted Redshift transactions | Glue Data Catalog table optimizer. It only removes files created after you turn it on |

The Glue table optimizers are available in Singapore. They can be enabled per table or at catalog level through Lake Formation, and they support Iceberg v3 tables.

**Amazon S3 Tables** is the managed alternative. Tables live in an S3 table bucket, and compaction, snapshot management and unreferenced-file removal are built in and on by default. Redshift, Athena and Firehose can write to S3 Tables.

### Self-managed Iceberg in S3 vs Amazon S3 Tables

| Aspect | Iceberg in a general-purpose S3 bucket + Glue | Amazon S3 Tables |
|---|---|---|
| Storage | Your bucket and prefix layout | S3 table bucket. AWS chooses the location |
| Catalog | Glue Data Catalog | `s3tablescatalog`, integrated with Glue and Lake Formation |
| Maintenance | Turn on Glue optimizers or run Spark jobs | Built in and on by default |
| Control over files | Full: lifecycle rules, replication, direct access | Through the S3 Tables APIs |
| Redshift naming | `lake.fact_orders` or `awsdatacatalog.retail_lake.fact_orders` | `"<bucket>@s3tablescatalog".<namespace>.<table>` |

Scenarios:
- **Existing data lake with its own bucket layout, replication and lifecycle rules:** keep Iceberg in your bucket and turn on the Glue optimizers.
- **New tables where nobody wants to own compaction jobs, such as streaming from Firehose:** use S3 Tables.

## 7. Benefits and trade-offs on AWS

Benefits:
- **One copy of the data.** Athena, Redshift, EMR, Glue and third-party engines share the same tables through Glue, with no copy per tool.
- **Row-level changes on S3.** CDC, upserts, late data and GDPR deletes without rewriting partitions by hand.
- **Fewer bytes scanned.** Manifest stats let engines skip files, which lowers cost on Athena and Spectrum, which charge per data scanned.
- **Safe concurrency.** Streaming and batch writers commit atomically while analysts query snapshots.
- **Schema and partition evolution** without rewriting data.
- **Time travel** for audits, reproducible reports and recovery from bad loads.
- **Central access control** with Lake Formation across Athena, Redshift and EMR.
- **S3 storage pricing and storage classes**, with compute billed separately per engine.

Trade-offs:
- Maintenance must run, either managed (Glue optimizers, S3 Tables) or scheduled by you.
- Very frequent small commits, such as streaming every few seconds, create many small files and many snapshots.
- Engines differ in what they support (format version, timestamp precision, DDL). Check each engine's limits before relying on a feature.
- A local Redshift table is still faster for hot, heavily joined data, because it uses sort keys, distribution and the Redshift cache.

## 8. Best practices

1. **Keep raw files and Iceberg tables in separate prefixes.** Land CSV or JSON in a raw (bronze) prefix and write Iceberg tables to their own empty `LOCATION`.
2. **Never write files into an Iceberg `data/` folder directly**, and never delete them by hand. Use the engine or the maintenance jobs.
3. **Turn on orphan file deletion before the first writes**, especially before using Redshift multi-statement transactions. It does not clean up files that already exist.
4. **Compact tables that receive small or frequent writes**, and set snapshot retention to the time travel window you actually need.
5. **Generate Glue column statistics** for Iceberg tables that Redshift queries.
6. **Partition by a transform of a column you filter on**, such as `day(event_ts)` or `bucket(16, order_id)`. Avoid partitions so fine that each holds only a few small files.
7. **Treat column IDs as permanent** when tables are defined in code. Add columns with new IDs and widen types only.
8. **Load hot data into local Redshift tables** with `INSERT INTO ... SELECT` when dashboards need the lowest latency, and keep Iceberg as the shared copy.

## Sources

- [Using Apache Iceberg tables with Amazon Redshift](https://docs.aws.amazon.com/redshift/latest/dg/querying-iceberg.html)
- [Writing to Apache Iceberg tables (Redshift)](https://docs.aws.amazon.com/redshift/latest/dg/iceberg-writes.html)
- [Iceberg SQL commands in Redshift](https://docs.aws.amazon.com/redshift/latest/dg/iceberg-writes-sql-syntax.html)
- [Iceberg write best practices in Redshift](https://docs.aws.amazon.com/redshift/latest/dg/iceberg-writes-best-practices.html)
- [Time travel queries on Iceberg tables in Redshift](https://docs.aws.amazon.com/redshift/latest/dg/iceberg-time-travel.html)
- [Query Apache Iceberg tables (Athena)](https://docs.aws.amazon.com/athena/latest/ug/querying-iceberg.html)
- [Optimizing Iceberg tables (Glue)](https://docs.aws.amazon.com/glue/latest/dg/table-optimizers.html)
- [Supported Regions for Glue table optimizers](https://docs.aws.amazon.com/glue/latest/dg/regions-optimizers.html)
- [Deliver data to Apache Iceberg Tables with Amazon Data Firehose](https://docs.aws.amazon.com/firehose/latest/dev/apache-iceberg-destination.html)
- [Firehose destination settings and Region support](https://docs.aws.amazon.com/firehose/latest/dev/create-destination.html#create-destination-iceberg)
- [S3 Tables table maintenance](https://docs.aws.amazon.com/prescriptive-guidance/latest/apache-iceberg-on-aws/maintenance-in-amazon-s3-tables.html)
- [Apache Iceberg table spec](https://iceberg.apache.org/spec/) and [Spark procedures](https://iceberg.apache.org/docs/latest/spark-procedures/)

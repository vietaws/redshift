# Redshift Serverless: architecture, RPU and RMS

Redshift Serverless runs the same engine as provisioned, without nodes for you to manage. Compute is measured in Redshift Processing Units (RPUs) and billed per second only while work runs. Storage is Redshift Managed Storage (RMS), the same S3-backed tier that provisioned RG/RA3 clusters use, billed separately.

Facts were checked against AWS documentation on 2026-11-30. Sources are listed at the end. Default Region for prices and commands: **ap-southeast-1 (Singapore)**. There, Serverless costs $0.45 per RPU-hour and RMS costs $0.0261 per GB-month (price list published 2026-11-25), base 4 RPU is available, and the maximum base is 512 RPU.

## 1. Namespace and workgroup

Serverless has no "cluster" object. A serverless data warehouse is one **namespace** (storage) paired with one **workgroup** (compute).

| | Namespace (storage) | Workgroup (compute) |
|---|---|---|
| Contains | Databases, schemas, tables, users, permissions, admin credentials, KMS key | RPUs (base and max), VPC subnets, security groups, endpoint |
| Other resources | Datashares, snapshots, recovery points | Usage limits (RPU-hours), query limits, price-performance target, network access |
| Relationship | Exactly **one** workgroup | Exactly **one** namespace |
| Account quota (default) | 25 per Region, adjustable | 25 per Region, adjustable |

You can't attach two workgroups to one namespace. To run several compute groups over the same data, create one namespace-workgroup pair per group and connect them with data sharing.

```mermaid
flowchart LR
  subgraph Pair1[Producer]
    WG1[Workgroup ETL<br/>base 32 RPU] --- NS1[Namespace prod<br/>DBs, users, KMS]
  end
  subgraph Pair2[Consumer]
    WG2[Workgroup BI<br/>base 8 RPU] --- NS2[Namespace bi]
  end
  NS1 -- "datashare (live reference, no copy)" --> WG2
  NS1 --> RMS[(RMS: SSD cache + S3)]
  NS2 --> RMS
```

Deleting a workgroup with `DeleteWorkgroup` leaves the namespace and its data in place. It saves no compute cost, because idle compute is already free, and you lose the endpoint and network settings.

## 2. RPU

| Item | Value |
|---|---|
| What 1 RPU is | Compute capacity with 16 GB of memory. Compute only. Storage is billed separately as RMS |
| Default base capacity | 128 RPU |
| Base capacity range | 4, or 8–512 in steps of 8. 512–1024 in steps of 32 only in some Regions (see note) |
| Auto-scaling steps | 4→8 by 4, 8→512 by 8, 512→1024 by 32 |
| Max capacity | Upper limit you set for auto-scaling |
| Billing | RPUs in use × seconds running, 60-second minimum. Nothing while idle |

Note: the capacity page lists 1024 RPU for us-east-1, us-east-2, us-west-2, eu-west-1 and eu-central-1. The considerations page lists eu-west-2 instead of eu-central-1. ap-southeast-1 is in neither list, so its maximum base is 512 RPU.

### Base RPU guidance from the docs

| Base RPU | RMS supported | Notes |
|---|---|---|
| 4 | Up to 32 TB | 64 GB memory. About 100 columns per table recommended. Limited Regions (ap-southeast-1 included). Once the workgroup scales above 4 it doesn't scale back down to 4 |
| 8, 16, 24 | Up to 128 TB | Good for small or zero-ETL workloads |
| 32 or more | More than 128 TB | Also recommended for wide tables and high concurrency |
| Higher | n/a | Use for complex or long queries, many JOINs, large data lake scans |

You can change the base at any time with `aws redshift-serverless update-workgroup --region ap-southeast-1 --workgroup-name <wg> --base-capacity <n>` or on the console's **Limits** tab. The change may cancel queries running at that moment. Section 7 has the full commands.

## 3. RMS in Serverless

- **Ownership:** the namespace owns its data in RMS. The design matches provisioned: SSD cache in front of S3. AWS doesn't document Serverless cache size or behavior, and you can't tune it.
- **Limits:** storage grows automatically up to the limit for the workgroup's base RPU (table above). Beyond that you have to raise the base yourself.
- **Per-query size:** no limit on data scanned. A query is bounded by memory (RPUs in use × 16 GB), the 24-hour query timeout, and the 150,000 MB maximum cursor result set.
- **Slices:** not exposed and not configurable. Distribution and sort keys still affect performance, as on provisioned. See [01-provisioned-architecture.md](01-provisioned-architecture.md#4-how-data-is-written-and-read).
- **Migration from small provisioned clusters:** storage used can increase after migration because of preallocated space.

## 4. What keeps a workgroup billing

Compute is free while nothing runs. These count as running:

- Connection-pool and BI-tool keep-alive queries such as `SELECT 1`. A connection pool is a set of open connections an application reuses, for example HikariCP or a JDBC/ODBC driver in Tableau or Power BI.
- Open transactions without COMMIT or ROLLBACK.
- Scheduled queries, queries on system tables, and catalog queries from Query Editor v2 when you browse the schema tree. An open Query Editor v2 tab with nothing running costs nothing.

| Timeout | Serverless | Provisioned (for comparison) |
|---|---|---|
| Idle session | 1 hour | 4 hours |
| Idle open transaction | 6 hours | 6 hours |
| Running query | 86,399 s (24 h) | n/a |

## 5. Data sharing

- **Mechanism:** datashares are live references. No data is copied, and consumers see committed changes right away.
- **Scope:** works across clusters, workgroups, AWS accounts and Regions, and between provisioned and Serverless. When Serverless produces and provisioned consumes, the cluster version must be later than 1.0.38214.
- **Objects:** databases, schemas, tables, views, SQL UDFs and stored procedures, with read or write permissions.
- **Cost, same Region:** no sharing fee. The consumer pays compute for its own queries.
- **Cost, cross-Region:** the consumer pays data transfer per query, on bytes scanned, rounded up to the next MB with a 10 MB minimum. Usage limits can log, alert or turn off cross-Region sharing.

## 6. Network requirements

- Subnets in at least two AZs, or three with Enhanced VPC Routing (EVR).
- Without EVR: at least 3 free IP addresses per subnet at any RPU size.
- With EVR: the IP count grows with RPUs, for example 37 free IPs (/26) at 128 RPU and 133 (/24) at 512 RPU. Check the considerations page before raising the base.

## 7. AWS CLI: create, check, scale and delete

The example names are `vietvn-namespace` and `vietvn-workgroup`, in ap-southeast-1. Replace the subnet and security group IDs with your own. Use subnets in at least two AZs, each with at least 3 free IP addresses.

```bash
REGION=ap-southeast-1
NS=vietvn-namespace
WG=vietvn-workgroup
```

### 7.1 Create the namespace (storage)

Choose one of two ways to set the admin password. The two flags are mutually exclusive: the API rejects `adminUserPassword` when `manageAdminPassword` is true.

| | Option A: Secrets Manager (`--manage-admin-password`) | Option B: your own password (`--admin-user-password`) |
| --- | --- | --- |
| Who generates the password | Redshift, stored in AWS Secrets Manager | You |
| Rotation | Secrets Manager rotation | Manual (`update-namespace` or `ALTER USER`) |
| Extra cost | Secrets Manager secret fee | None |
| Where the password can leak | Nowhere you control | Shell history, scripts, CI logs |
| Use it for | Shared, staging and production namespaces | Short-lived personal demos and labs |

Scenarios:
- **Team or production namespace:** use Option A. Apps and BI tools read the secret ARN, and nobody needs to know the password.
- **Personal lab you delete the same day:** Option B with `DemoPassword123` is fine. Delete the namespace (section 7.8) or change the password afterwards.
- **Lab started with Option B that becomes shared:** switch to Option A with `update-namespace --manage-admin-password`.

**Option A: admin password managed by Secrets Manager (recommended)**

```bash
aws redshift-serverless list-namespaces 

aws redshift-serverless create-namespace --region "$REGION" \
  --namespace-name "$NS" \
  --db-name dev \
  --admin-username awsadmin \
  --manage-admin-password \
  --tags key=project,value=redshift-demo key=owner,value=vietvn

# ARN of the generated secret
aws redshift-serverless get-namespace --region "$REGION" --namespace-name "$NS" \
  --query 'namespace.adminPasswordSecretArn' --output text
```

Add `--admin-password-secret-kms-key-id <key-id>` to encrypt the secret with your own KMS key. That flag only works together with `--manage-admin-password`.

**Option B: pre-defined admin password (demo only)**

```bash
# Demo value. Don't reuse it for shared or production namespaces.
ADMIN_PW='DemoPassword123'

aws redshift-serverless list-namespaces 

aws redshift-serverless create-namespace --region "$REGION" \
  --namespace-name "$NS" \
  --db-name dev \
  --admin-username awsadmin \
  --admin-user-password "$ADMIN_PW" \
  --tags key=project,value=redshift-demo key=owner,value=vietvn
```

Password rules: 8 to 64 characters, at least one uppercase letter, one lowercase letter and one number. Any printable ASCII character (codes 33 to 126) is allowed except `'`, `"`, `\`, `/` and `@`. `DemoPassword123` meets these rules. To change it later, run `update-namespace` with both `--admin-username` and `--admin-user-password`.

A namespace on its own costs nothing until it stores data.

**Check namespace storage size**

```bash

aws cloudwatch get-metric-statistics --region "$REGION" \
    --namespace AWS/Redshift-Serverless --metric-name DataStorage \
    --dimensions Name=Namespace,Value="$NS" \
    --start-time "$(date -u -v-3H +%FT%TZ)" --end-time "$(date -u +%FT%TZ)" \
    --period 3600 --statistics Maximum \
    --query 'sort_by(Datapoints,&Timestamp)[-1].Maximum' --output text \
    | awk '{printf "%.2f GB\n", $1/1024}'

# On Linux, replace date -u -v-3H with date -u -d '-3 hours'

# Check in Redshift Database Type

SELECT database_name, database_type FROM svv_redshift_databases;

SELECT "database",
        SUM(size)               AS size_mb,
        ROUND(SUM(size)/1024.0, 2) AS size_gb,
        COUNT(*)                AS tables
FROM svv_table_info
WHERE "database" = 'dev'
GROUP BY "database";

SELECT "schema", "table", size AS size_mb, tbl_rows FROM svv_table_info WHERE "database" = 'dev' ORDER BY size DESC;


# For a per-table breakdown without a SQL client, run SQL through the Redshift Data API

ID=$(aws redshift-data execute-statement --region "$REGION" \
    --workgroup-name vietvn-workgroup --database dev \
    --sql 'select "schema","table",size as mb from svv_table_info order by size desc limit 20' --query Id --output text)

sleep 5

aws redshift-data get-statement-result --region "$REGION" --id "$ID" \
    --query 'Records[].[ (0).stringValue, (1).stringValue, (2).longValue ]' --output table
```

### 7.2 Create the workgroup (compute)

```bash
aws redshift-serverless list-workgroups

aws redshift-serverless create-workgroup --region "$REGION" \
  --workgroup-name "$WG" \
  --namespace-name "$NS" \
  --base-capacity 8 \
  --max-capacity 32 \
  --subnet-ids subnet-0381b74e0ef6f07a9 subnet-0d1379706018a9ec4 \
  --security-group-ids sg-0bb6c7d467b6fbc1f \
  --no-publicly-accessible \
  --tags key=project,value=redshift-sls-demo key=owner,value=vietvn

# Wait until the workgroup is AVAILABLE (prints status every 15 s)
until [ "$(aws redshift-serverless get-workgroup --region "$REGION" --workgroup-name "$WG" \
          --query 'workgroup.status' --output text)" = "AVAILABLE" ]; do sleep 15; echo waiting; done
```

- **Base and max:** base 8 RPU supports up to 128 TB of RMS. `--base-capacity 4` is allowed in Singapore but limits storage to 32 TB, and once the workgroup scales above 4 it doesn't scale back down to 4. `--max-capacity` caps auto-scaling, and with it the cost per second.
- **Cost:** at most 32 RPU × $0.45 = $14.40 per hour while queries run, and nothing while idle.

### 7.3 Check the namespace and workgroup

```bash
# List all
aws redshift-serverless list-namespaces --region "$REGION" \
  --query 'namespaces[].{name:namespaceName,status:status,db:dbName}' --output table
aws redshift-serverless list-workgroups --region "$REGION" \
  --query 'workgroups[].{name:workgroupName,namespace:namespaceName,status:status,base:baseCapacity,max:maxCapacity}' --output table

# Namespace detail
aws redshift-serverless get-namespace --region "$REGION" --namespace-name "$NS" \
  --query 'namespace.{name:namespaceName,status:status,db:dbName,admin:adminUsername,kms:kmsKeyId,secret:adminPasswordSecretArn}'

# Workgroup detail and endpoint
aws redshift-serverless get-workgroup --region "$REGION" --workgroup-name "$WG" \
  --query 'workgroup.{status:status,namespace:namespaceName,endpoint:endpoint.address,port:endpoint.port,public:publiclyAccessible}'
```

### 7.4 Check storage used by the namespace

The CLI `get-namespace` output has no storage size. Use the CloudWatch metric `DataStorage` (megabytes, dimension `Namespace`) or SQL.

```bash
# Max storage used over the last 24 hours, hourly (macOS date syntax; on Linux use: date -u -d '-1 day' +%FT%TZ)
aws cloudwatch get-metric-statistics --region "$REGION" \
  --namespace AWS/Redshift-Serverless --metric-name DataStorage \
  --dimensions Name=Namespace,Value="$NS" \
  --start-time "$(date -u -v-1d +%FT%TZ)" --end-time "$(date -u +%FT%TZ)" \
  --period 3600 --statistics Maximum \
  --query 'sort_by(Datapoints,&Timestamp)[].{time:Timestamp,MB:Maximum}' --output table
```

```sql
-- Storage per table, in 1 MB blocks, from a SQL client connected to the workgroup
select "schema", "table", size as mb, tbl_rows from svv_table_info order by size desc;
select sum(size) / 1024.0 as total_gb from svv_table_info;
```

Manual snapshot storage for the whole account is the metric `ServerlessUniqueSnapshotStorage` (no dimensions).

### 7.5 Check base, max and current RPU

```bash
# Configured base and max RPU, and the price-performance target
aws redshift-serverless get-workgroup --region "$REGION" --workgroup-name "$WG" \
  --query 'workgroup.{base:baseCapacity,max:maxCapacity,pricePerformance:pricePerformanceTarget}'

# RPUs actually in use: average over each 30-minute period, last 6 hours (macOS date syntax)
aws cloudwatch get-metric-statistics --region "$REGION" \
  --namespace AWS/Redshift-Serverless --metric-name ComputeCapacity \
  --dimensions Name=Workgroup,Value="$WG" \
  --start-time "$(date -u -v-6H +%FT%TZ)" --end-time "$(date -u +%FT%TZ)" \
  --period 1800 --statistics Maximum \
  --query 'sort_by(Datapoints,&Timestamp)[].{time:Timestamp,RPU:Maximum}' --output table
```

`ComputeCapacity` is the average RPU allocated over the past 30 minutes. No datapoints means nothing ran. `ComputeSeconds` gives RPU-seconds used. For per-minute detail, query `SYS_SERVERLESS_USAGE` as a superuser. It keeps 7 days of history, and `charged_seconds` is what you're billed for:

```sql
-- Per-minute RPU, storage and billed seconds
select start_time, compute_capacity, data_storage as storage_mb, charged_seconds
from sys_serverless_usage
order by start_time desc
limit 60;

-- Compute cost per day at the ap-southeast-1 rate ($0.45 per RPU-hour)
select trunc(start_time) as day, sum(charged_seconds) / 3600.0 * 0.45 as usd
from sys_serverless_usage
group by 1 order by 1;
```

### 7.6 Increase base or max RPU

`update-workgroup` changes **one setting per request**, so change base and max in separate calls. If the new base would be higher than the current max, raise the max first.

```bash
# 1. Raise max capacity (auto-scaling ceiling)
aws redshift-serverless update-workgroup --region "$REGION" --workgroup-name "$WG" --max-capacity 128

# 2. Raise base capacity (starting capacity; steps of 8 between 8 and 512)
aws redshift-serverless update-workgroup --region "$REGION" --workgroup-name "$WG" --base-capacity 32

# 3. Confirm
aws redshift-serverless get-workgroup --region "$REGION" --workgroup-name "$WG" \
  --query 'workgroup.{status:status,base:baseCapacity,max:maxCapacity}'
```

- **Running queries:** changing the base may cancel them. Change it during a quiet period.
- **Valid values:** 4, or 8–512 in steps of 8. 512 is the ceiling in ap-southeast-1.
- **Network:** with Enhanced VPC Routing, larger RPU sizes need more free IP addresses (see section 6).
- **Lowering:** use the same commands with smaller numbers. Base can't go below what the stored data needs: more than 32 TB needs at least 8, and more than 128 TB needs at least 32.

### 7.7 Cap spending with a usage limit

```bash
WG_ARN=$(aws redshift-serverless get-workgroup --region "$REGION" --workgroup-name "$WG" \
  --query 'workgroup.workgroupArn' --output text)

# Emit a CloudWatch metric after 20 RPU-hours per day (about $9 at $0.45)
aws redshift-serverless create-usage-limit --region "$REGION" \
  --resource-arn "$WG_ARN" --usage-type serverless-compute \
  --amount 20 --period daily --breach-action emit-metric

aws redshift-serverless list-usage-limits --region "$REGION" --resource-arn "$WG_ARN"
```

`--breach-action` accepts `log`, `emit-metric` or `deactivate`. `deactivate` turns off user queries until the period resets.

### 7.8 Delete the workgroup and namespace

**Warning:** deleting the namespace deletes its data. Without a final snapshot you can't get it back. Delete the workgroup first, then the namespace.

```bash
# Compute only. The namespace and its data stay.
aws redshift-serverless delete-workgroup --region "$REGION" --workgroup-name "$WG"

# Wait until the workgroup is gone (get-workgroup returns an error then)
while aws redshift-serverless get-workgroup --region "$REGION" --workgroup-name "$WG" >/dev/null 2>&1; do sleep 15; echo waiting; done

# Storage, with a final snapshot kept for 7 days. Snapshots bill until they expire or you delete them.
aws redshift-serverless delete-namespace --region "$REGION" \
  --namespace-name "$NS" \
  --final-snapshot-name vietvn-namespace-final \
  --final-snapshot-retention-period 7
```

## Sources

- [Workgroups and namespaces](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-workgroup-namespace.html)
- [Compute capacity (RPU)](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-capacity.html)
- [Considerations for Serverless](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-usage-considerations.html)
- [Serverless billing](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-billing.html)
- [Quotas](https://docs.aws.amazon.com/redshift/latest/mgmt/amazon-redshift-limits.html#serverless-limits-account)
- [Data sharing](https://docs.aws.amazon.com/redshift/latest/dg/datashare-overview.html) and [cross-Region cost control](https://docs.aws.amazon.com/redshift/latest/dg/cross-region-billing.html)
- [Serverless CloudWatch metrics](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-audit-logging.html)
- [CreateNamespace API: `adminUserPassword` vs `manageAdminPassword`](https://docs.aws.amazon.com/redshift-serverless/latest/APIReference/API_CreateNamespace.html) and [password rules (CREATE USER)](https://docs.aws.amazon.com/redshift/latest/dg/r_CREATE_USER.html)
- CLI: [create-namespace](https://docs.aws.amazon.com/cli/latest/reference/redshift-serverless/create-namespace.html), [create-workgroup](https://docs.aws.amazon.com/cli/latest/reference/redshift-serverless/create-workgroup.html), [update-workgroup](https://docs.aws.amazon.com/cli/latest/reference/redshift-serverless/update-workgroup.html), [get-namespace](https://docs.aws.amazon.com/cli/latest/reference/redshift-serverless/get-namespace.html), [create-usage-limit](https://docs.aws.amazon.com/cli/latest/reference/redshift-serverless/create-usage-limit.html), [delete-namespace](https://docs.aws.amazon.com/cli/latest/reference/redshift-serverless/delete-namespace.html)
- ap-southeast-1 prices: public price list `AmazonRedshift/current/ap-southeast-1/index.json`, published 2026-11-25

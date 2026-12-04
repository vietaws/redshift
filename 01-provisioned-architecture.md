# Redshift provisioned: architecture, node types and RMS

A provisioned cluster is a fixed set of nodes that you choose, size and pay for by the hour. On the current node families (RG and RA3), compute and storage are separate. The nodes do the processing and cache hot data on local SSD. All data is stored durably in Redshift Managed Storage (RMS), which is backed by Amazon S3.

Facts were checked against AWS documentation on 2026-11-30. Sources are listed at the end. Default Region for prices and commands: **ap-southeast-1 (Singapore)**.

## 1. Architecture at a glance

```mermaid
flowchart TB
  Client[SQL clients, BI, ETL] -->|JDBC/ODBC, Data API| Leader
  subgraph Cluster["Provisioned cluster (one AZ, or two with Multi-AZ)"]
    Leader[Leader node<br/>parse, plan, compile, aggregate]
    subgraph CN1[Compute node 1]
      S1[slice 0] --- S2[slice 1]
      SSD1[(local SSD cache)]
    end
    subgraph CN2[Compute node 2]
      S3[slice 2] --- S4[slice 3]
      SSD2[(local SSD cache)]
    end
    Leader --> CN1
    Leader --> CN2
  end
  CN1 <--> RMS[(Redshift Managed Storage<br/>Amazon S3, managed by AWS)]
  CN2 <--> RMS
```

| Component | Role |
|---|---|
| Leader node | Accepts client connections, parses SQL, builds and compiles the execution plan, sends compiled code to compute nodes, does the final aggregation, returns results. Queries that use only catalog data or leader-only functions run on the leader alone. There is one leader per cluster. You don't pay for it in a multi-node cluster. |
| Compute nodes | Run the compiled plan in parallel, exchange data with each other over a private network, and send intermediate results back to the leader. Clients never connect to them directly. |
| Slices | Partitions of a compute node. Each slice gets part of the node's memory and disk and processes its own share of every table's rows. |
| Local SSD | Tier-1 cache for hot data blocks. |
| RMS | Durable storage for all table data, on S3. Redshift moves blocks between SSD and S3 automatically, based on block temperature, block age and workload patterns. |

A single-node cluster runs the leader and compute roles on one node. AWS doesn't recommend it for production.

## 2. Node types

AWS recommends RG or RA3. Both use RMS. DC2 is no longer listed in the node-type tables. Every node in a cluster has the same type, the leader included. You can't mix types in one cluster.

### RG (Graviton)

| Node type | vCPU | RAM (GiB) | Default slices/node | RMS limit/node | Nodes at create | Max RMS per cluster |
|---|---|---|---|---|---|---|
| rg.large (single-node) | 2 | 16 | 2 | 1 TB | 1 | 1 TB |
| rg.large (multi-node) | 2 | 16 | 2 | 8 TB | 2–16 | 128 TB |
| rg.xlarge | 4 | 32 | 2 | 32 TB | 2–16 (elastic resize to 32) | 1,024 TB |
| rg.4xlarge | 16 | 128 | 8 | 128 TB | 2–32 (elastic resize to 64) | 8,192 TB |
| rg.12xlarge | 48 | 384 | 16 | 128 TB | 2–128 | 16,384 TB |

### RA3

| Node type | vCPU | RAM (GiB) | Default slices/node | RMS limit/node | Nodes at create | Max RMS per cluster |
|---|---|---|---|---|---|---|
| ra3.large (single-node) | 2 | 16 | 2 | 1 TB | 1 | 1 TB |
| ra3.large (multi-node) | 2 | 16 | 2 | 8 TB | 2–16 | 128 TB |
| ra3.xlplus (single-node) | 4 | 32 | 2 | 4 TB | 1 | 4 TB |
| ra3.xlplus (multi-node) | 4 | 32 | 2 | 32 TB | 2–16 (elastic resize to 32) | 1,024 TB |
| ra3.4xlarge | 12 | 96 | 4 | 128 TB | 2–32 (elastic resize to 64) | 8,192 TB |
| ra3.16xlarge | 48 | 384 | 16 | 128 TB | 2–128 | 16,384 TB |

The RMS limit per node is a hard limit. The cluster limit is the per-node limit multiplied by the node count. See [05-rms-sizing.md](05-rms-sizing.md).

### RG vs RA3

| | RG | RA3 |
|---|---|---|
| CPU | AWS Graviton | x86 |
| Price-performance | Better. The pricing page shows rg.4xlarge at a lower hourly price than ra3.4xlarge, with more vCPU and RAM | Previous generation |
| Data lake queries (S3) | Run on the cluster's own compute, with no Spectrum fee. They share CPU with warehouse queries | Run on Redshift Spectrum, a separate fleet billed per TB scanned |
| Manual snapshot billing | Unique blocks across all snapshots | Snapshot size at backup storage rates |
| Region availability | Subset of Regions (ap-southeast-1 included) | Wider |

AWS doesn't officially expand the names "RG" or "RA3". Treat them as identifiers.

## 3. Redshift Managed Storage (RMS)

- **What it is:** a storage tier that AWS manages, backed by S3. It doesn't appear in your account.
- **What it holds:** all stored table data, whether or not anything queries it.
- **Cache:** each node's local SSD caches hot blocks. When the cache is full, cold blocks are evicted and fetched again from S3 when a query needs them. You don't control what stays in the cache directly.
- **Performance:** AWS doesn't publish IOPS or throughput figures, and you can't configure them. RG and RA3 use Nitro-based high-bandwidth networking to move blocks between nodes and S3.
- **Availability:** RMS data is shared across the AZs in the Region. That's why Multi-AZ doesn't double the storage cost.
- **Billing:** GB-month for data actually stored after compression, calculated hourly. Transfer between nodes and RMS is free. See [04-pricing.md](04-pricing.md).

## 4. How data is written and read

```mermaid
flowchart LR
  subgraph Write["WRITE: COPY, INSERT, CTAS, zero-ETL"]
    A[Source: S3, stream, OLTP] --> L[Leader: assign rows to slices by DISTSTYLE]
    L --> S[Slices: sort, encode/compress into 1 MB column blocks]
    S --> C[(Local SSD)]
    S --> R[(RMS on S3)]
  end
  subgraph Read["READ: SELECT"]
    Q[Leader: plan] --> S2[Each slice reads only its own blocks]
    S2 -->|cache hit| C2[(Local SSD)]
    S2 -->|cache miss| R2[(RMS fetch, then cached)]
    S2 --> J[Redistribute or broadcast if join keys are not co-located]
    J --> Q2[Leader: final aggregation, return]
  end
```

### Distribution (applied on write)

Distribution is set **per table**. It decides which slice owns each **row**.

| Style | Placement | Use for |
|---|---|---|
| AUTO (default) | Redshift picks one of the styles below and may change it in the background as the table grows | Most tables |
| EVEN | Round-robin across slices | Tables not joined, or with no clear key |
| KEY | Rows with the same value in the one chosen column go to the same slice | Large tables joined on that column |
| ALL | Full copy of the table on every node. Storage is multiplied by the node count | Small, slow-changing dimension tables |

- **Changing the style:** run `ALTER TABLE t ALTER DISTSTYLE KEY DISTKEY col;` (or `EVEN`, `ALL`, `AUTO`). If ALTER isn't supported for the case, do a deep copy.
- **Checking:** query `svv_table_info.diststyle` and `skew_rows`, or `pg_class_info`.

### Compression (applied on write)

`ENCODE AUTO` is the default. Each column is encoded as rows are added, for example AZ64 for numeric and date types. Compression runs on compute, so the cluster must be running and billing while you load.

### Checking slices

```sql
-- Slices per node on a running cluster
select node, count(*) as slices from stv_slices group by node order by node;
```

No CLI command returns slice counts. Use the node-type tables above, or `aws redshift describe-node-configuration-options --region ap-southeast-1 --cluster-identifier <name> --action-type resize-cluster` to list possible resize targets.

## 5. High availability

| | Single-AZ | Multi-AZ (RG/RA3 only) |
|---|---|---|
| Compute | One leader and N compute nodes in one AZ. No standby | A second full set of compute in another AZ behind the same endpoint |
| Node failure | AWS replaces the node, with a short outage | Fails over to the secondary. A new secondary is created in a third AZ |
| Data | Safe in RMS | Safe in RMS. RPO is typically zero |
| SLA | 99.9% | 99.99% |
| Cost | Base | Double the compute. Storage unchanged |
| In-flight queries on failover | n/a | May be dropped. Retry them |

The docs don't describe how leader nodes are laid out in Multi-AZ. Test a failover with `aws redshift failover-primary-compute --region ap-southeast-1 --cluster-identifier <name>`.

## 6. AWS CLI: list, create and delete clusters

All commands use ap-southeast-1. Replace the subnet and security group IDs with your own. Clusters bill from the moment they're created until they're deleted, so run the delete step when you finish.

| Cluster | Node-hour price (ap-southeast-1, price list 2026-11-25) | Running 24/7 for a month |
|---|---|---|
| 1 × rg.large (single-node) | $0.4564 | about $333 |
| 2 × rg.large (multi-node) | 2 × $0.4564 = $0.9128 | about $666 |

RMS storage is extra, at $0.0261 per GB-month. See [04-pricing.md](04-pricing.md).

### 6.1 Set the Region and check the node type

```bash
REGION=ap-southeast-1

# Check that rg.large can be ordered here, and in which AZs
aws redshift describe-orderable-cluster-options \
  --region "$REGION" --node-type rg.large \
  --query 'OrderableClusterOptions[].{type:ClusterType,version:ClusterVersion,azs:join(`,`,AvailabilityZones[].Name)}' \
  --output table
```

### 6.2 List clusters

```bash
aws redshift describe-clusters --region "$REGION" \
  --query 'Clusters[].{id:ClusterIdentifier,status:ClusterStatus,node:NodeType,nodes:NumberOfNodes,az:AvailabilityZone,multiAz:MultiAZ,endpoint:Endpoint.Address}' \
  --output table

# One cluster, full detail
aws redshift describe-clusters --region "$REGION" --cluster-identifier vietvn-rg-single
```

### 6.3 Create a cluster subnet group (once per VPC)

If `create-cluster` gets no subnet group, the CLI reference says the cluster is deployed outside a VPC. RG and RA3 need a VPC, so create a subnet group first. Use private subnets in at least two AZs.

```bash
aws redshift create-cluster-subnet-group --region "$REGION" \
  --cluster-subnet-group-name vietvn-redshift-subnets \
  --description "Private subnets for Redshift" \
  --subnet-ids subnet-aaaa1111 subnet-bbbb2222
```

### 6.4 Create a single-node cluster (smallest RG: rg.large)

A single-node rg.large is good for learning only. It can hold at most 1 TB in RMS, and the leader and compute roles share one node.

```bash
aws redshift create-cluster --region "$REGION" \
  --cluster-identifier vietvn-rg-single \
  --cluster-type single-node \
  --node-type rg.large \
  --db-name dev \
  --master-username awsadmin \
  --manage-master-password \
  --cluster-subnet-group-name vietvn-redshift-subnets \
  --vpc-security-group-ids sg-0123456789abcdef0 \
  --no-publicly-accessible \
  --encrypted \
  --tags Key=Project,Value=redshift-demo Key=Owner,Value=vietvn

aws redshift wait cluster-available --region "$REGION" --cluster-identifier vietvn-rg-single
```

`--manage-master-password` stores the admin password in AWS Secrets Manager, so no password appears in your shell history. Find the secret with `--query 'Clusters[0].MasterPasswordSecretArn'` on `describe-clusters`.

### 6.5 Create a 2-node cluster (rg.large)

```bash
aws redshift create-cluster --region "$REGION" \
  --cluster-identifier vietvn-rg-2node \
  --cluster-type multi-node \
  --number-of-nodes 2 \
  --node-type rg.large \
  --db-name dev \
  --master-username awsadmin \
  --manage-master-password \
  --cluster-subnet-group-name vietvn-redshift-subnets \
  --vpc-security-group-ids sg-0123456789abcdef0 \
  --no-publicly-accessible \
  --encrypted \
  --tags Key=Project,Value=redshift-demo Key=Owner,Value=vietvn

aws redshift wait cluster-available --region "$REGION" --cluster-identifier vietvn-rg-2node
```

This gives one leader node (free) and 2 compute nodes with 2 slices each, for 4 slices in total. RMS capacity is 16 TB. For a bigger node, change `--node-type` to `rg.xlarge` (multi-node only) and keep `--number-of-nodes 2`.

### 6.6 Pause and resume (stop compute billing without deleting)

```bash
aws redshift pause-cluster  --region "$REGION" --cluster-identifier vietvn-rg-2node
aws redshift resume-cluster --region "$REGION" --cluster-identifier vietvn-rg-2node
```

While the cluster is paused you pay only for backup storage.

### 6.7 Delete a cluster

**Warning:** you can't cancel or undo `delete-cluster`. Without a final snapshot, the data is gone. Check that `--cluster-identifier` is the cluster you mean.

```bash
# Option A (recommended): keep a final snapshot. Snapshots bill until you delete them.
aws redshift delete-cluster --region "$REGION" \
  --cluster-identifier vietvn-rg-2node \
  --final-cluster-snapshot-identifier vietvn-rg-2node-final \
  --final-cluster-snapshot-retention-period 7

# Option B: no final snapshot. Use only for throwaway clusters.
aws redshift delete-cluster --region "$REGION" \
  --cluster-identifier vietvn-rg-single \
  --skip-final-cluster-snapshot

aws redshift wait cluster-deleted --region "$REGION" --cluster-identifier vietvn-rg-2node

# Check for leftover manual snapshots, which keep billing
aws redshift describe-cluster-snapshots --region "$REGION" --snapshot-type manual \
  --query 'Snapshots[].{id:SnapshotIdentifier,cluster:ClusterIdentifier,sizeMB:TotalBackupSizeInMegaBytes,created:SnapshotCreateTime}' \
  --output table
```

`--final-cluster-snapshot-retention-period` is in days. The default is `-1`, which keeps the snapshot forever.

## Sources

- [Provisioned clusters and node types](https://docs.aws.amazon.com/redshift/latest/mgmt/working-with-clusters.html)
- [Data warehouse system architecture](https://docs.aws.amazon.com/redshift/latest/dg/c_high_level_system_architecture.html)
- [RG and RA3 considerations](https://docs.aws.amazon.com/redshift/latest/mgmt/managing-cluster-considerations.html)
- [Distribution styles](https://docs.aws.amazon.com/redshift/latest/dg/c_choosing_dist_sort.html)
- [Compression encodings](https://docs.aws.amazon.com/redshift/latest/dg/c_Compression_encodings.html)
- [STV_SLICES](https://docs.aws.amazon.com/redshift/latest/dg/r_STV_SLICES.html)
- [Multi-AZ deployment](https://docs.aws.amazon.com/redshift/latest/mgmt/managing-cluster-multi-az.html) and [Multi-AZ failover](https://docs.aws.amazon.com/redshift/latest/mgmt/test-cluster-multi-az.html)
- CLI: [create-cluster](https://docs.aws.amazon.com/cli/latest/reference/redshift/create-cluster.html), [delete-cluster](https://docs.aws.amazon.com/cli/latest/reference/redshift/delete-cluster.html), [describe-clusters](https://docs.aws.amazon.com/cli/latest/reference/redshift/describe-clusters.html)
- ap-southeast-1 prices: public price list `AmazonRedshift/current/ap-southeast-1/index.json`, published 2026-11-25

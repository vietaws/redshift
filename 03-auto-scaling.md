# Scaling: provisioned vs Serverless

Provisioned clusters never add nodes by themselves. You resize them, manually or on a schedule, and concurrency scaling only adds temporary capacity for bursts of concurrent queries. Serverless scales compute automatically between the base RPU and the max capacity you set. Neither option raises its storage limit for you.

Facts were checked against AWS documentation on 2026-11-30. Sources are listed at the end. Default Region for prices and commands: **ap-southeast-1 (Singapore)**, where the maximum Serverless base is 512 RPU.

## 1. Comparison

| Dimension | Provisioned (RG/RA3) | Serverless |
|---|---|---|
| Compute for heavier queries | **Manual** elastic or classic resize. Can be scheduled | **Automatic**, from base RPU up to max capacity |
| Bursts of concurrent queries | Concurrency scaling: temporary extra clusters, if turned on in WLM | Included in auto-scaling |
| Scaling down | You resize down or pause | Automatic, back toward base. May stay higher for a while after load drops |
| Storage growth | Automatic up to per-node RMS limit × node count, then **manual resize** | Automatic up to the limit for the base RPU, then **manually raise the base** |
| Idle | Pause/resume (manual or scheduled). Backup storage still billed while paused | Free compute while idle |
| Cost control | Fixed node count. Concurrency scaling usage limits | Max capacity (RPU), max RPU-hours usage limits, price-performance target |

## 2. Provisioned

### Elastic resize

- **Speed:** about 10 minutes on average. AWS recommends it as the first option.
- **Same node type:** in-place. The cluster is unavailable for a few minutes while metadata moves. Most queries are held, but some may be dropped. Data is redistributed to slices in the background.
- **New node type** (for example rg.large to rg.xlarge): a snapshot is taken and a new cluster is created. The cluster is **read-only** during the data transfer. All connections and running queries are dropped at the endpoint switch, and the endpoint name doesn't change.
- **Slices:** the total slice count stays the same.
- **Not supported:** cancelling, or moving a single-node cluster to multi-node (use classic resize for that).

| Original node type | Growth limit | Reduction limit |
|---|---|---|
| rg.12xlarge, rg.4xlarge, ra3.16xlarge, ra3.4xlarge | 4x | To 1/4 |
| rg.xlarge, rg.large, ra3.large | 2x | To 1/2 |
| ra3.xlplus | 2x | To 1/4 |

Limits count from the original node count, or from the last classic resize.

### Classic resize

Use it when the change is outside elastic resize limits.
- **Process:** creates a target cluster and migrates data by backup and restore. The source restarts and is unavailable for a few minutes, then accepts reads and writes while migration continues.
- **Side effects:** queries are dropped, and system tables aren't kept. Slice count can change, which can leave tables partly unsorted until auto vacuum catches up.
- **Prerequisite:** a manual snapshot no more than 10 hours old.

### Scheduled resize and pause

`aws redshift create-scheduled-action` can resize up before peak hours, resize down after, or pause and resume dev clusters. It needs an IAM role that Redshift's scheduler can assume. Replace `redshift-scheduler-role` in the example with your role name.

```bash
REGION=ap-southeast-1

# Elastic resize now: 2 -> 4 nodes, same node type (add --classic for a classic resize)
aws redshift resize-cluster --region "$REGION" --cluster-identifier vietvn-rg-2node --number-of-nodes 4

# Change node type with elastic resize: rg.large -> rg.xlarge
aws redshift resize-cluster --region "$REGION" --cluster-identifier vietvn-rg-2node \
  --node-type rg.xlarge --number-of-nodes 2

# Scheduled: grow to 4 nodes at 07:00 UTC on weekdays
aws redshift create-scheduled-action --region "$REGION" \
  --scheduled-action-name vietvn-scale-up-weekday \
  --schedule "cron(0 7 ? * MON-FRI *)" \
  --target-action '{"ResizeCluster":{"ClusterIdentifier":"vietvn-rg-2node","NumberOfNodes":4}}' \
  --iam-role "arn:aws:iam::$(aws sts get-caller-identity --query Account --output text):role/redshift-scheduler-role"
```

Concurrency scaling after the free credits is billed per node-second at the main cluster's rate. In ap-southeast-1 that's $0.00013 for rg.large and $0.00101 for rg.4xlarge (price list 2026-11-25).

### Concurrency scaling

- **Setup:** turn it on per WLM queue (`Concurrency Scaling mode = auto`). Queries that would wait in the queue go to a temporary cluster.
- **Supported statements:** reads and common writes: COPY, INSERT, DELETE, UPDATE, CTAS, VACUUM.
- **Eligibility:** multi-node RG/RA3 clusters with at most 32 compute nodes, and created with at most 32.
- **Cost:** 1 free hour of credit per 24 hours of cluster runtime, up to 30 hours banked. After that, the per-second on-demand rate of the main cluster, with a 1-minute minimum each time it activates. Number of clusters is controlled by `max_concurrency_scaling_clusters` (default 1).
- **Scope:** adds compute for concurrency only. It doesn't add storage or make a single query faster.

## 3. Serverless

### Automatic scaling

- **Trigger:** compute scales above the base when load rises, using the steps 4→8 by 4, 8→512 by 8, and 512→1024 by 32. You aren't charged for startup time.
- **Speed:** AWS doesn't publish scale-up or scale-down times. Scaling down can lag after load drops. Set max capacity and RPU-hours limits to guard against cost.
- **Cost:** scaled RPUs cost the same per RPU-hour as base RPUs.

### Base-specific behavior

| Base | Behavior |
|---|---|
| 4 | First step up is 8 (12 is never used). Once above 4, the docs say it won't scale back down to 4. Set the base again to return to 4 |
| 8 | Scales up in steps of 8 and back toward 8 after load drops |
| Any | Changing the base yourself may cancel running queries |

### AI-driven scaling (price-performance target)

- **Default:** on for new workgroups, set to **Balanced**.
- **Settings:** a slider from *Optimizes for cost* through *Balanced* to *Optimizes for performance*, with two in-between positions.
- **How it works:** learns from workload history. Monitor for 1–3 days after changing the setting. AWS recommends it for workloads with a base of 8–512 RPU.
- **Limits:** max capacity and max RPU-hours always apply, whatever the slider says.

### Storage forces a manual base change

Auto-scaling doesn't change the base. If stored data grows past 32 TB at base 4, or past 128 TB at base 8–24, raise the base yourself.

## 4. Scenarios

| Scenario | Provisioned | Serverless |
|---|---|---|
| Nightly ETL spike, quiet days | Scheduled elastic resize up and down, or concurrency scaling | Scales automatically, idle is free |
| Monday-morning BI rush, 100+ users | Concurrency scaling on the BI queue | Scales automatically, bounded by max capacity |
| Steady 24/7 load | Fixed size plus reserved nodes | Base sized to steady load plus Serverless Reservations |
| Data grows past the storage limit | Elastic resize to more nodes or a larger type | Raise base RPU |
| Dev/test used office hours only | Scheduled pause/resume | Nothing to do |

## 5. Monitoring

| What | Provisioned | Serverless |
|---|---|---|
| Capacity in use | CloudWatch `CPUUtilization`, `PercentageDiskSpaceUsed` | CloudWatch `ComputeCapacity` (`AWS/Redshift-Serverless`) |
| Per-query detail | `stl_query.concurrency_scaling_status`, `SVCS_CONCURRENCY_SCALING_USAGE` | `SYS_SERVERLESS_USAGE.compute_capacity` joined to `SYS_QUERY_HISTORY` by time |
| Resize progress | `SYS_RESTORE_STATE`, `SYS_RESTORE_LOG` | n/a |

## Sources

- [Resizing a cluster](https://docs.aws.amazon.com/redshift/latest/mgmt/resizing-cluster.html)
- [Concurrency scaling](https://docs.aws.amazon.com/redshift/latest/dg/concurrency-scaling.html)
- [Serverless compute capacity](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-capacity.html)
- [Serverless billing](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-billing.html)
- [Redshift pricing](https://aws.amazon.com/redshift/pricing/)

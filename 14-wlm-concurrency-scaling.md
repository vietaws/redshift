# Redshift WLM and concurrency scaling

Workload management (WLM) decides which queue a query enters and how much concurrency and memory it gets. Concurrency scaling (CS) is an optional WLM queue setting that sends queries to temporary extra clusters when the main cluster is full. Both are provisioned-cluster features. Serverless has no CS and no queue priority, but it does support queues with query monitoring rules.

Facts were checked against AWS documentation on 2026-12-04. Sources are listed at the end. Default Region for prices and commands: **ap-southeast-1 (Singapore)**, where CS is available.

## 1. How the pieces fit

```mermaid
flowchart LR
  Q[Query] --> R{Queue assignment<br/>user group, role,<br/>query group}
  R --> SQA[SQA fast lane<br/>short read queries]
  R --> Q1[Queue ETL<br/>priority High]
  R --> Q2[Queue BI<br/>priority Normal<br/>CS = auto]
  Q2 -- slots full --> CS[Concurrency scaling<br/>cluster]
  Q1 --> Main[Main cluster]
  Q2 --> Main
  SQA --> Main
  QMR[Query monitoring rules<br/>log, abort,<br/>change priority] -. evaluated every 10 s .-> Main
```

| Feature | What it does | Applies to |
|---|---|---|
| WLM queues | Group queries and set priority, concurrency, memory | Provisioned (full), Serverless (queues and QMR only) |
| Query priority | Higher priority queries get admitted first and get more resources | Provisioned, automatic WLM only |
| Short query acceleration (SQA) | Runs predicted-short SELECT and CTAS queries in a dedicated space, ahead of queued long queries | Provisioned |
| Query monitoring rules (QMR) | Take an action when a query crosses a metric threshold | Provisioned and Serverless |
| Concurrency scaling | Adds temporary clusters for queued eligible queries | Provisioned only |

## 2. WLM modes (provisioned)

| | Automatic WLM | Manual WLM |
|---|---|---|
| Concurrency and memory | Redshift decides per query. Heavy queries lower concurrency, light ones raise it | You set slots and memory % per queue |
| Queues | Up to 8 (service classes 100–107), each with a priority | Up to 8, max 50 slots per queue. AWS recommends 15 or fewer slots in total |
| Idle capacity | Used by whichever queue needs it | Wasted in a static partition |
| QMR actions | log, abort, change priority | log, hop, abort |
| Recommendation | Use in most cases | Only for specialized cases that need hard concurrency control |

- Switching modes puts the cluster in `pending reboot`. Create a new parameter group for the switch.
- The default parameter group uses automatic WLM.
- WLM is configured in the `wlm_json_configuration` parameter of a parameter group. Some properties are static and need a reboot, others are dynamic. See the "WLM dynamic and static configuration properties" page.

### Queue assignment

A queue can match on user group, user role or query group. A query group is just a label that you set in the session:

```sql
SET query_group TO 'reporting';
SELECT ...;
RESET query_group;
```

Wildcards (`*` for any characters, `?` for one character, case-insensitive) work only if you turn them on in the queue. Superusers have a separate reserved queue, reached with `SET query_group TO 'superuser'`.

### Query priority (automatic WLM)

Priorities from high to low are `HIGHEST`, `HIGH`, `NORMAL` (default), `LOW`, `LOWEST`. `CRITICAL` is above `HIGHEST`, only superusers can set it, only one `CRITICAL` query runs at a time, and rollbacks always run as `CRITICAL`. Lower priority queries don't starve, they run more slowly.

Example `wlm_json_configuration` with three priorities and CS on the reporting queue:

```json
[
  { "user_group": ["ingest"],    "priority": "highest", "queue_type": "auto" },
  { "user_group": ["reporting"], "priority": "normal",  "queue_type": "auto",
    "concurrency_scaling": "auto" },
  { "user_group": ["analytics"], "priority": "low",     "queue_type": "auto", "auto_wlm": true }
]
```

Apply it with the CLI. Replace `my-wlm-pg` with your parameter group name.

```bash
aws redshift modify-cluster-parameter-group --region ap-southeast-1 \
  --parameter-group-name my-wlm-pg \
  --parameters ParameterName=wlm_json_configuration,ParameterValue="$(cat wlm.json | jq -c .)"
```

The AWS docs recommend generating the JSON in the console first, then copying it.

### Query monitoring rules

| Item | Value |
|---|---|
| Rules | Up to 25 per queue, 25 across all queues |
| Predicates | 1 to 3 per rule, each is metric, operator (`=`, `<`, `>`) and value. All must match |
| Evaluation | Every 10 seconds |
| Actions (least to most severe) | `log`, `hop` (manual WLM only), `abort`, `change_query_priority` (automatic WLM only) |
| Exceptions | QMR doesn't stop COPY and maintenance statements (ALTER, ANALYZE, VACUUM). Hop only applies to CTAS and read-only queries |
| Where it's logged | `STL_WLM_RULE_ACTION`. Live metrics are in `STV_QUERY_METRICS`, finished ones in `STL_QUERY_METRICS` |
| Preferred over | The `max_execution_time` WLM timeout. AWS recommends a QMR instead |

Examples:

```json
"rules": [
  { "rule_name": "abort_long_high",
    "predicate": [
      { "metric_name": "query_cpu_time", "operator": ">", "value": 600 },
      { "metric_name": "query_priority", "operator": "=", "value": "high" } ],
    "action": "abort" },
  { "rule_name": "demote_spillers",
    "predicate": [
      { "metric_name": "query_temp_blocks_to_disk", "operator": ">", "value": 1000000 },
      { "metric_name": "query_priority", "operator": "=", "value": "normal" } ],
    "action": "change_query_priority", "value": "lowest" }
]
```

### Short query acceleration

SQA is on by default in new parameter groups. A machine-learning model predicts runtime for eligible queries (SELECT and CTAS). A query predicted to run shorter than the SQA maximum runtime skips the queue. The maximum runtime is dynamic by default, or fixed at 1–20 seconds. AWS recommends keeping it dynamic. A query that exceeds the limit moves to the first matching queue. SQA uses service class 14.

## 3. Concurrency scaling

### How it works

1. You set **Concurrency Scaling mode = auto** on a queue.
2. When the queue's slots are full, eligible queries go to a CS cluster. When slots free up on the main cluster, new queries go back to it.
3. Users see current data on either cluster.
4. `max_concurrency_scaling_clusters` caps how many CS clusters run. Values are 0–10, default 1. It is an adjustable quota.

### Supported work

- Reads, such as dashboard queries.
- Writes: COPY, INSERT, DELETE, UPDATE, CTAS, VACUUM, manual MV refresh and automatic vacuum.
- CS for writes works only on RG and RA3 nodes.
- Credit accrual applies to both reads and writes.

### Requirements

| Requirement | Detail |
|---|---|
| Node type | rg.large, rg.xlarge, rg.4xlarge, rg.12xlarge, ra3.large, ra3.xlplus, ra3.4xlarge, ra3.16xlarge |
| Size | At most 32 compute nodes, and the cluster must also have been created with 32 or fewer |
| Topology | EC2-VPC, multi-node |

### Not eligible (the query stays on the main cluster)

- Tables with interleaved sort keys.
- Temporary tables.
- Python and Lambda UDFs.
- System tables, PostgreSQL catalog tables and no-backup tables.
- External resources behind restrictive network or VPC configuration.
- COPY and UNLOAD where the S3 or DynamoDB policy restricts by `aws:sourceVpc`, `aws:sourceVpce` or `aws:sourceIp`.
- Writes to DISTSTYLE ALL tables or tables with identity columns.
- Most DDL, and `ANALYZE` for COPY.
- A transaction that has an unsupported write before a supported write. The whole transaction stays on the main cluster.

### Cost

| Item | Detail |
|---|---|
| Rate | Per-second on-demand rate of your cluster (node type × node count), per CS cluster |
| Minimum | One minute each time a CS cluster is activated |
| Not billed | Startup and shutdown time, and idle time |
| Free credits | 1 hour earned per 24 hours per active main cluster. Bank up to 30 hours. Credits don't expire while the cluster exists, and can only be used after they're earned |

AWS's own example: a 10-node rg.4xlarge cluster in us-west-1 costs $33.66/hr, which is $0.00935/s. Two CS clusters running 5 minutes past the free credits cost 2 × 300 s × $0.00935 = **$5.61**. Check the pricing page for current Singapore rates before budgeting.

Cost control: set `max_concurrency_scaling_clusters`, and add a CS usage limit with a breach action:

```bash
aws redshift create-usage-limit --region ap-southeast-1 \
  --cluster-identifier my-cluster \
  --feature-type concurrency-scaling \
  --limit-type time --amount 60 --period daily \
  --breach-action emit-metric
```

`--amount` is in minutes. Breach actions are `log`, `emit-metric` and `disable`. Verify the flag values with `aws redshift create-usage-limit help` for your CLI version.

## 4. Serverless

| Topic | Behavior |
|---|---|
| Scaling | Automatic RPU scaling between base and max capacity. No separate CS and no CS charge |
| Billing | RPU-hours per second, 60-second minimum |
| Queues | Up to 8 queues, matched on `user_role` and `query_group`. Up to 25 rules in total, 3 predicates per rule, rule names unique globally |
| QMR actions | `abort` and `log` only |
| Not supported | `priority`, `queue_type`, `auto_wlm`, `concurrency_scaling`, `query_concurrency`, `memory_percent_to_use`, `user_group`, `short_query_queue`, `max_execution_time`, hop, change_query_priority |
| Irreversible | Enabling queues on a workgroup is permanent. You can't go back to queue-less monitoring |
| Config | Console (workgroup **Limits** tab), or `wlm_json_configuration` through `create-workgroup` and `update-workgroup` |

Serverless queue example (dashboards aborted at 60 seconds, ETL logged at 1 hour):

```json
[
  { "name": "dashboard", "user_role": ["analyst"], "query_group": ["reporting"],
    "rules": [ { "rule_name": "short_timeout",
      "predicate": [ { "metric_name": "query_execution_time", "operator": ">", "value": 60 } ],
      "action": "abort" } ] },
  { "name": "etl", "user_role": ["data_scientist"],
    "rules": [ { "rule_name": "long_timeout",
      "predicate": [ { "metric_name": "query_execution_time", "operator": ">", "value": 3600 } ],
      "action": "log" } ] }
]
```

For capacity and cost control on Serverless, use Base RPU, Max capacity and RPU-hour usage limits. See `03-auto-scaling.md`.

## 5. Monitoring

| Question | Query or view |
|---|---|
| Is automatic WLM on? | `select * from stv_wlm_service_class_config where service_class >= 100;` |
| Is SQA on? | `select * from stv_wlm_service_class_config where service_class = 14;` |
| Queue time vs execution per queue | `select service_class, final_state, count(*), avg(total_exec_time), avg(total_queue_time) from stl_wlm_query where userid >= 100 group by 1,2 order by 1,2;` |
| Live queue state and priority | `STV_WLM_QUERY_STATE` (`query_priority` column) |
| Did a QMR fire? | `STL_WLM_RULE_ACTION` |
| Did a query run on CS? | `stl_query.concurrency_scaling_status = 1`, or the console **Query monitoring** tab, **Workload concurrency** |
| CS usage and cost | `SVCS_CONCURRENCY_SCALING_USAGE`, CloudWatch `ConcurrencyScalingSeconds` and `ConcurrencyScalingActiveClusters` |

## 6. Best practices

1. **Use automatic WLM** and express importance with priority instead of slot counts.
2. **Build queues per workload** (ETL, BI, data science), not per team.
3. **Enable CS only on queues that queue up**, usually BI and ad hoc. A burst of ETL on a High queue is a better fit for priority than for CS.
4. **Check eligibility** before relying on CS. Interleaved keys, temp tables and Python UDFs keep queries on the main cluster without any error.
5. **Cap spend:** set `max_concurrency_scaling_clusters` deliberately and add a usage limit with an alarm.
6. **Add QMR guardrails:** abort runaway queries, log nested-loop joins, demote heavy spillers.
7. **Leave SQA on** and keep the maximum runtime dynamic.
8. **Size the main cluster for the baseline.** CS is burst capacity. If CS runs most of the day, resize, buy reserved nodes or move to Serverless.
9. **Change WLM through a new parameter group** and plan for the reboot when switching modes.

## 7. Scenarios

| Scenario | Provisioned | Serverless |
|---|---|---|
| Monday-morning BI rush, 100+ users | CS on the BI queue, `max_concurrency_scaling_clusters` = 2–3 | Auto-scaling up to Max capacity |
| ETL must not be slowed by ad hoc queries | ETL queue at High, analytics at Low | Separate workgroups per workload, with data sharing |
| Analyst runs a bad query for hours | QMR abort on `query_execution_time` | Queue QMR abort |
| Many tiny dashboard queries stuck behind long ones | SQA on, plus CS on the BI queue | Auto-scaling |
| Steady 24/7 load with rare spikes | Reserved nodes for the baseline, free CS credits for spikes | Base RPU plus Serverless Reservations |
| Spiky or unpredictable load | CS plus scheduled resize | Serverless |

## Sources

- [Workload management](https://docs.aws.amazon.com/redshift/latest/dg/cm-c-implementing-workload-management.html)
- [Implementing automatic WLM](https://docs.aws.amazon.com/redshift/latest/dg/automatic-wlm.html)
- [Query priority](https://docs.aws.amazon.com/redshift/latest/dg/query-priority.html)
- [WLM query monitoring rules](https://docs.aws.amazon.com/redshift/latest/dg/cm-c-wlm-query-monitoring-rules.html)
- [Short query acceleration](https://docs.aws.amazon.com/redshift/latest/dg/wlm-short-query-acceleration.html)
- [Concurrency scaling](https://docs.aws.amazon.com/redshift/latest/dg/concurrency-scaling.html)
- [max_concurrency_scaling_clusters](https://docs.aws.amazon.com/redshift/latest/dg/r_max_concurrency_scaling_clusters.html)
- [Serverless: setting query queues](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-workgroup-query-queues.html)
- [Redshift pricing](https://aws.amazon.com/redshift/pricing/)

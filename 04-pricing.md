# Pricing: provisioned vs Serverless

Both options bill compute and storage separately. Provisioned bills node-hours while the cluster runs, busy or idle. Serverless bills RPU-seconds only while work runs. Storage is RMS at the same GB-month rate in both, charged on the data actually stored after compression.

Default Region: **ap-southeast-1 (Singapore)**. Prices below come from the AWS public price list published 2026-11-25 (checked 2026-11-30). They change, so treat them as a dated snapshot for learning and estimates.

## 1. Billing model

| Item | Provisioned (RG/RA3) | Serverless |
|---|---|---|
| Compute unit | Node-hour per compute node. Leader is free in multi-node clusters | RPU-hour |
| Metering | Hourly rate, billed per second after a status change (create, delete, pause, resume) | Per second, **60-second minimum** |
| Idle | Full price unless paused. Paused clusters pay only backup storage | **$0 compute** |
| Storage | RMS, GB-month | RMS, GB-month, same rate |
| Data lake queries (S3) | RA3: Spectrum, **$5 per TB scanned**, 10 MB minimum per query. RG: no Spectrum fee, uses cluster compute | Included in RPU-hours |
| Concurrency scaling | 1 free hour per day (up to 30 h banked), then per-second on-demand rate | Included |
| Multi-AZ | Double the compute. Storage unchanged | n/a |
| Commitment discounts | Reserved nodes, 1 or 3 years (No, Partial, All Upfront). Tied to the node type | Serverless Reservations, 1 or 3 years (see section 2) |
| Spot | **Not available** | n/a |
| Database Savings Plans | Redshift not listed | Redshift not listed |
| Free trial | Provisioned trial where Serverless isn't available | $300 credit, expires after 90 days |

## 2. Price list: ap-southeast-1 (on-demand, USD)

### Compute

| Item | Price | Per month running 24/7 (730 h) |
|---|---|---|
| rg.large | $0.4564 per node-hour | $333.17 per node |
| rg.xlarge | $0.9121 per node-hour | $665.83 per node |
| rg.4xlarge | $3.6484 per node-hour | $2,663.33 per node |
| rg.12xlarge | $10.9452 per node-hour | $7,990.00 per node |
| ra3.large | $0.652 per node-hour | $475.96 per node |
| ra3.xlplus | $1.303 per node-hour | $951.19 per node |
| ra3.4xlarge | $3.909 per node-hour | $2,853.57 per node |
| ra3.16xlarge | $15.636 per node-hour | $11,414.28 per node |
| Serverless | $0.45 per RPU-hour | n/a, billed only while running |
| Serverless Reservation, 1-yr, no upfront | $0.351 per RPU-hour (22% below on-demand) | Billed every hour of the term for the reserved RPUs |

### Storage, backup and other

| Item | Price |
|---|---|
| RMS (every RG/RA3 type and Serverless) | $0.0261 per GB-month |
| Manual snapshots: RG and Serverless (unique blocks) | $0.025 per GB-month |
| Backup storage beyond the free allocation (first 50 TB per month) | $0.025 per GB-month |
| Redshift Spectrum (RA3 only) | $5.00 per TB scanned |
| Concurrency scaling, after free credits | Per node-second, for example $0.00013 for rg.large and $0.00101 for rg.4xlarge |
| Cross-Region data sharing or snapshot copy transfer | $0.09 per GB |

### us-east-1 for comparison (pricing page examples)

| Item | us-east-1 | ap-southeast-1 |
|---|---|---|
| rg.4xlarge per node-hour | $3.04267 | $3.6484 |
| ra3.4xlarge per node-hour | $3.26 | $3.909 |
| RMS per GB-month | $0.024 | $0.0261 |

## 3. Storage and backup rules

| | Provisioned RA3 | Provisioned RG | Serverless |
|---|---|---|---|
| Primary data | RMS, GB-month, calculated hourly | RMS | RMS |
| Automated backups | Automated snapshots free, kept up to 35 days | Same | Recovery points free for 24 h, every 30 min. Kept longer, they're billed as RMS |
| Manual snapshots | Backup storage on snapshot size. Example: 10 TB data + 30 TB snapshots = 10 TB RMS + 30 TB backup | Unique blocks across all snapshots | Unique blocks |
| After deleting the cluster or namespace | Manual snapshots bill until you delete them | Same | Same |

## 4. Other charges

- **Data transfer:** free between Redshift and S3 in the same Region for load, unload, backup and restore. JDBC/ODBC traffic in a VPC pays standard data transfer.
- **Cross-Region data sharing:** the consumer pays transfer per query, on bytes scanned (rounded up to the next MB, 10 MB minimum).
- **Cross-Region snapshot copy:** billed in the source Region, incremental only.
- **Zero-ETL:** no integration fee. You pay for the Redshift storage and compute used. Source-side fees may apply.
- **Redshift ML:** SageMaker charges for CREATE MODEL, bounded by `MAX_CELLS`.

### What Serverless bills that people miss

- Keep-alive queries from connection pools and BI tools (`SELECT 1`).
- Open transactions without COMMIT or ROLLBACK.
- Queries on system tables, and cancelled queries for the time they ran.
- Autonomics (automatic optimizations) only if you turn on extra compute for them.

## 5. Worked examples (ap-southeast-1, on-demand, one month)

### Mid-size warehouse: 40 TB in RMS, 20 TB of data lake scans

| Configuration | Compute | RMS (40 TB) | Data lake (20 TB) | Total |
|---|---|---|---|---|
| 4 × rg.4xlarge | 4 × $3.6484 × 730 = $10,653.33 | 40 × 1,024 × $0.0261 = $1,069.06 | $0 (no Spectrum on RG) | **$11,722.39** |
| 4 × ra3.4xlarge | 4 × $3.909 × 730 = $11,414.28 | $1,069.06 | 20 × $5 = $100 | **$12,583.34** |
| 4 × rg.4xlarge, Multi-AZ | 2 × $10,653.33 = $21,306.66 | $1,069.06 | $0 | **$22,375.72** |

### Small and learning setups (compute only; add RMS)

| Scenario | Calculation | Compute per month |
|---|---|---|
| 1 × rg.large single-node, 24/7 | $0.4564 × 730 | $333.17 |
| 2 × rg.large, 24/7 | 2 × $0.4564 × 730 | $666.34 |
| 2 × rg.large, paused nights and weekends (about 220 h) | 2 × $0.4564 × 220 | $200.82 |
| 2 × rg.xlarge, 24/7 | 2 × $0.9121 × 730 | $1,331.67 |
| 2 × ra3.large, 24/7 | 2 × $0.652 × 730 | $951.92 |
| Serverless, base 8 RPU, active 2 h/day for 30 days | 8 × $0.45 × 60 | $216.00 |
| Serverless, base 32 RPU, active 2 h/day for 30 days | 32 × $0.45 × 60 | $864.00 |
| Serverless, any base, nothing runs | — | $0 |

The Serverless rows assume the workgroup stays at base. Scaling above base adds RPU-hours at the same rate.

### RMS for the sizes used in these docs

| Stored data | Calculation | RMS per month |
|---|---|---|
| 5 TB | 5 × 1,024 × $0.0261 | $133.63 |
| 50 TB | 50 × 1,024 × $0.0261 | $1,336.32 |

## 6. Choosing on cost

| Situation | Cheaper option, usually |
|---|---|
| Busy most hours of the day, predictable | Provisioned with reserved nodes |
| Busy a few hours a day, or unpredictable | Serverless |
| Dev/test, office hours | Serverless, or provisioned with scheduled pause |
| Heavy S3 data lake scans | RG or Serverless (no per-TB Spectrum fee) |
| Many teams, steady combined usage | Serverless Reservations at the payer account, shared across workgroups |

Break-even example: a 2 × rg.large cluster running 24/7 costs $666.34 a month. At $0.45 per RPU-hour, that buys about 1,481 RPU-hours on Serverless, which is roughly 185 hours a month at base 8 RPU, or about 6 hours a day.

## 7. Get current prices with the AWS CLI

The Pricing API is served from us-east-1, and `regionCode` selects the Region whose prices you want.

```bash
# On-demand price per node-hour for rg.large in ap-southeast-1
aws pricing get-products --region us-east-1 --service-code AmazonRedshift \
  --filters Type=TERM_MATCH,Field=regionCode,Value=ap-southeast-1 \
            Type=TERM_MATCH,Field=productFamily,Value="Compute Instance" \
            Type=TERM_MATCH,Field=instanceType,Value=rg.large \
  --query 'PriceList[0]' --output text | jq '.terms.OnDemand[].priceDimensions[] | {price: .pricePerUnit.USD, unit, description}'

# Serverless on-demand price per RPU-hour in ap-southeast-1
aws pricing get-products --region us-east-1 --service-code AmazonRedshift \
  --filters Type=TERM_MATCH,Field=regionCode,Value=ap-southeast-1 \
            Type=TERM_MATCH,Field=usagetype,Value=APS1-Redshift:ServerlessUsage \
  --query 'PriceList[0]' --output text | jq '.terms.OnDemand[].priceDimensions[] | {price: .pricePerUnit.USD, unit}'
```

Set `productFamily` when you filter by `instanceType`. The same instance type also matches Concurrency Scaling and Managed Storage products.

## Sources

- [Redshift pricing](https://aws.amazon.com/redshift/pricing/)
- ap-southeast-1 price list: https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonRedshift/current/ap-southeast-1/index.json (published 2026-11-25)
- [Serverless billing](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-billing.html)
- [Serverless reservations](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-billing-reserved.html)
- [Database Savings Plans](https://aws.amazon.com/savingsplans/database-pricing/)
- [Cross-Region data sharing cost](https://docs.aws.amazon.com/redshift/latest/dg/cross-region-billing.html)
- [Pricing API get-products](https://docs.aws.amazon.com/cli/latest/reference/pricing/get-products.html) and [references.md](../.project-docs/references.md) rows T1-01, T1-02

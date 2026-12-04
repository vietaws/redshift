# Redshift Serverless: data flow and data transfer cost, with and without EVR

A Serverless workgroup spans two networks. Compute and storage run in a VPC that AWS manages. Your VPC holds only the workgroup endpoint and, for some traffic, network interfaces (ENIs) that Redshift sends traffic out through. Enhanced VPC Routing (EVR) decides whether `COPY` and `UNLOAD` traffic to S3 bypasses your VPC (EVR off) or goes through it (EVR on). EVR itself is free. What you pay depends on the path the bytes take.

Facts were checked against AWS documentation and the AWS public price lists on 2026-12-01. Sources are listed at the end. Default Region for prices and commands: **ap-southeast-1 (Singapore)**. Prices come from the AmazonVPC (published 2026-11-30), AWSDataTransfer (2026-11-19) and AmazonEC2 NAT gateway (effective 2026-11-01) price lists.

## 1. Where each component lives

```mermaid
flowchart LR
  subgraph AWSVPC[AWS-managed VPC]
    RPU[RPU compute<br/>scales 4 to 512 RPU here]
    RMS[(RMS<br/>SSD cache + S3-backed)]
    RPU <-- "internal, $0" --> RMS
  end
  subgraph CUST[Your VPC: 2 AZs, or 3 with EVR]
    EP[Workgroup endpoint<br/>interface VPC endpoint<br/>ENIs + workgroup SG]
    ENI[ENIs for traffic Redshift sends out<br/>federated query, and COPY/UNLOAD with EVR on]
    EC2[EC2 / Lambda / BI client]
    RDS[(RDS / Aurora)]
    GW[S3 gateway endpoint]
    NAT[NAT gateway]
  end
  S3[(Amazon S3)]
  EC2 -- "JDBC/ODBC 5439" --> EP --> RPU
  RPU --> ENI --> RDS
  RPU -- "EVR off: AWS network" --> S3
  ENI -- "EVR on" --> GW --> S3
  ENI -. "EVR on, no gateway endpoint" .-> NAT -.-> S3
```

| Component | Lives in | Created by | Uses IPs in your subnets | Billing |
| --- | --- | --- | --- | --- |
| RPU compute | AWS-managed VPC | Redshift | No | RPU-hours |
| RMS | AWS-managed storage, S3-backed | Redshift | No | GB-month. No transfer charge between compute and RMS |
| Workgroup endpoint (`vpce-...`) | Your subnets | Redshift, with the workgroup (requester-managed) | Yes | No fee listed on the Redshift pricing page (see section 9) |
| ENIs for traffic Redshift sends out | Your subnets, workgroup security group | Redshift | Yes. Without EVR, the fixed 3 IPs per subnet. With EVR, grows with RPU | Normal VPC data transfer |
| Redshift-managed VPC endpoint (`create-endpoint-access`) | Another VPC or subnet you choose | You | Yes | **AWS PrivateLink pricing** |
| Interface endpoints you create (Secrets Manager, S3, Identity Center) | Your subnets | You | Yes | $0.013/hour per AZ plus $0.01/GB |
| S3 gateway endpoint | Your route tables | You | No | $0 |

AWS doesn't document which ENIs carry traffic Redshift sends out. The ENI split above is inferred from the IP rules in section 2 and the security group requirements for federated queries.

## 2. Inside the warehouse: compute, RMS and scaling

- **Compute and RMS:** both live in AWS infrastructure. Redshift pricing says you pay no transfer charge between compute and managed storage.
- **Scaling without EVR:** each subnet needs only 3 free IPs, at any size from 4 to 1024 RPU. Auto-scaling and base RPU changes add compute in the AWS VPC, not in yours. Keep 3 IPs free in each subnet when you change RPU.
- **Scaling with EVR:** the free-IP requirement grows with RPU, and raising RPU needs extra headroom. Size the subnets for your target maximum, not for where you start.

| RPU | Free IPs at creation (EVR) | Minimum CIDR | Change | Free IPs needed for the change (EVR) |
| --- | --- | --- | --- | --- |
| 8 | 9 | /27 | 8 → 16 | 10 |
| 32 | 13 | /27 | 32 → 64 | 16 |
| 128 | 37 | /26 | 128 → 256 | 52 |
| 512 | 133 | /24 | 256 → 512 | 100 |

## 3. Client queries (JDBC/ODBC)

The workgroup hostname `<wg>.<account>.<region>.redshift-serverless.amazonaws.com` resolves to the private IPs of the workgroup endpoint ENIs. Query results flow back over the same path. EVR doesn't change this path.

```
EC2 (AZ-a) ──5439──► workgroup endpoint ENI (AZ-a / AZ-b / AZ-c) ──► RPU compute (AWS VPC)
```

| Client | Path | Transfer cost |
| --- | --- | --- |
| EC2, Lambda, ECS or BI tool in the same VPC, same AZ as the ENI | Workgroup endpoint | **$0** |
| Same VPC, different AZ | Workgroup endpoint | $0.01/GB in each direction |
| Peered VPC | Peering, then the workgroup endpoint | Same as above |
| Another VPC or account through `create-endpoint-access` | Redshift-managed VPC endpoint (PrivateLink) | $0.013/hour per AZ, plus $0.01/GB, plus any cross-AZ charge |
| On-premises over VPN or Direct Connect | VPN or DX, then the workgroup endpoint | VPN or DX data-transfer-out rates |
| Internet, with the workgroup publicly accessible | Elastic IP | Internet data transfer out, from $0.12/GB (first 10 TB per month) |
| Redshift Data API or Query Editor v2 | AWS service API, not the workgroup endpoint | No workgroup endpoint transfer |

Ways to cut result-transfer cost:
- Put heavy clients in an AZ that has an endpoint ENI (section 8.1 shows how to find them).
- Write large result sets to S3 with `UNLOAD` instead of pulling them over JDBC.

## 4. EVR off vs EVR on

| Traffic | EVR off | EVR on |
| --- | --- | --- |
| Client JDBC/ODBC | Workgroup endpoint | Same |
| `COPY`/`UNLOAD` with S3 | Compute → S3 over the AWS network. Your VPC isn't used | Compute → ENIs in your subnets → route table → gateway endpoint, NAT or IGW |
| Federated query to RDS | Through ENIs in your subnets to RDS | Same. EVR may be required when RDS is in another VPC |
| Secrets Manager (federated query credentials) | Public endpoint, reached from the AWS side | Through your VPC. Needs an interface endpoint or a NAT gateway |
| IAM Identity Center sign-in | Public endpoint | Through your VPC. Needs interface endpoints, or sign-in fails |
| Zero-ETL from RDS/Aurora | Managed by AWS, outside your VPC | Not routed through your VPC either (no documented EVR effect) |
| Security groups, NACLs, endpoint policies, flow logs on S3 traffic | Not applied | Applied |
| Bucket policies that check `aws:SourceVpc` or `aws:SourceVpce` | Don't match | Match |
| Subnets and AZs | 2 AZs, 3 free IPs per subnet | 3 AZs, free IPs grow with RPU |
| EVR fee | — | $0 |

Scenarios:
- **Lab or dev loading public sample data:** turn EVR off. You need no endpoints and pay no transfer charge for same-Region S3.
- **Production that requires S3 traffic to stay in your VPC and be auditable:** turn EVR on, add an S3 gateway endpoint with a bucket-restricted endpoint policy, and turn on flow logs.
- **Federated queries or Identity Center with private subnets:** EVR off needs nothing extra. EVR on needs the Secrets Manager and Identity Center interface endpoints, or a NAT gateway.

## 5. Use case: COPY from S3

```sql
COPY sales FROM 's3://my-bucket/sales/'
IAM_ROLE default
FORMAT AS PARQUET;
```

```
EVR off:  RPU compute ──AWS network──► S3
EVR on:   RPU compute ──► ENI in your subnet ──► route table ──► S3 gateway endpoint | NAT | IGW ──► S3
```

| Setup | Same-Region bucket | Other-Region bucket | Fixed cost |
| --- | --- | --- | --- |
| EVR off | **$0** | About $0.09/GB inter-Region, at the bucket Region's transfer-out rate | — |
| EVR on + S3 gateway endpoint | **$0** | Not possible. Gateway endpoints reach only their own Region | $0 |
| EVR on + NAT gateway | $0.059/GB NAT processing | $0.059/GB plus about $0.09/GB | $0.059/hour per NAT, about $43/month |
| EVR on + internet gateway (workgroup must be publicly accessible) | $0 | About $0.09/GB | $0 |
| EVR on + S3 interface endpoint | $0.01/GB | — | $0.013/hour per AZ |
| EVR on, no route to S3 | `COPY` times out | Times out | — |

Every setup also pays S3 GET request charges, billed to the bucket owner, and the RPU-hours for the load. `COPY` still needs `IAM_ROLE` or credentials, even when the bucket is public.

## 6. Use case: UNLOAD to S3

```sql
UNLOAD ('select * from sales where sale_date >= ''2026-11-01''')
TO 's3://my-bucket/exports/sales_'
IAM_ROLE default
FORMAT AS PARQUET;
```

The paths and per-GB costs are the same as for `COPY` in section 5, with the data flowing the other way. Redshift pricing calls out one case: with EVR on, `UNLOAD` to a bucket in another Region pays standard data transfer out of the workgroup's Region. You also pay S3 PUT request charges, S3 storage and RPU-hours.

## 7. Use case: data from RDS or Aurora

`COPY` can't read from RDS. It reads only from S3, EMR, DynamoDB and remote hosts over SSH. Use one of these methods instead.

| | Federated query | Zero-ETL integration | Export to S3, then `COPY` |
| --- | --- | --- | --- |
| Path | Compute → ENI in your subnet (workgroup SG) → RDS ENI | Replication between RDS and Redshift, managed by AWS | RDS → S3, then S3 → Redshift (section 5) |
| Uses your VPC | Yes, with EVR off or on | No | Only the `COPY` step, and only with EVR on |
| Transfer cost | $0 in the same AZ, $0.01/GB each way across AZs | No integration fee. **Cross-AZ transfer is charged** | RDS export charges, then the costs in section 5 |
| Other costs | RPU-hours, load on the RDS instance | RPU-hours for replication, Redshift storage, source-side fees | RPU-hours, S3 storage |
| Freshness | Live at query time | Near real time | Batch |
| Use it for | Small or ad-hoc pulls, lookup tables | Continuous copies of OLTP tables | Large one-off or nightly bulk loads |

The workgroup's ENIs span 2 or 3 AZs and can't be pinned to the RDS AZ. Budget for cross-AZ transfer with every method.

**Federated query setup**

```sql
CREATE EXTERNAL SCHEMA ext_pg
FROM POSTGRES DATABASE 'appdb' SCHEMA 'public'
URI 'mydb.xxxx.ap-southeast-1.rds.amazonaws.com' PORT 5432
IAM_ROLE 'arn:aws:iam::<account-id>:role/redshift-federated'
SECRET_ARN 'arn:aws:secretsmanager:ap-southeast-1:<account-id>:secret:appdb-xxxx';

INSERT INTO stage.customers SELECT * FROM ext_pg.customers WHERE updated_at >= current_date - 1;
```

Network requirements:
- The RDS security group must allow inbound traffic on 5432 from the **workgroup's security group**.
- With EVR on and no NAT gateway, add a Secrets Manager interface endpoint. In 3 AZs it costs about $28/month plus $0.01/GB.
- If RDS is in another VPC, connect the VPCs with peering or Transit Gateway. Transit Gateway adds $0.02/GB processed and $0.07/hour per attachment. EVR may be required in this case.

```
RPU compute ──► ENI in your subnet (workgroup SG) ──► [same VPC | peering | TGW] ──► RDS ENI (RDS SG allows workgroup SG)
```

## 8. AWS CLI checks

```bash
REGION=ap-southeast-1
WG=vietvn-workgroup
VPC_ID=vpc-0123456789abcdef0
```

### 8.1 Endpoint, ENIs and their AZs

```bash
aws redshift-serverless get-workgroup --region "$REGION" --workgroup-name "$WG" \
  --query 'workgroup.{evr:enhancedVpcRouting,public:publiclyAccessible,address:endpoint.address,port:endpoint.port,vpce:endpoint.vpcEndpoints[].vpcEndpointId,enis:endpoint.vpcEndpoints[].networkInterfaces[].[availabilityZone,subnetId,privateIpAddress]}'
```

### 8.2 Who owns the workgroup endpoint

If `OwnerId` isn't your account ID, the endpoint-hours aren't billed to you.

```bash
VPCE=$(aws redshift-serverless get-workgroup --region "$REGION" --workgroup-name "$WG" \
  --query 'workgroup.endpoint.vpcEndpoints[0].vpcEndpointId' --output text)
aws ec2 describe-vpc-endpoints --region "$REGION" --vpc-endpoint-ids "$VPCE" \
  --query 'VpcEndpoints[0].{type:VpcEndpointType,owner:OwnerId,requesterManaged:RequesterManaged,state:State}'
aws sts get-caller-identity --query Account --output text
```

### 8.3 Turn EVR on or off

Changing EVR changes the network path for `COPY`/`UNLOAD`. Before you turn EVR on, make sure of two things, or loads will fail or go through NAT:
- The workgroup has subnets in 3 AZs with enough free IPs (section 2).
- The S3 gateway endpoint from section 8.4 exists.

`update-workgroup` accepts one setting change per request.

```bash
aws redshift-serverless update-workgroup --region "$REGION" --workgroup-name "$WG" --enhanced-vpc-routing
# Back to default:
aws redshift-serverless update-workgroup --region "$REGION" --workgroup-name "$WG" --no-enhanced-vpc-routing
```

### 8.4 S3 gateway endpoint for the workgroup subnets' route tables

```bash
aws ec2 create-vpc-endpoint --region "$REGION" \
  --vpc-id "$VPC_ID" --vpc-endpoint-type Gateway \
  --service-name "com.amazonaws.$REGION.s3" \
  --route-table-ids rtb-aaaa1111 rtb-bbbb2222 rtb-cccc3333
```

Attach an endpoint policy that allows only your data buckets if you need to prevent loads from, or unloads to, other buckets.

### 8.5 Find endpoint, NAT and cross-AZ charges this month

```bash
aws ce get-cost-and-usage \
  --time-period Start=$(date -u +%Y-%m-01),End=$(date -u +%F) \
  --granularity MONTHLY --metrics UnblendedCost UsageQuantity \
  --group-by Type=DIMENSION,Key=USAGE_TYPE \
  --filter '{"Dimensions":{"Key":"USAGE_TYPE","Values":["APS1-VpcEndpoint-Hours","APS1-VpcEndpoint-Bytes","APS1-NatGateway-Bytes","APS1-NatGateway-Hours","APS1-DataTransfer-Regional-Bytes"]}}'
```

These usage types also include your other workloads. Turn on resource IDs in the Cost and Usage Report (CUR) to match a charge to a specific `vpce-`, `nat-` or ENI ID.

## 9. Pitfalls and open points

- **EVR on without an S3 gateway endpoint:** S3 traffic goes through NAT at $0.059/GB. A 10 TB monthly load costs about $604 instead of $0.
- **EVR on with private subnets, no NAT and no interface endpoints:** federated queries fail to read Secrets Manager, and Identity Center sign-in fails.
- **Bucket in another Region:** a gateway endpoint can't reach it. Copy the data to a bucket in the same Region if you load it more than once.
- **Redshift Spectrum with EVR:** different rules apply. Read [Querying data lake tables with EVR](https://docs.aws.amazon.com/redshift/latest/mgmt/spectrum-enhanced-vpc.html) before turning EVR on.
- **Workgroup endpoint cost isn't documented:** AWS doesn't say the auto-created endpoint is free. The Redshift pricing page lists only standard data transfer for JDBC/ODBC to the endpoint. Check it with sections 8.2 and 8.5.
- **Which ENIs carry traffic Redshift sends out isn't documented:** AWS doesn't say whether federated queries and EVR traffic use the endpoint ENIs or separate ones. The IP rules in section 2 suggest separate ENIs with EVR.
- **Leftover endpoints:** the workgroup endpoint is deleted with the workgroup. Endpoints you created yourself (S3 interface, Secrets Manager, `create-endpoint-access`) keep billing until you delete them.

## Sources

- [Enhanced VPC routing](https://docs.aws.amazon.com/redshift/latest/mgmt/enhanced-vpc-routing.html) and [VPC endpoints for COPY/UNLOAD](https://docs.aws.amazon.com/redshift/latest/mgmt/enhanced-vpc-working-with-endpoints.html)
- [Serverless considerations: AZ and IP requirements](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-usage-considerations.html)
- [Connecting to Redshift Serverless](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-connecting.html)
- [Endpoint (API)](https://docs.aws.amazon.com/redshift-serverless/latest/APIReference/API_Endpoint.html) and [Workgroup VpcEndpoint (CloudFormation)](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-properties-redshiftserverless-workgroup-vpcendpoint.html)
- [Redshift-managed VPC endpoints](https://docs.aws.amazon.com/redshift/latest/mgmt/managing-cluster-cross-vpc.html)
- [Security group configuration, public and private](https://docs.aws.amazon.com/redshift/latest/mgmt/rs-security-group-public-private.html)
- [Federated query setup](https://docs.aws.amazon.com/redshift/latest/dg/getting-started-federated.html)
- [Identity Center with EVR](https://docs.aws.amazon.com/redshift/latest/mgmt/redshift-iam-access-control-idp-connect-evr.html)
- [Redshift pricing: data transfer, managed storage, zero-ETL](https://aws.amazon.com/redshift/pricing/) and [AWS PrivateLink pricing](https://aws.amazon.com/privatelink/pricing/)
- ap-southeast-1 prices: public price lists `AmazonVPC` (2026-11-30), `AWSDataTransfer` (2026-11-19), `AmazonEC2` NAT gateway (effective 2026-11-01)

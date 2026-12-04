# Intro

With Amazon Redshift data sharing , you can share data securely across warehouses without copying data. You are able to share data between Amazon Redshift provisioned clusters and Serverless workgroups, across AWS accounts, and AWS Regions without manually moving or copying the data.

When we refer to datashare Redshift endpoints we talk about a producer and a consumer. The producer is the owner of the data and manages the datashare, including what objects are shared and which consumers can access the datashare. The consumer is the reciever of the datashare, and will have permissions based on what the producer allows. Consumers will be able to query data in a datashare without copying it to it's own endpoint.

All datashared with Redshift data sharing is transactionally consistent, meaning as soon as it is committed on the producer, all consumers have access to it.

Objects can be shared for both reads and writes with the producer defining the level of permission for all consumers. You can grant permissions such as SELECT, INSERT, and UPDATE for different tables and USAGE and CREATE for different schemas.

Data sharing allows you to share many different objects to your consumer endpoints, including databases, schemas, tables, views (including regular, late-binding, and materialized views), and SQL user-defined functions (UDFs).

# Setup

Create `bi-dw` for READ and `ds-dw` for WRITE.

```bash
REGION=ap-southeast-1

aws redshift-serverless list-namespaces

NS=bi-ns
WG=bi-wg

ADMIN_PW='DemoPassword123'

aws redshift-serverless create-namespace --region "$REGION" \
  --namespace-name "$NS" \
  --db-name dev \
  --admin-username awsadmin \
  --admin-user-password "$ADMIN_PW"


NS=ds-ns
WG=ds-wg

aws redshift-serverless create-namespace --region "$REGION" \
  --namespace-name "$NS" \
  --db-name dev \
  --admin-username awsadmin \
  --admin-user-password "$ADMIN_PW"

aws redshift-serverless list-workgroups

aws redshift-serverless create-workgroup --region "$REGION" \
  --workgroup-name "$WG" \
  --namespace-name "$NS" \
  --base-capacity 8 \
  --max-capacity 32 \
  --subnet-ids subnet-0381b74e0ef6f07a9 subnet-0d1379706018a9ec4 \
  --security-group-ids sg-0bb6c7d467b6fbc1f \
  --no-publicly-accessible
```

## Create share on PRODUCER - Read only

```sql
select current_namespace;

-- Create a datashare
CREATE DATASHARE cust_share SET PUBLICACCESSIBLE TRUE;

-- Add the schema to datashare
ALTER DATASHARE cust_share ADD SCHEMA public;

-- Add the customer table to the datashare. Note it is possible to add all tables in a schema to a datashare, see the ALTER TABLE documentation below for more info. 
ALTER DATASHARE cust_share ADD TABLE public.customer;

-- View datashare details
show datashares;

-- View shared objects
select * from SVV_DATASHARE_OBJECTS;

-- Grant access on the datashare to the consumer workgroup
-- Replace <<consumer(read) namespace>> with the consumer workgroup namespace id (4876df66-ff99-4a49-9396-75149eacfbf4)
Grant USAGE ON DATASHARE cust_share to NAMESPACE 'a312c020-f028-4c6b-a262-c22cb9ab3dd4';

-- Get the producer namespace. This will be used in the next step
select current_namespace;
-- <<producer namespace>>

```

## bi-dw consumer

```sql
-- View datashare details
show datashares;

-- View shared objects
select * from SVV_DATASHARE_OBJECTS;

-- Create local database
-- Replace <<producer namespace>> with the producer namespace id
CREATE DATABASE cust_db FROM DATASHARE cust_share OF NAMESPACE '4876df66-ff99-4a49-9396-75149eacfbf4';

-- Select query to check the count
-- Row count =15,000,000
select to_char(count(*),'999,999,999,999') as row_count from cust_db.public.customer;
```
## mkt-dw consumer - WRITE

```sql
-- Get Consumer Namespace ID - WRITE
select current_namespace;

--Create database - on PRODUCER
CREATE DATABASE marketing;

--Create schemas
CREATE SCHEMA staging;
CREATE SCHEMA prod;

--Create tables
create table prod.region (
  r_regionkey int4 not null,
  r_name char(25) not null ,
  r_comment varchar(152) not null,
  primary Key(R_REGIONKEY)
);

create table prod.nation (
  n_nationkey int4 not null,
  n_name char(25) not null ,
  n_regionkey int4 not null,
  n_comment varchar(152) not null,
  primary Key(N_NATIONKEY)
);

create table prod.af_customer (
  c_custkey int8 not null ,
  c_name varchar(25) not null,
  c_address varchar(40) not null,
  c_nationkey int4 not null,
  c_phone char(15) not null,
  c_acctbal numeric(12,2) not null,
  c_mktsegment char(10) not null,
  c_comment varchar(117) not null,
  primary Key(C_CUSTKEY)
) distkey(c_custkey) sortkey(c_custkey);

--Load tables
copy prod.nation from 's3://redshift-downloads/TPC-H/2.18/10GB/nation.tbl' iam_role default delimiter '|' region 'us-east-1';
copy prod.region from 's3://redshift-downloads/TPC-H/2.18/10GB/region.tbl' iam_role default delimiter '|' region 'us-east-1';

```

CREATE SHARE

```sql
--Create the datashare
create datashare marketing publicaccessible true;

--Grant permissions on schemas to the datashare
grant usage on schema prod to datashare marketing;
grant usage, create on schema staging to datashare marketing;

--Grant write permissions on tables to the datashare
grant all on table prod.af_customer to datashare marketing;

--Grant write permissions on tables to the datashare
grant select for tables in schema prod to datashare marketing;

--Grant datashare permissions to consumer(ETL)
grant usage on datashare marketing to namespace '0ed0f347-2d1e-46b2-bc86-17fd1a3569c9';

-- View datashare details
show datashares;

-- View shared objects
select * from SVV_DATASHARE_OBJECTS;

-- Get producer namespace
select current_namespace;
-- <<producer namespace>>
```


FROM CONSUMER

```sql
--STEP 0 -Row count for African customer data = 0
--r_regionkey = 0 is code for Africa
select r.r_regionkey,count(*) from prod.af_customer c
join prod.nation n on c.c_nationkey = n.n_nationkey
join prod.region r on n.n_regionkey = r.r_regionkey
where r.r_regionkey = 0
group by 1;


-- STEP 1 - View datashare details
show datashares;

-- View shared objects
select * from SVV_DATASHARE_OBJECTS;

--Create a database from the datashare
create database marketing_ds_db 
with permissions from 
datashare marketing of namespace '4876df66-ff99-4a49-9396-75149eacfbf4';

```

Next, create a new user and assign appropriate permissions to write to the datashare. Here you will create a data_engineer user and then allow the user to write to tables in the marketing_ds_db database created above. Run the following SQL on the consumer endpoint.

```sql
--Create a user and grant permissions to that user
--No password is needed: this user is only assumed via SET SESSION AUTHORIZATION, never logged into directly.
create user data_engineer password DISABLE;
grant usage on database marketing_ds_db to data_engineer;
grant all on schema marketing_ds_db.prod to data_engineer;
grant all on schema marketing_ds_db.staging to data_engineer;
grant all on all tables in schema marketing_ds_db.staging to data_engineer;
grant all on all tables in schema marketing_ds_db.prod to data_engineer;
```

Now that the required permissions have been granted to your new user, use your data engineer user to write data into the datashared table. To do this, you will first copy data from S3 into a staging table before inserting it into the final table. Run the following SQL on the consumer endpoint.

```sql
--Connect and execute subsequent SQL queries to the database created from datashare
use marketing_ds_db;

-- Setting session authorization to user data_engineer to whom the access is granted
SET SESSION AUTHORIZATION 'data_engineer';

--Create a staging table
create table staging.customer (
  c_custkey int8 not null ,
  c_name varchar(25) not null,
  c_address varchar(40) not null,
  c_nationkey int4 not null,
  c_phone char(15) not null,
  c_acctbal numeric(12,2) not null,
  c_mktsegment char(10) not null,
  c_comment varchar(117) not null,
  primary Key(C_CUSTKEY)
) distkey(c_nationkey) sortkey(c_nationkey);

--Copy data into the staging table
copy staging.customer from 's3://redshift-downloads/TPC-H/2.18/10GB/customer.tbl' iam_role default delimiter '|' region 'us-east-1';

--Ingest African customer data to the table prod.af_customer
--Number of rows afftected = 299,493
--r_regionkey = 0 is code for Africa
insert into prod.af_customer
select c.* from staging.customer c
  join prod.nation n on c.c_nationkey = n.n_nationkey
  join prod.region r on n.n_regionkey = r.r_regionkey
  where r.r_regionkey = 0;
```

VALIDATE on Producer

As a final step, validate that the data has changed on the producer (Serverless: workgroup-xxxxxxx). Run the following SQL on the producer endpoint.



```sql
--Row count for African customer data = 299,493
select r.r_regionkey,count(*) from prod.af_customer c
join prod.nation n on c.c_nationkey = n.n_nationkey
join prod.region r on n.n_regionkey = r.r_regionkey
where r.r_regionkey = 0
group by 1;
```
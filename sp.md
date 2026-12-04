# Stored Procedures in Amazon Redshift

A stored procedure (SP) is a named, parameterized PL/pgSQL program stored inside Redshift. It packages multi-step SQL logic (ELT steps, validation, admin tasks) behind a single `CALL`, with control flow, transaction control, error handling, and optional privilege delegation. There is no separate charge for SPs: you pay only for the compute their SQL uses.

This guide has two parts:

- **Part 1 – Theory:** what an SP is, why you use one, how it gets run, what it outputs, cost, best practices, and anti-patterns.
- **Part 2 – Demo:** four copy/paste scenarios for Query Editor v2 on the TPC-H tables from [load-data.md](load-data.md), run by the cluster admin, with a full cleanup.

---

# Part 1 – Theory

## 1. What

- **Language:** PL/pgSQL. Create with `CREATE PROCEDURE`, run with `CALL`.
- **Arguments:** `IN` (the default), `OUT`, and `INOUT`. Up to 32 input and 32 output arguments.
- **Returning rows:** an SP can't `RETURN` rows. It returns them through an `INOUT refcursor`, or by writing a temp table that the caller queries.
- **Security mode:** `SECURITY INVOKER` (the default) runs with the caller's privileges. `SECURITY DEFINER` runs with the owner's privileges.
- **Transaction mode:** the default (atomic) mode, or `NONATOMIC`. See [section 4](#4-transaction-modes-and-error-handling).

```sql
CREATE OR REPLACE PROCEDURE test_sp1(f1 int, f2 varchar)
AS $$
BEGIN
  RAISE INFO 'f1 = %, f2 = %', f1, f2;
END;
$$ LANGUAGE plpgsql;

CALL test_sp1(5, 'abc');
-- INFO: f1 = 5, f2 = abc
```

## 2. Why: benefits

The simplest way to see the value is to compare an SP with the same SQL kept as loose scripts inside each tool.

| Aspect | Loose SQL in a tool (Airflow, Lambda, a script) | Stored procedure |
|---|---|---|
| Where the logic lives | Copied into every tool that needs it | One place in the database |
| Changing the logic | Edit and redeploy every caller | One `CREATE OR REPLACE` |
| Parameters | String-building in each client | Typed arguments, e.g. `(p_from date)` |
| All-or-nothing | Each client must manage `BEGIN/COMMIT` | The whole `CALL` is one transaction by default |
| Validation and branching | Implemented in Python or Bash | `IF … RAISE EXCEPTION` in SQL |
| Permissions | The caller needs rights on every table | The caller needs only `EXECUTE` (with `SECURITY DEFINER`) |
| Round trips | One per statement | One per `CALL` |

Typical use cases on the TPC-H tables:

1. **One daily load, many callers.** Airflow runs the nightly load, an engineer reruns a bad day, and a Lambda backfills a month. All three run `CALL sp_load_daily_sales(...)` instead of holding copies of the SQL that drift apart. A failure anywhere rolls back the whole load.
2. **Analysts refresh a report without raw-table access.** Analysts must not read `customer` (names, addresses, phone numbers) but need to refresh a sales mart. A `SECURITY DEFINER` SP lets them run the refresh with the owner's rights. They get `EXECUTE` and nothing else.
3. **Quality checks after COPY.** Redshift doesn't enforce primary or foreign keys, so an SP is the natural place to fail loudly when a load has 0 rows, orphan `o_custkey` values, or future `o_orderdate` values.
4. **Admin automation.** Loop over every table in a schema to grant SELECT, or run the row counts in the load-data Verify section.
5. **Migration.** Teradata, Oracle, Netezza, and SQL Server warehouses often contain hundreds of procedures. Porting them as Redshift SPs keeps the existing call pattern.

## 3. How an SP gets run

**An SP never runs by itself.** Redshift doesn't support triggers ([unsupported PostgreSQL features](https://docs.aws.amazon.com/redshift/latest/dg/c_unsupported-postgresql-features.html)), so an SP runs only when something sends `CALL`.

| Mode | What sends the `CALL` | Typical use |
|---|---|---|
| **Manual** | You, in Query Editor v2, DBeaver, or any JDBC/ODBC client | Development, ad hoc reruns, admin tasks |
| **Scheduled** | A Query Editor v2 [scheduled query](https://docs.aws.amazon.com/redshift/latest/mgmt/query-editor-v2-schedule-query.html), or EventBridge Scheduler calling the Redshift Data API | A nightly load at 02:00, an hourly refresh |
| **Event-driven** | An event (for example a file landing in S3) goes to EventBridge, which starts Step Functions or Lambda, which sends `CALL` through the Data API | Load as soon as the data arrives |
| **Orchestrated** | MWAA (Airflow), Step Functions, or dbt as one step in a workflow | Multi-step pipelines with retries and alerts |
| **Nested** | Another SP runs `CALL` (up to 16 levels deep) | A master SP that runs smaller steps |

```mermaid
flowchart LR
    U[Engineer<br/>Query Editor v2] -->|manual CALL| RS[(Redshift<br/>stored procedure)]
    SCH[QEv2 schedule /<br/>EventBridge Scheduler] -->|Data API| RS
    S3[New file in S3] --> EB[EventBridge] --> SF[Step Functions / Lambda] -->|Data API| RS
    AF[MWAA Airflow / dbt] -->|CALL step| RS
```

Every non-manual option ends with the same Redshift Data API call:

```bash
aws redshift-data execute-statement \
  --cluster-identifier <your-cluster> \
  --database dev \
  --secret-arn <secrets-manager-arn> \
  --sql "CALL sp_demo.sp_load_daily_sales('1998-01-01','1998-01-31',1)"
```

For Serverless, use `--workgroup-name` instead of `--cluster-identifier`.

**Pattern to remember:** the SP contains the SQL. Something outside the SP decides when it runs. Use Query Editor v2 schedules for simple timing, and Step Functions or Airflow when you need retries, alerts, or dependencies on other systems.

## 4. Transaction modes and error handling

| Aspect | Default (atomic) | NONATOMIC |
|---|---|---|
| Commit unit | The whole `CALL` is one transaction | Each statement autocommits, unless you open `START TRANSACTION` |
| `COMMIT`/`ROLLBACK` inside the body | Allowed only when called outside a `BEGIN` block and created without `SET` config options | Allowed even when the caller has an open transaction block |
| Exception block behavior | Rolls back the transaction, runs the handler in a new transaction, then **re-throws** the error | The error is **not** re-thrown if a handler catches it |
| `CONTINUE_HANDLER` (resume at the next statement) | Not supported | Supported |
| Cursor FOR loops | Work normally | Wrap them in `START TRANSACTION … COMMIT`, or the first autocommit closes the cursor |

**Scenarios:**

- **Daily fact load (stage → MERGE → audit row) must be all-or-nothing.** Use the **default** mode, so a failure rolls back everything.
- **Maintenance loop over 200 tables where one bad table shouldn't stop the rest.** Use **NONATOMIC** with `CONTINUE_HANDLER` and log each failure.
- **Migrating a T-SQL procedure that commits every N steps.** Use **NONATOMIC** with explicit `START TRANSACTION` blocks.

Two rules that surprise people:

- **`TRUNCATE` commits implicitly** inside an SP and starts a new transaction. Everything before it is committed even if a later step fails. Use `DELETE` when you need all-or-nothing.
- **No subtransactions.** The only supported condition is `WHEN OTHERS`, and there are no savepoints. Read the error with `SQLSTATE` and `SQLERRM`.

## 5. Output: what an SP produces

The usual output of an SP is **changed data in tables**, plus a **success or failure status** returned to the caller. An SP doesn't produce a report or send an alarm by itself. Dashboards read the tables it fills, and alarms come from the caller reacting to a failure.

| Output | How it's produced | Who uses it | How common |
|---|---|---|---|
| **Data written to tables** | INSERT, MERGE, DELETE, UPDATE | Dashboards, analysts, the next pipeline step | Most common, the main reason the SP runs |
| **Success or failure status** | `CALL` returns normally, or with an error after `RAISE EXCEPTION` | The orchestrator or scheduler | Every run |
| **Audit or log rows** | INSERT into `audit_log` / `error_log` | Engineers and on-call staff | Common in production |
| **Progress messages** | `RAISE INFO`, stored in `SYS_PROCEDURE_MESSAGES` | Engineers debugging a run | Common |
| **Small return values** | OUT parameters, such as a row count | The calling tool or script | Occasional |
| **A result set** | `refcursor` or a temp table | An application or interactive user | Occasional |
| **Files in S3** | `UNLOAD` inside the SP | External systems, partners | Occasional |

How a run turns into a report or an alarm:

```mermaid
flowchart LR
    ORCH[Scheduler / Step Functions / Airflow] -->|CALL via Data API| SP[(Stored procedure)]
    SP -->|writes| T[daily_sales table]
    SP -->|writes| A[audit_log / error_log]
    SP -->|returns status| ORCH
    T --> BI[QuickSight / BI dashboard]
    ORCH -->|on FAILED| SNS[SNS / Slack / PagerDuty alarm]
    ORCH -->|on FINISHED| NEXT[Next pipeline step]
```

- **Report:** a BI tool such as QuickSight queries the mart. The SP only keeps it fresh.
- **Alarm:** the Data API statement status is `FINISHED` or `FAILED` (read it with `describe-statement`, or publish an EventBridge event with `--with-event`). Step Functions or Airflow catches the failure and alerts through SNS, Slack, or PagerDuty.

### What engineers do after a run

| Situation | Action | Where to look |
|---|---|---|
| **Run succeeded** | Usually nothing, the pipeline moves on. Optionally check that the row count looks normal | `audit_log`, `SYS_PROCEDURE_CALL` |
| **Run failed and an alarm fired** | Read the error, fix the cause (bad file, schema change, permissions), rerun the same `CALL` with the same parameters | `error_log`, `SYS_PROCEDURE_MESSAGES`, `SYS_QUERY_HISTORY`, `STL_LOAD_ERRORS` |
| **Run succeeded but numbers look wrong** | Compare target with source, fix the logic with `CREATE OR REPLACE` | Target and source tables |
| **Run is getting slower** | Check runtime trends and plans for row-by-row loops, missing sort-key filters, or redistribution | `SYS_PROCEDURE_CALL` durations, `EXPLAIN` |

A rerun after failure is safe only if the SP is **idempotent**: the same parameters always give the same result (for example, DELETE the date range, then INSERT it).

## 6. When to use an SP

| Use an SP | Use something else |
|---|---|
| SQL-only transforms inside Redshift, run in a fixed sequence | Cross-service workflows with retries and branching: Step Functions or MWAA, which *call* the SP |
| Delegating a privileged action, such as TRUNCATE on a table the caller doesn't own | Many models with dependencies, tests, and lineage: dbt |
| Migrating legacy procedural warehouse code | Heavy non-SQL logic or external APIs: Glue, EMR, or Lambda |
| Metadata-driven admin loops (grants, ANALYZE, housekeeping) | A single SELECT for a dashboard: a view |
| | A summary table that stays fresh automatically: a materialized view with `AUTO REFRESH YES` |
| | VACUUM, CREATE EXTERNAL TABLE, CREATE DATABASE: not allowed inside an SP |

## 7. Cost to implement

| Cost item | Detail |
|---|---|
| Feature fee | None. SPs are part of Redshift |
| Provisioned compute | You pay the cluster's hourly node rate whether or not SPs run. SPs use existing capacity and may trigger Concurrency Scaling, which earns 1 free hour of credit per day per cluster |
| Serverless compute | RPU-hours billed per second with a **60-second minimum**. Base capacity is 4 to 1,024 RPU, from $1.50/hour. A slow SP (for example, a row-by-row loop) keeps the workgroup billing the whole time |
| Storage | Staging, audit, and error tables add Redshift Managed Storage cost (for example $0.024/GB-month in us-east-1) |
| Engineering | Writing, testing, and deploying PL/pgSQL through CI/CD. Tooling for unit tests is thinner than for Python or dbt, so plan time for a test harness |

Source: [Amazon Redshift pricing](https://aws.amazon.com/redshift/pricing/). Check the page for your Region's current rates.

## 8. Best practices

1. **Write set-based SQL.** One `INSERT … SELECT`, `MERGE`, or `UPDATE … FROM` per step. Use loops only over metadata, such as table names.
2. **Choose the transaction mode on purpose.** Default for all-or-nothing loads, NONATOMIC for loops where each item succeeds or fails on its own.
3. **Re-raise errors after logging them** so the orchestrator detects the failure.
4. **Make SPs idempotent.** Pass the batch date as a parameter and use `MERGE` or delete-then-insert by range.
5. **Harden `SECURITY DEFINER` SPs.** Grant `EXECUTE` to specific roles, never to PUBLIC. Schema-qualify every object, or set `SET search_path = trusted_schema`. In production, make the owner a dedicated non-superuser.
6. **Pass secrets as parameters.** A secret hardcoded in the body is stored in the system catalog.
7. **Quote dynamic SQL inputs** with `quote_ident()` and `quote_literal()` to prevent SQL injection.
8. **Keep SPs small.** One responsibility each, plus an orchestrator SP that calls them.
9. **Log progress** with `RAISE INFO`, and write audit rows with row counts and timestamps.
10. **Version SP code in Git** and deploy it with `CREATE OR REPLACE` from CI.

## 9. Anti-patterns

| Anti-pattern | Why it hurts |
|---|---|
| Row-by-row `FOR` loops with single-row `INSERT` or `UPDATE` | Each statement is planned and run separately, so loops are very slow on MPP and keep Serverless RPUs billing |
| Cursors over large result sets | Only **one** cursor (explicit or implicit) can be open per session, nested cursors aren't supported, and cursor size limits apply |
| `TRUNCATE` in the middle of an SP meant to be atomic | It commits implicitly, so a later failure leaves data half loaded |
| Calling an SP that contains `COMMIT` or `TRUNCATE` from inside `BEGIN … COMMIT` | Fails with `cannot be invoked from a procedure that is executing in an atomic context` |
| Expecting PostgreSQL-style savepoint exception handling | No subtransactions. The handler starts a new transaction and earlier work is already rolled back |
| `SECURITY DEFINER` granted to PUBLIC, with unqualified table names | A caller can create look-alike objects that the SP picks up through `search_path` (privilege escalation) |
| String-concatenated dynamic SQL from user input | SQL injection |
| One 2 MB SP that does everything | Hard to test, hard to retry partially, and can hit the source-size limit |
| Using SPs as the scheduler and workflow engine | No retries, alerting, or cross-service dependencies |

## 10. Limits

| Limit | Value |
|---|---|
| SPs per database | 10,000 |
| Source code size | 2 MB |
| Open cursors per session | 1 (nested cursors not supported) |
| Nested call depth | 16 |
| Parameters | 32 IN and 32 OUT |
| Variables per SP | 1,024 |
| Statements not allowed | PREPARE, CREATE/DROP DATABASE, CREATE EXTERNAL TABLE, VACUUM, SET LOCAL, ALTER TABLE APPEND |
| JDBC | `registerOutParameter` isn't supported for `refcursor` |

Source: [Stored procedure limitations](https://docs.aws.amazon.com/redshift/latest/dg/stored-procedure-constraints.html).

---

# Part 2 – Demo

Four scenarios, each showing a different kind of SP output from [section 5](#5-output-what-an-sp-produces).

| # | Scenario | Concept | Output you'll see |
|---|---|---|---|
| 1 | Daily sales load | Default (atomic) mode, idempotent load | Rows in a mart table, an audit row, an INFO message |
| 2 | Data-quality gate fails | Rollback on error | An ERROR, an error-log row, existing data unchanged |
| 3 | Backfill with NONATOMIC | `CONTINUE_HANDLER` | No error returned, five months loaded, one month logged as FAILED |
| 4 | Analyst refresh | `SECURITY DEFINER` | A restricted user is blocked from raw tables but can refresh the mart |

Row counts in the expected outputs are estimates for the TPC-H date range (1992-01-01 to 1998-08-02, all 25 nations ordering every day). Revenue values and timestamps will differ.

## Before you start

**Who runs the demo:** the cluster admin user (for example `awsuser`, a superuser). Connect in Query Editor v2 with **Database user name and password** or **AWS Secrets Manager**, database `dev`. A superuser can create everything below and switch identity with `SET SESSION AUTHORIZATION` in Scenario 4, so no extra IAM setup is needed.

**Objects the demo creates (all removed in [Cleanup](#cleanup)):**

| Object | Purpose |
|---|---|
| Schema `sp_demo` | Holds all demo tables and procedures |
| Tables `sp_demo.daily_sales`, `sp_demo.audit_log`, `sp_demo.error_log` | The mart and its logs |
| Procedures `sp_load_daily_sales`, `sp_backfill_1998`, `sp_refresh_month` | The SPs under test |
| Database role `demo_analyst` and user `demo_analyst_user` | Scenario 4 only: a restricted caller that proves `SECURITY DEFINER` works |

The demo only reads the TPC-H tables `public.orders`, `public.customer`, and `public.nation`. It never writes to them.

**How to run:** paste a block, select it, and choose **Run**. Run each block separately. If one statement fails, Query Editor v2 stops running the rest of the selection.

## Step 0: Setup

```sql
-- 0.1 Prerequisite check: the demo joins to nation.
-- nation is loaded separately (it isn't in load-data.md's COPY list).
SELECT count(*) AS nation_rows FROM public.nation;   -- expected: 25
```

If `nation_rows` is 0, load `nation` before continuing. Every join in the demo would return 0 rows otherwise.

```sql
-- 0.2 Demo schema and tables
CREATE SCHEMA IF NOT EXISTS sp_demo;

CREATE TABLE IF NOT EXISTS sp_demo.daily_sales (
  order_date date,
  nation     varchar(25),
  order_cnt  bigint,
  revenue    decimal(18,4),
  loaded_at  timestamp)
SORTKEY (order_date);

CREATE TABLE IF NOT EXISTS sp_demo.audit_log (
  proc_name   varchar(128),
  p_from      date,
  p_to        date,
  rows_loaded bigint,
  status      varchar(10),
  logged_at   timestamp DEFAULT getdate());

CREATE TABLE IF NOT EXISTS sp_demo.error_log (
  proc_name varchar(128),
  p_from    date,
  p_to      date,
  err_state varchar(10),
  err_msg   varchar(1000),
  logged_at timestamp DEFAULT getdate());
```

---

## Scenario 1: Daily sales load (output: a table, an audit row, and a message)

**Story:** every night the orchestrator loads one period of sales by nation into a mart that the dashboard reads.

```sql
-- 1.1 Create the procedure
CREATE OR REPLACE PROCEDURE sp_demo.sp_load_daily_sales(p_from date, p_to date, p_min_rows int)
AS $$
DECLARE
  v_rows int;
BEGIN
  IF p_from IS NULL OR p_to IS NULL OR p_from > p_to THEN
    RAISE EXCEPTION 'Invalid date range: % to %', p_from, p_to;
  END IF;

  -- Idempotent: remove this period, then reload it
  DELETE FROM sp_demo.daily_sales WHERE order_date BETWEEN p_from AND p_to;

  INSERT INTO sp_demo.daily_sales (order_date, nation, order_cnt, revenue, loaded_at)
  SELECT o.o_orderdate, n.n_name, count(*), sum(o.o_totalprice), getdate()
  FROM public.orders   o
  JOIN public.customer c ON c.c_custkey   = o.o_custkey
  JOIN public.nation   n ON n.n_nationkey = c.c_nationkey
  WHERE o.o_orderdate BETWEEN p_from AND p_to
  GROUP BY 1, 2;

  GET DIAGNOSTICS v_rows := ROW_COUNT;

  -- Data-quality gate
  IF v_rows < p_min_rows THEN
    RAISE EXCEPTION 'DQ gate failed: % rows loaded, expected at least %', v_rows, p_min_rows;
  END IF;

  INSERT INTO sp_demo.audit_log (proc_name, p_from, p_to, rows_loaded, status)
  VALUES ('sp_load_daily_sales', p_from, p_to, v_rows, 'SUCCESS');

  RAISE INFO 'SUCCESS: % rows loaded for % to %', v_rows, p_from, p_to;

EXCEPTION WHEN OTHERS THEN
  -- Default (atomic) mode: the load is already rolled back here.
  -- This insert runs in a new transaction and is kept, then the error is re-thrown.
  INSERT INTO sp_demo.error_log (proc_name, p_from, p_to, err_state, err_msg)
  VALUES ('sp_load_daily_sales', p_from, p_to, SQLSTATE, SQLERRM);
  RAISE INFO 'FAILED: %', SQLERRM;
END;
$$ LANGUAGE plpgsql;
```

```sql
-- 1.2 Run it for January 1998
CALL sp_demo.sp_load_daily_sales('1998-01-01', '1998-01-31', 1);
```

```sql
-- 1.3 Check the outputs
SELECT count(*) AS mart_rows, min(order_date), max(order_date), max(loaded_at)
FROM sp_demo.daily_sales WHERE order_date BETWEEN '1998-01-01' AND '1998-01-31';

SELECT * FROM sp_demo.audit_log ORDER BY logged_at DESC LIMIT 5;

SELECT record_time, log_level, trim(message) AS message
FROM sys_procedure_messages ORDER BY record_time DESC LIMIT 5;
```

**Expected output**

```
-- CALL
INFO:  SUCCESS: 775 rows loaded for 1998-01-01 to 1998-01-31
CALL

-- mart
 mart_rows |    min     |    max     |   max
-----------+------------+------------+---------
       775 | 1998-01-01 | 1998-01-31 | <now>

-- audit_log
 proc_name           | p_from     | p_to       | rows_loaded | status
---------------------+------------+------------+-------------+---------
 sp_load_daily_sales | 1998-01-01 | 1998-01-31 |         775 | SUCCESS
```

775 = 31 days × 25 nations. **Try:** run 1.2 again. The mart still has 775 rows with a newer `loaded_at`, which shows that a rerun doesn't create duplicates.

---

## Scenario 2: Data-quality gate fails (output: an error and an error-log row, with data protected)

**Story:** the SLA says January must produce at least 1,000 rows. The load produces fewer, so the SP must fail and leave the last good data in place.

```sql
-- 2.1 Note the current state
SELECT count(*) AS rows_before, max(loaded_at) AS loaded_at_before
FROM sp_demo.daily_sales WHERE order_date BETWEEN '1998-01-01' AND '1998-01-31';
```

```sql
-- 2.2 Call with a threshold that can't be met
CALL sp_demo.sp_load_daily_sales('1998-01-01', '1998-01-31', 1000);
```

```sql
-- 2.3 Check: the data is unchanged and the error is logged
SELECT count(*) AS rows_after, max(loaded_at) AS loaded_at_after
FROM sp_demo.daily_sales WHERE order_date BETWEEN '1998-01-01' AND '1998-01-31';

SELECT proc_name, p_from, p_to, err_state, trim(err_msg) AS err_msg, logged_at
FROM sp_demo.error_log ORDER BY logged_at DESC LIMIT 5;
```

**Expected output**

```
-- CALL
INFO:  FAILED: DQ gate failed: 775 rows loaded, expected at least 1000
ERROR: DQ gate failed: 775 rows loaded, expected at least 1000

-- rows_after = rows_before (775), loaded_at_after = loaded_at_before

-- error_log
 proc_name           | p_from     | p_to       | err_state | err_msg
---------------------+------------+------------+-----------+---------------------------------------------------------
 sp_load_daily_sales | 1998-01-01 | 1998-01-31 | P0001     | DQ gate failed: 775 rows loaded, expected at least 1000
```

**Lesson:** the DELETE and INSERT were rolled back together. The dashboard still shows the last good load, the error log explains the failure, and the ERROR returned to the caller is what lets Step Functions or Airflow raise an alarm.

---

## Scenario 3: Backfill with NONATOMIC (output: partial success with no error returned)

**Story:** you reload January to June 1998, and one bad month should not block the other five. The `p_fail_month` parameter simulates a bad month by forcing a divide-by-zero.

```sql
-- 3.1 Create the backfill procedure
CREATE OR REPLACE PROCEDURE sp_demo.sp_backfill_1998(p_fail_month int) NONATOMIC
AS $$
DECLARE
  v_from date;
  v_to   date;
BEGIN
  FOR v_m IN 1..6 LOOP
    v_from := to_date('1998-' || lpad(v_m::varchar, 2, '0') || '-01', 'YYYY-MM-DD');
    v_to   := last_day(v_from);

    DELETE FROM sp_demo.daily_sales WHERE order_date BETWEEN v_from AND v_to;   -- autocommits

    INSERT INTO sp_demo.daily_sales (order_date, nation, order_cnt, revenue, loaded_at)
    SELECT o.o_orderdate, n.n_name, count(*),
           sum(o.o_totalprice) / CASE WHEN v_m = p_fail_month THEN 0 ELSE 1 END,   -- simulated bad month
           getdate()
    FROM public.orders   o
    JOIN public.customer c ON c.c_custkey   = o.o_custkey
    JOIN public.nation   n ON n.n_nationkey = c.c_nationkey
    WHERE o.o_orderdate BETWEEN v_from AND v_to
    GROUP BY 1, 2;

    -- Audit what actually landed for this month
    INSERT INTO sp_demo.audit_log (proc_name, p_from, p_to, rows_loaded, status)
    SELECT 'sp_backfill_1998', v_from, v_to, count(*),
           CASE WHEN count(*) > 0 THEN 'SUCCESS' ELSE 'FAILED' END
    FROM sp_demo.daily_sales WHERE order_date BETWEEN v_from AND v_to;

    RAISE INFO 'Month % processed', v_m;
  END LOOP;

EXCEPTION CONTINUE_HANDLER WHEN OTHERS THEN
  -- Log the error, then resume at the statement after the one that failed
  INSERT INTO sp_demo.error_log (proc_name, p_from, p_to, err_state, err_msg)
  VALUES ('sp_backfill_1998', v_from, v_to, SQLSTATE, SQLERRM);
END;
$$ LANGUAGE plpgsql;
```

```sql
-- 3.2 Run the backfill and make March fail
CALL sp_demo.sp_backfill_1998(3);
```

```sql
-- 3.3 Check the results month by month
SELECT p_from, p_to, rows_loaded, status
FROM sp_demo.audit_log
WHERE proc_name = 'sp_backfill_1998'
ORDER BY logged_at DESC, p_from LIMIT 6;

SELECT p_from, err_state, trim(err_msg) AS err_msg
FROM sp_demo.error_log WHERE proc_name = 'sp_backfill_1998'
ORDER BY logged_at DESC LIMIT 1;
```

**Expected output**

```
-- CALL: no ERROR is returned to the caller
INFO:  Month 1 processed
INFO:  Month 2 processed
INFO:  Month 3 processed
...
CALL

-- audit_log
   p_from   |    p_to    | rows_loaded | status
------------+------------+-------------+---------
 1998-01-01 | 1998-01-31 |         775 | SUCCESS
 1998-02-01 | 1998-02-28 |         700 | SUCCESS
 1998-03-01 | 1998-03-31 |           0 | FAILED
 1998-04-01 | 1998-04-30 |         750 | SUCCESS
 1998-05-01 | 1998-05-31 |         775 | SUCCESS
 1998-06-01 | 1998-06-30 |         750 | SUCCESS

-- error_log: one row for 1998-03-01 with a divide-by-zero message
```

> ⚠️ **Trade-off:** in NONATOMIC mode each statement commits on its own, so March's DELETE committed before its INSERT failed. March is now **empty** in the mart. Repair it with:
>
> ```sql
> CALL sp_demo.sp_load_daily_sales('1998-03-01', '1998-03-31', 1);
> ```
>
> Because the caller receives no error, your orchestrator must check `audit_log` or `error_log` to detect the failure.

---

## Scenario 4: Analyst refresh with SECURITY DEFINER (output: controlled access)

**Story:** an analyst must be able to refresh a month of the mart without reading `public.orders` or `public.customer`, which contain PII. You create a restricted test user, then act as that user with `SET SESSION AUTHORIZATION`.

```sql
-- 4.1 Wrapper procedure that runs with the owner's privileges
CREATE OR REPLACE PROCEDURE sp_demo.sp_refresh_month(p_month date)
AS $$
DECLARE
  v_from date := date_trunc('month', p_month)::date;
  v_to   date := last_day(p_month);
BEGIN
  CALL sp_demo.sp_load_daily_sales(v_from, v_to, 1);
END;
$$ LANGUAGE plpgsql
SECURITY DEFINER;
```

```sql
-- 4.2 Restricted test caller: a role with only what the demo needs, and a user with no password
CREATE ROLE demo_analyst;
GRANT USAGE   ON SCHEMA sp_demo TO ROLE demo_analyst;
GRANT SELECT  ON sp_demo.daily_sales TO ROLE demo_analyst;
REVOKE EXECUTE ON PROCEDURE sp_demo.sp_refresh_month(date) FROM PUBLIC;
GRANT EXECUTE ON PROCEDURE sp_demo.sp_refresh_month(date) TO ROLE demo_analyst;

CREATE USER demo_analyst_user PASSWORD DISABLE;   -- can't sign in; used only via SET SESSION AUTHORIZATION
GRANT ROLE demo_analyst TO demo_analyst_user;
```

Run the next four blocks **one at a time** in the same editor tab:

```sql
-- 4.3 Become the analyst
SET SESSION AUTHORIZATION 'demo_analyst_user';
SELECT current_user;
```

```sql
-- 4.4 Try to read raw data (expected to fail)
SELECT count(*) FROM public.orders;
```

```sql
-- 4.5 Refresh through the procedure (expected to work)
CALL sp_demo.sp_refresh_month('1998-07-15');
SELECT count(*) FROM sp_demo.daily_sales WHERE order_date BETWEEN '1998-07-01' AND '1998-07-31';
```

```sql
-- 4.6 Switch back to the admin user (important: the cleanup must run as admin)
RESET SESSION AUTHORIZATION;
SELECT current_user;
```

```sql
-- 4.7 Who called, and whose privileges were used
SELECT c.query_id,
       su.usename AS session_user,
       eu.usename AS privileges_of,
       trim(c.status) AS status,
       datediff(ms, c.start_time, c.end_time) AS ms,
       trim(c.query_text) AS call,
       c.caller_procedure_query_id
FROM sys_procedure_call c
LEFT JOIN pg_user su ON su.usesysid = c.session_user_id
LEFT JOIN pg_user eu ON eu.usesysid = c.security_user_id
WHERE c.query_text ILIKE '%sp_refresh_month%' OR c.query_text ILIKE '%sp_load_daily_sales%'
ORDER BY c.start_time DESC LIMIT 4;
```

**Expected output**

```
-- 4.3  current_user = demo_analyst_user
-- 4.4  ERROR: permission denied for relation orders
-- 4.5  INFO:  SUCCESS: 775 rows loaded for 1998-07-01 to 1998-07-31
--      count = 775
-- 4.6  current_user = awsuser (your admin user)
-- 4.7
 session_user      | privileges_of     | status  | call                                             | caller_procedure_query_id
-------------------+-------------------+---------+--------------------------------------------------+---------------------------
 demo_analyst_user | awsuser           | success | CALL sp_demo.sp_load_daily_sales( $1 , $2 , $3 ) | <outer query_id>
 demo_analyst_user | demo_analyst_user | success | CALL sp_demo.sp_refresh_month('1998-07-15');     |
```

The exact error wording in 4.4 can vary by Redshift version.

**Lesson:** the analyst started the call, but the nested load ran with the owner's privileges, as `privileges_of` shows. That is the purpose of `SECURITY DEFINER`, and it's why `EXECUTE` goes only to a specific role, never to PUBLIC. All objects in the SPs are schema-qualified, which prevents `search_path` hijacking.

> ⚠️ In this demo the owner is the admin, a superuser, so callers of `sp_refresh_month` borrow superuser privileges inside it. That's acceptable for a short-lived demo. In production, create definer SPs as a dedicated non-superuser owner with only the table rights the SP needs.

---

## Cleanup

**Run as:** the cluster admin user. If you're still acting as the analyst, run `RESET SESSION AUTHORIZATION;` first.

> ⚠️ This permanently deletes every procedure, table, and log row the demo created, plus `demo_analyst` and `demo_analyst_user`. It doesn't touch the TPC-H tables, including `public.nation`.

```sql
-- C.1 List the procedures you're about to drop
SELECT n.nspname AS schema_name, p.proname AS procedure_name
FROM pg_proc_info p
JOIN pg_namespace n ON n.oid = p.pronamespace
WHERE p.prokind = 'p' AND n.nspname = 'sp_demo'
ORDER BY 2;
-- expected: sp_backfill_1998, sp_load_daily_sales, sp_refresh_month
```

```sql
-- C.2 Drop every procedure created in this demo (DROP PROCEDURE needs the argument types)
DROP PROCEDURE IF EXISTS sp_demo.sp_refresh_month(date);
DROP PROCEDURE IF EXISTS sp_demo.sp_backfill_1998(int);
DROP PROCEDURE IF EXISTS sp_demo.sp_load_daily_sales(date, date, int);
```

```sql
-- C.3 Verify no procedures remain (expected: 0 rows)
SELECT n.nspname, p.proname
FROM pg_proc_info p
JOIN pg_namespace n ON n.oid = p.pronamespace
WHERE p.prokind = 'p' AND n.nspname = 'sp_demo';
```

```sql
-- C.4 Drop the demo tables, then the schema.
-- No CASCADE on purpose: if anything unexpected is left, DROP SCHEMA fails and tells you.
DROP TABLE IF EXISTS sp_demo.daily_sales;
DROP TABLE IF EXISTS sp_demo.audit_log;
DROP TABLE IF EXISTS sp_demo.error_log;
DROP SCHEMA IF EXISTS sp_demo;
```

```sql
-- C.5 Remove the Scenario 4 test user and role
-- (after C.4, so no object grants remain on the role)
REVOKE ROLE demo_analyst FROM demo_analyst_user;
DROP USER IF EXISTS demo_analyst_user;
DROP ROLE IF EXISTS demo_analyst;
```

```sql
-- C.6 Verify (expected: 0 rows for each)
SELECT nspname   FROM pg_namespace WHERE nspname = 'sp_demo';
SELECT usename   FROM pg_user      WHERE usename = 'demo_analyst_user';
SELECT role_name FROM svv_roles    WHERE role_name = 'demo_analyst';
```

---

## References

- [Overview of stored procedures](https://docs.aws.amazon.com/redshift/latest/dg/stored-procedure-create.html)
- [Managing transactions (default vs NONATOMIC)](https://docs.aws.amazon.com/redshift/latest/dg/stored-procedure-transaction-management.html)
- [Trapping errors and CONTINUE_HANDLER](https://docs.aws.amazon.com/redshift/latest/dg/stored-procedure-trapping-errors.html)
- [Security and privileges for stored procedures](https://docs.aws.amazon.com/redshift/latest/dg/stored-procedure-security-and-privileges.html)
- [Returning a result set](https://docs.aws.amazon.com/redshift/latest/dg/stored-procedure-result-set.html)
- [Stored procedure limitations](https://docs.aws.amazon.com/redshift/latest/dg/stored-procedure-constraints.html)
- [Unsupported PostgreSQL features (no triggers)](https://docs.aws.amazon.com/redshift/latest/dg/c_unsupported-postgresql-features.html)
- [Scheduled queries with Query Editor v2](https://docs.aws.amazon.com/redshift/latest/mgmt/query-editor-v2-schedule-query.html)
- [SYS_PROCEDURE_CALL](https://docs.aws.amazon.com/redshift/latest/dg/SYS_PROCEDURE_CALL.html), [SYS_PROCEDURE_MESSAGES](https://docs.aws.amazon.com/redshift/latest/dg/SYS_PROCEDURE_MESSAGES.html)
- [Amazon Redshift pricing](https://aws.amazon.com/redshift/pricing/)

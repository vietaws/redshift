# Redshift Security: IAM, Column-Level, Row-Level, and Dynamic Data Masking

Amazon Redshift Serverless secures data in layers. IAM decides who can connect, database roles decide which tables and columns a user can touch, row-level security (RLS) decides which rows come back, and dynamic data masking (DDM) decides what a returned value looks like. This guide explains each layer, shows how to combine them, and gives a copy-paste demo for the Redshift Query Editor v2 (QEv2) on a Serverless workgroup (`dev` database, `public` schema).

The demo runs two ways:

- **Simple option (sections 4 to 8):** one QEv2 tab connected as the namespace admin. You switch between test users with `SET SESSION AUTHORIZATION`. No extra IAM roles are needed.
- **IAM option (section 9):** each persona signs in through its own AWS IAM role. It shows the full IAM-to-database mapping and uses the same database roles and policies.

- [1. The layers at a glance](#1-the-layers-at-a-glance)
- [2. RLS vs DDM vs CLS](#2-rls-vs-ddm-vs-cls)
- [3. Combining columns, rows, and masking](#3-combining-columns-rows-and-masking)
- [4. Demo setup: one admin tab (simple option)](#4-demo-setup-one-admin-tab-simple-option)
- [5. Sample data](#5-sample-data)
- [6. Demo steps](#6-demo-steps)
- [7. Aggregates under RLS and DDM](#7-aggregates-under-rls-and-ddm)
- [8. Inspect and clean up](#8-inspect-and-clean-up)
- [9. Running the demo with real AWS IAM roles (option A)](#9-running-the-demo-with-real-aws-iam-roles-option-a)
- [10. Best practices, limitations, cost and performance](#10-best-practices-limitations-cost-and-performance)
- [11. Troubleshooting](#11-troubleshooting)
- [12. References](#12-references)

---

## 1. The layers at a glance

| Layer | Mechanism | Question it answers |
|---|---|---|
| Authentication | IAM role session (`redshift-serverless:GetCredentials`), federated IdP, or IAM Identity Center | Who are you? |
| Object authorization | RBAC: `CREATE ROLE`, `GRANT SELECT / INSERT / UPDATE / DELETE` | Which tables can you read or write? |
| Column-level security (CLS) | `GRANT SELECT (col, ...) ON table TO ROLE r` | Which columns can you query? |
| Row-level security (RLS) | `CREATE RLS POLICY`, `ATTACH RLS POLICY` | Which rows can you see? |
| Dynamic data masking (DDM) | `CREATE MASKING POLICY`, `ATTACH MASKING POLICY` | What does a visible value look like? |

IAM only controls who can connect. Every restriction on tables, columns, rows, and values is enforced inside Redshift by the database roles and policies. Superusers and `sys:secadmin` bypass RLS, because RLS policies attached to them are ignored.

## 2. RLS vs DDM vs CLS

RLS removes whole rows from the result. DDM keeps every row but changes what a column shows. CLS rejects the query if it names a column you weren't granted.

Take 4 employees:

| name | dept | salary |
|---|---|---|
| Alice | Sales | 85,000 |
| Bob | Sales | 120,000 |
| Carol | HR | 72,000 |
| David | HR | 130,000 |

| Control | Rule | What the user gets | `COUNT(*)` |
|---|---|---|---|
| RLS | `salary < 100000` | Alice and Carol only. Bob and David do not exist for this user. | 2 |
| DDM | salary is NULL when `>= 100000` | All 4 rows. Bob and David show NULL salary. | 4 |
| CLS | `salary` not granted | `SELECT salary` or `SELECT *` fails with permission denied. | n/a |

| Scenario | Use |
|---|---|
| Users must not know certain records exist (a regional manager sees only their region) | RLS |
| Users need the full picture but not the sensitive value (support sees the last 4 of an SSN, analysts see counts but not high salaries) | DDM |
| Users must not know a column exists or contains data | CLS |
| Real systems | All three together |

## 3. Combining columns, rows, and masking

| Feature | Multi-column and multi-row support |
|---|---|
| CLS | One `GRANT SELECT (c1, c2, c3, ...)` covers any set of columns. |
| RLS | One policy can test several columns, for example `WITH (dept VARCHAR(20), region VARCHAR(10)) USING (dept IN ('Sales','Finance') AND region <> 'EMEA')`. Use `AND`, `OR`, and `IN`. |
| CLS + RLS | Documented as working together. The column grant limits columns, the policy limits rows. |
| DDM | Each masked column gets its own policy. A policy can take several input columns (`ATTACH ... USING (salary, dept)`), which is conditional masking. |
| Several RLS policies on one role | The AWS pages used for this guide do not say how they combine. Use one policy per role and put all the logic in its predicate. |

Order of evaluation for a query: object and column grants are checked first, RLS filters rows, and DDM shapes the values that remain.

## 4. Demo setup: one admin tab (simple option)

### 4.1 What you need

- A Redshift Serverless workgroup with the `dev` database and `public` schema.
- Access to QEv2 for an IAM identity that has `AmazonRedshiftQueryEditorV2FullAccess` (or equivalent) and `redshift-serverless:GetCredentials` on the workgroup.
- The namespace admin user name and password. In QEv2, connect the tab with **Database user name and password**. Creating roles, RLS policies, and masking policies needs a superuser or `sys:secadmin`, and an IAM role session is neither.

### 4.2 Test users and roles

The demo uses four test users. Each user gets one database role, and all grants and policies attach to the role, not the user.

| DB user | DB role | Purpose |
|---|---|---|
| `u_col` | `r_col` | CLS |
| `u_rls_sal` | `r_rls_sal` | RLS: `salary < 100000` |
| `u_ddm` | `r_ddm` | DDM on `ssn`, `email`, `salary` |
| `u_combo` | `r_combo` | CLS + multi-column RLS + DDM |

### 4.3 How to switch between users

The admin is a superuser, so it can act as any database user in the same tab.

```sql
SET SESSION AUTHORIZATION u_col;       -- act as u_col
SELECT current_user;                   -- confirm
SELECT emp_id, name, salary FROM public.employees;
RESET SESSION AUTHORIZATION;           -- back to admin
```

Rules for the demo:

- The setting lasts for the tab's connection, so run `SET`, the persona queries, and `RESET` in the same tab.
- Run statements that are expected to fail one at a time. If a statement errors partway through a multi-statement run, QEv2 stops and the session stays as the test user. If that happens, run `RESET SESSION AUTHORIZATION;` and confirm with `SELECT current_user;`.
- This option tests the database permissions only. It does not test IAM roles, trust policies, or `GetCredentials`. Section 9 covers those.
- QEv2 runs the selected text, so select one block and choose **Run**. Expected results are listed after each block.

## 5. Sample data

One table, `public.employees`, 12 rows. All SSNs and emails are fake.

| emp_id | name | dept | region | salary | ssn | email |
|---|---|---|---|---|---|---|
| 1 | Alice Tan | Sales | APAC | 85,000 | 111-22-3301 | alice@corp.com |
| 2 | Bob Lee | Sales | EMEA | 120,000 | 111-22-3302 | bob@corp.com |
| 3 | Carol Nguyen | Sales | AMER | 95,000 | 111-22-3303 | carol@corp.com |
| 4 | David Kim | Engineering | APAC | 130,000 | 111-22-3304 | david@corp.com |
| 5 | Eva Mueller | Engineering | EMEA | 110,000 | 111-22-3305 | eva@corp.com |
| 6 | Frank Wu | Engineering | AMER | 98,000 | 111-22-3306 | frank@corp.com |
| 7 | Grace Ho | HR | APAC | 72,000 | 111-22-3307 | grace@corp.com |
| 8 | Henry Ford | HR | AMER | 75,000 | 111-22-3308 | henry@corp.com |
| 9 | Ivy Chen | Finance | APAC | 105,000 | 111-22-3309 | ivy@corp.com |
| 10 | Jack Smith | Finance | AMER | 150,000 | 111-22-3310 | jack@corp.com |
| 11 | Kara Singh | Finance | EMEA | 90,000 | 111-22-3311 | kara@corp.com |
| 12 | Liam Brown | Sales | AMER | 60,000 | 111-22-3312 | liam@corp.com |

Reference numbers used by the checks below:

- 7 rows have `salary < 100000` (emp_id 1, 3, 6, 7, 8, 11, 12). They sum to **575,000**.
- 5 rows have `salary >= 100000` (emp_id 2, 4, 5, 9, 10).
- All 12 salaries sum to 1,190,000 (average 99,166.67).

## 6. Demo steps

Every block runs in the one admin tab. Lines marked `-- as admin` need no switch. Persona blocks start with `SET SESSION AUTHORIZATION` and end with `RESET SESSION AUTHORIZATION`.

```sql
RESET SESSION AUTHORIZATION;
SELECT current_user, session_user;   -- both should show your admin user name
```

### 6.1 Setup

Create the table, load the data, create the DB roles and test users, and map each user to its role.

```sql
CREATE TABLE public.employees (
  emp_id  INT,
  name    VARCHAR(30),
  dept    VARCHAR(20),
  region  VARCHAR(10),
  salary  DECIMAL(10,2),
  ssn     VARCHAR(11),
  email   VARCHAR(100)
);

INSERT INTO public.employees VALUES
(1,'Alice Tan','Sales','APAC',85000,'111-22-3301','alice@corp.com'),
(2,'Bob Lee','Sales','EMEA',120000,'111-22-3302','bob@corp.com'),
(3,'Carol Nguyen','Sales','AMER',95000,'111-22-3303','carol@corp.com'),
(4,'David Kim','Engineering','APAC',130000,'111-22-3304','david@corp.com'),
(5,'Eva Mueller','Engineering','EMEA',110000,'111-22-3305','eva@corp.com'),
(6,'Frank Wu','Engineering','AMER',98000,'111-22-3306','frank@corp.com'),
(7,'Grace Ho','HR','APAC',72000,'111-22-3307','grace@corp.com'),
(8,'Henry Ford','HR','AMER',75000,'111-22-3308','henry@corp.com'),
(9,'Ivy Chen','Finance','APAC',105000,'111-22-3309','ivy@corp.com'),
(10,'Jack Smith','Finance','AMER',150000,'111-22-3310','jack@corp.com'),
(11,'Kara Singh','Finance','EMEA',90000,'111-22-3311','kara@corp.com'),
(12,'Liam Brown','Sales','AMER',60000,'111-22-3312','liam@corp.com');

-- Check
SELECT COUNT(*), SUM(salary) FROM public.employees;
-- Output Expected: `12`, `1190000.00`.

SELECT * FROM public.employees;

-- all roles
SELECT * FROM svv_roles;

-- all users
SELECT usename, usesysid, usesuper FROM pg_user ORDER BY usename;
-- or: SELECT * FROM svv_user_info;

-- which roles are granted to which users
SELECT * FROM svv_user_grants;

-- which roles are granted to other roles (nested roles)
SELECT * FROM svv_role_grants;

CREATE ROLE r_col;
CREATE ROLE r_rls_sal;
CREATE ROLE r_ddm;
CREATE ROLE r_combo;

CREATE USER u_col     PASSWORD DISABLE;
CREATE USER u_rls_sal PASSWORD DISABLE;
CREATE USER u_ddm     PASSWORD DISABLE;
CREATE USER u_combo   PASSWORD DISABLE;

GRANT ROLE r_col     TO u_col;
GRANT ROLE r_rls_sal TO u_rls_sal;
GRANT ROLE r_ddm     TO u_ddm;
GRANT ROLE r_combo   TO u_combo;


```

### 6.2 Scenario 1: read and write (RBAC)

**As admin.** A write succeeds. The transaction is rolled back so the data stays unchanged for later checks.

```sql
BEGIN;
UPDATE public.employees SET salary = 86000 WHERE emp_id = 1;
SELECT emp_id, salary FROM public.employees WHERE emp_id = 1;
ROLLBACK;
SELECT emp_id, salary FROM public.employees WHERE emp_id = 1;
```

Expected: `86000.00` inside the transaction, `85000.00` after the rollback.

**As admin.** Grant read access.

```sql
GRANT USAGE ON SCHEMA public TO ROLE r_col, ROLE r_rls_sal, ROLE r_ddm, ROLE r_combo;
GRANT SELECT ON public.employees TO ROLE r_rls_sal, ROLE r_ddm;
```

**As `u_rls_sal`.** Writes are denied, because the role only has `SELECT`. Run each statement on its own.

```sql
SET SESSION AUTHORIZATION u_rls_sal;
```
```sql
UPDATE public.employees SET salary = 1 WHERE emp_id = 1;
```
```sql
RESET SESSION AUTHORIZATION;
```

Expected for the `UPDATE`: `permission denied for relation employees`.

### 6.3 Scenario 2: column-level security

**As admin**

```sql
GRANT SELECT (emp_id, name, dept, region, salary) ON public.employees TO ROLE r_col;
```

**As `u_col`.** Run each statement on its own.

```sql
SET SESSION AUTHORIZATION u_col;
```
```sql
SELECT emp_id, name, salary FROM public.employees ORDER BY emp_id;   -- allowed
```
```sql
SELECT * FROM public.employees;                                      -- denied
```
```sql
SELECT ssn FROM public.employees;                                    -- denied
```
```sql
RESET SESSION AUTHORIZATION;
```

Expected: the first query returns 12 rows. The other two fail with permission denied, because `ssn` and `email` were not granted.

### 6.4 Scenario 3: row-level security by salary

Turning RLS on means a user with no attached policy sees zero rows. Attach a pass-through policy to the roles that should keep seeing everything.

**As admin**

```sql
ALTER TABLE public.employees ROW LEVEL SECURITY ON;

CREATE RLS POLICY p_all USING (true);
CREATE RLS POLICY p_low_salary
  WITH (salary DECIMAL(10,2))
  USING (salary < 100000);

ATTACH RLS POLICY p_all        ON public.employees TO ROLE r_col, ROLE r_ddm;
ATTACH RLS POLICY p_low_salary ON public.employees TO ROLE r_rls_sal;

-- Admin bypasses RLS
SELECT COUNT(*) FROM public.employees;
```

Expected for admin: `12`.

**As `u_rls_sal`**

```sql
SET SESSION AUTHORIZATION u_rls_sal;
SELECT emp_id, name, salary FROM public.employees ORDER BY emp_id;
SELECT COUNT(*), SUM(salary), AVG(salary) FROM public.employees;
RESET SESSION AUTHORIZATION;
```

Expected: 7 rows (emp_id 1, 3, 6, 7, 8, 11, 12). Count `7`, sum `575000.00`, average `82142.857...`. The 5 high earners do not exist for this user.

**As `u_col`.** Re-run `SELECT emp_id, name, salary FROM public.employees;` between `SET` and `RESET`. It still returns 12 rows because `p_all` is attached.

### 6.5 Scenario 4: dynamic data masking

Masking policy input and output types must match, so each expression is cast.

**As admin**

```sql
-- partial redaction
CREATE MASKING POLICY m_ssn
  WITH (ssn VARCHAR(11))
  USING (('XXX-XX-' || RIGHT(ssn, 4))::VARCHAR(11));

-- consistent hash: joinable, not readable (64 hex characters)
CREATE MASKING POLICY m_email
  WITH (email VARCHAR(100))
  USING (SHA2(email, 256)::VARCHAR(100));

-- value limit: hide salaries at or above 100000, keep the row
CREATE MASKING POLICY m_salary
  WITH (salary DECIMAL(10,2))
  USING (CASE WHEN salary < 100000 THEN salary ELSE NULL::DECIMAL(10,2) END);

ATTACH MASKING POLICY m_ssn    ON public.employees(ssn)    TO ROLE r_ddm PRIORITY 10;
ATTACH MASKING POLICY m_email  ON public.employees(email)  TO ROLE r_ddm PRIORITY 10;
ATTACH MASKING POLICY m_salary ON public.employees(salary) TO ROLE r_ddm PRIORITY 10;
```

**As `u_ddm`**

```sql
SET SESSION AUTHORIZATION u_ddm;
SELECT emp_id, name, salary, ssn, email FROM public.employees ORDER BY emp_id;
SELECT COUNT(*), COUNT(salary), SUM(salary) FROM public.employees;
RESET SESSION AUTHORIZATION;
```

Expected for the first query:

- 12 rows.
- `salary` is NULL for emp_id 2, 4, 5, 9, 10.
- `ssn` looks like `XXX-XX-3301`.
- `email` is a 64-character hash.

Expected for the second query: `12`, `7`, `575000.00`. The row count is still 12, which is the difference from RLS.

### 6.6 Scenario 5: column grant, multi-column RLS, and DDM together

The combo user sees only Sales and Finance rows outside EMEA, cannot touch `ssn`, and sees salaries only below 100,000.

**As admin**

```sql
-- CLS: six columns, no ssn
GRANT SELECT (emp_id, name, dept, region, salary, email) ON public.employees TO ROLE r_combo;

-- RLS: one policy testing two columns
CREATE RLS POLICY p_sales_fin
  WITH (dept VARCHAR(20), region VARCHAR(10))
  USING (dept IN ('Sales','Finance') AND region <> 'EMEA');
ATTACH RLS POLICY p_sales_fin ON public.employees TO ROLE r_combo;

-- DDM: reuse the salary and email policies
ATTACH MASKING POLICY m_salary ON public.employees(salary) TO ROLE r_combo PRIORITY 10;
ATTACH MASKING POLICY m_email  ON public.employees(email)  TO ROLE r_combo PRIORITY 10;
```

**As `u_combo`.** Run the denied statements one at a time.

```sql
SET SESSION AUTHORIZATION u_combo;
SELECT emp_id, name, dept, region, salary, email
FROM public.employees ORDER BY emp_id;
```
```sql
SELECT ssn FROM public.employees;      -- denied
```
```sql
SELECT * FROM public.employees;        -- denied
```
```sql
RESET SESSION AUTHORIZATION;
```

Expected for the first query: 5 rows.

| emp_id | name | dept | region | salary | email |
|---|---|---|---|---|---|
| 1 | Alice Tan | Sales | APAC | 85000.00 | hash |
| 3 | Carol Nguyen | Sales | AMER | 95000.00 | hash |
| 9 | Ivy Chen | Finance | APAC | NULL | hash |
| 10 | Jack Smith | Finance | AMER | NULL | hash |
| 12 | Liam Brown | Sales | AMER | 60000.00 | hash |

Bob (EMEA) and Kara (EMEA) are removed by RLS. Ivy and Jack remain visible but their salaries are masked. The other two queries fail with permission denied.

### 6.7 Scenario summary

| # | Acting as | Check | Expected |
|---|---|---|---|
| 1 | admin | `UPDATE` inside `BEGIN ... ROLLBACK` | OK, data unchanged |
| 1 | `u_rls_sal` | `UPDATE` | permission denied |
| 2 | `u_col` | `SELECT emp_id, name, salary` | 12 rows |
| 2 | `u_col` | `SELECT *` or `SELECT ssn` | permission denied |
| 3 | `u_rls_sal` | `COUNT(*), SUM(salary)` | 7 rows, 575,000 |
| 3 | admin | `COUNT(*)` | 12 (RLS bypass) |
| 4 | `u_ddm` | `SELECT emp_id, name, salary, ssn, email` | 12 rows, 5 NULL salaries, masked ssn, hashed email |
| 4 | `u_ddm` | `COUNT(*), COUNT(salary), SUM(salary)` | 12, 7, 575,000 |
| 5 | `u_combo` | `SELECT emp_id, name, dept, region, salary, email` | 5 rows, NULL salary for emp_id 9 and 10 |
| 5 | `u_combo` | `SELECT ssn` | permission denied |

## 7. Aggregates under RLS and DDM

A user who runs `AVG(salary)` gets a number that silently excludes the high earners in both cases. The number is not an error and not the true average.

Using the 4-employee example from section 2 (true average 101,750):

| Control | Rows the query sees | `AVG(salary)` | `COUNT(*)` |
|---|---|---|---|
| RLS (`salary < 100000`) | Alice, Carol | 78,500 | 2 |
| DDM (NULL when `>= 100000`) | All 4, Bob and David NULL | 78,500, because `AVG` ignores NULLs | 4 |

With DDM, a user can run `COUNT(*) - COUNT(salary)` and learn how many values are hidden. With RLS they cannot.

If the masked value is a constant instead of NULL, the aggregate counts it as real data:

| DDM output for hidden salaries | `AVG(salary)` | Calculation |
|---|---|---|
| NULL | 78,500 | (85,000 + 72,000) / 2 |
| 0 | 39,250 | (85,000 + 0 + 72,000 + 0) / 4 |
| 100,000 (cap) | 89,250 | (85,000 + 100,000 + 72,000 + 100,000) / 4 |

On the demo table:

| Acting as | `SUM(salary)` | `AVG(salary)` | Notes |
|---|---|---|---|
| admin (true values) | 1,190,000 | 99,166.67 | 12 rows |
| `u_rls_sal` (RLS) | 575,000 | 82,142.86 | 7 rows |
| `u_ddm` (NULL mask) | 575,000 | 82,142.86 | 12 rows, 7 non-NULL |
| mask to 0 | 575,000 | 47,916.67 | 12 rows counted |
| mask to 100,000 | 1,075,000 | 89,583.33 | 12 rows counted |

Use NULL when hidden rows must stay out of aggregates. Use a constant only for display columns nobody aggregates, or when you want a deliberate floor or cap. A numeric column cannot return text such as `'***'`, so use NULL, a number, or a banded value such as `ROUND(salary, -5)`.

If users need the true average without seeing individual salaries, neither feature does that directly. Publish a precomputed aggregate view or table and grant access to it instead of the base table.

## 8. Inspect and clean up

### 8.1 Inspect (as admin)

These system views list policies and attachments. Confirm the names exist in your workgroup before relying on them.

```sql
SELECT * FROM svv_rls_policy;
SELECT * FROM svv_rls_attached_policy;
SELECT * FROM svv_masking_policy;
SELECT * FROM svv_attached_masking_policy;
```

An `EXPLAIN` on an RLS-protected table lists the protected relations.

### 8.2 Clean up (as admin)

First confirm the session is back to admin with `SELECT current_user;`. Detach policies before dropping them, and drop the table before the users and roles. Run in this order.

```sql
-- RLS
DETACH RLS POLICY p_all         ON public.employees FROM ROLE r_col, ROLE r_ddm;
DETACH RLS POLICY p_low_salary  ON public.employees FROM ROLE r_rls_sal;
DETACH RLS POLICY p_sales_fin   ON public.employees FROM ROLE r_combo;
ALTER TABLE public.employees ROW LEVEL SECURITY OFF;
DROP RLS POLICY p_all;
DROP RLS POLICY p_low_salary;
DROP RLS POLICY p_sales_fin;

-- DDM
DETACH MASKING POLICY m_ssn    ON public.employees(ssn)    FROM ROLE r_ddm;
DETACH MASKING POLICY m_email  ON public.employees(email)  FROM ROLE r_ddm;
DETACH MASKING POLICY m_salary ON public.employees(salary) FROM ROLE r_ddm;
DETACH MASKING POLICY m_email  ON public.employees(email)  FROM ROLE r_combo;
DETACH MASKING POLICY m_salary ON public.employees(salary) FROM ROLE r_combo;
DROP MASKING POLICY m_ssn;
DROP MASKING POLICY m_email;
DROP MASKING POLICY m_salary;

-- Table, users, roles
DROP TABLE public.employees;
DROP USER u_col;
DROP USER u_rls_sal;
DROP USER u_ddm;
DROP USER u_combo;
DROP ROLE r_col;
DROP ROLE r_rls_sal;
DROP ROLE r_ddm;
DROP ROLE r_combo;
```

If you also ran section 9, drop the `IAMR:` users listed there.

## 9. Running the demo with real AWS IAM roles (option A)

Use this when you also want to see IAM authentication end to end. The database roles, grants, RLS policies, and masking policies are identical to sections 6.1 to 6.6. Only the way a persona connects changes. Each persona signs in through its own IAM role, and Redshift turns that IAM role session into a database user.

### 9.1 What lives where

| Item | Lives in | Created with | Purpose |
|---|---|---|---|
| `r_col`, `r_rls_sal`, `r_ddm`, `r_combo` | Redshift | `CREATE ROLE` | Hold grants, RLS and masking attachments |
| `"IAMR:rs-demo-col"` etc. | Redshift | `CREATE USER` (or auto-created on first connect) | The identity an IAM role session becomes |
| `rs-demo-col` etc. | AWS IAM | IAM console or CLI | Separate QEv2 sign-in per persona |

IAM controls only who can connect. All data restrictions still come from the Redshift roles and policies. Changing IAM permissions later does not change what a connected user sees, except by blocking the connection.

### 9.2 IAM roles

| IAM role | Maps to DB role | Purpose |
|---|---|---|
| `rs-demo-admin` | none (uses the namespace admin user and password) | Setup, writes, cleanup, RLS bypass check |
| `rs-demo-col` | `r_col` | CLS |
| `rs-demo-rls-sal` | `r_rls_sal` | RLS: `salary < 100000` |
| `rs-demo-ddm` | `r_ddm` | DDM |
| `rs-demo-combo` | `r_combo` | CLS + multi-column RLS + DDM |

Rename the IAM roles if you like, but keep the DB user names in the SQL in sync.

### 9.3 IAM permissions

**Personas (`rs-demo-col`, `rs-demo-rls-sal`, `rs-demo-ddm`, `rs-demo-combo`)**

1. Attach the AWS managed policy `AmazonRedshiftQueryEditorV2NoSharing`. It grants QEv2 access, including listing serverless workgroups and namespaces, without sharing saved queries between personas.
2. Add this inline policy. The managed policy does not include `GetCredentials`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "redshift-serverless:GetCredentials",
      "Resource": "arn:aws:redshift-serverless:<region>:<account-id>:workgroup/<workgroup-id>"
    }
  ]
}
```

Do not attach `AmazonRedshiftFullAccess` or `AmazonRedshiftDataFullAccess` to personas. They grant far more than the demo needs.

**Admin (`rs-demo-admin`)**

1. Attach `AmazonRedshiftQueryEditorV2FullAccess`.
2. Add the same inline `GetCredentials` policy.
3. Connect the admin tab with the namespace admin user name and password, as in section 4.1.

**Trust policy (all five roles)**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::<account-id>:user/<your-iam-user>" },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

### 9.4 Mapping an IAM role to a database user

An IAM role session should appear in Redshift as a database user named `IAMR:<role-name>`. QEv2's **Federated user** connection can also read `RedshiftDbUser` and `RedshiftDbGroups` principal tags, so confirm the real name before you write grants:

1. In the AWS console, use **Switch role** to assume `rs-demo-col`. Use a separate browser profile or incognito window per persona, because a browser session holds one assumed role at a time.
2. Open QEv2, connect to the workgroup, and run `SELECT current_user;`.
3. In the admin tab, list the mapped users and grant the roles:

```sql
SELECT usename FROM pg_user WHERE usename LIKE 'IAMR:%' ORDER BY 1;

GRANT ROLE r_col     TO "IAMR:rs-demo-col";
GRANT ROLE r_rls_sal TO "IAMR:rs-demo-rls-sal";
GRANT ROLE r_ddm     TO "IAMR:rs-demo-ddm";
GRANT ROLE r_combo   TO "IAMR:rs-demo-combo";
```

Use the exact string that `current_user` returned. If a persona cannot connect because the user does not exist yet, the admin can create it first with `CREATE USER "IAMR:rs-demo-col" PASSWORD DISABLE;`.

### 9.5 Running the scenarios

- Run the **admin** blocks of section 6 in the admin tab, as before.
- For each **persona** block, run it in that persona's own browser session. Skip the `SET SESSION AUTHORIZATION` and `RESET SESSION AUTHORIZATION` lines, because the session is already that user.
- Expected results are identical to section 6.7.

### 9.6 Cleanup

After the section 8.2 script, also drop the IAM-mapped users, then delete the five IAM roles in the IAM console.

```sql
DROP USER "IAMR:rs-demo-col";
DROP USER "IAMR:rs-demo-rls-sal";
DROP USER "IAMR:rs-demo-ddm";
DROP USER "IAMR:rs-demo-combo";
```

### 9.7 Simple vs IAM option

| | Simple (sections 4 to 8) | IAM (section 9) |
|---|---|---|
| IAM roles to create | none beyond your own QEv2 access | 5 |
| How personas switch | `SET SESSION AUTHORIZATION` in one tab | One browser session per persona |
| Tests DB permissions, RLS, CLS, DDM | yes | yes |
| Tests IAM sign-in, trust policy, `GetCredentials`, `IAMR:` mapping | no | yes |
| Setup effort | low | medium |

## 10. Best practices, limitations, cost and performance

### 10.1 Best practices

- Grant to roles, never to individual users. Map IdP groups or IAM roles to DB roles.
- Use CLS for "must not know the column exists", RLS for "must not see the row", and DDM for "can see the row, not the value".
- Keep RLS policies simple. AWS recommends avoiding many joins in a policy. A lookup-table policy scans that table too.
- Put policies on base tables so there is no bypass path. For views, policies attached to the invoking user's roles apply to the base objects.
- Do not rely on session variables (`set_config`) in RLS for real security, because users can set their own values.
- Keep read and write in separate roles. Revoke default `PUBLIC` privileges on the schema in production.
- Delegate policy management with the `sys:secadmin` role instead of handing out superuser.
- Audit with the `SVV_*` views above and Redshift connection and user-activity logs.
- Prefer SQL or Lambda UDFs in masking policies. Python UDFs reach end of support after June 30, 2026.

### 10.2 Limitations (RLS)

| Limitation | Detail |
|---|---|
| Statements | RLS applies to `SELECT`, `UPDATE`, `DELETE`. It does not apply to `INSERT`, `COPY`, or `ALTER TABLE APPEND`. |
| Policy types | No correlated subqueries (`RLS policy could not be rewritten`). Some complex lookup policies work for `SELECT` but fail for `UPDATE` and `DELETE`. |
| Relations | Policies attach to tables, views, late-binding views, and materialized views. Not external tables, temporary tables, catalog tables, cross-database relations, or policy lookup tables. |
| Datashares | RLS-protected tables fail on consumer clusters unless you run `ALTER TABLE ... ROW LEVEL SECURITY OFF FOR DATASHARES`. That removes protection for the share. |
| Cross-database queries | Blocked for users without `IGNORE RLS`. |
| Session settings | `enable_case_sensitive_identifier`, `enable_case_sensitive_super_attribute`, and `downcase_delimited_identifier` must match their defaults or the query fails. |
| Views | A regular user cannot `CREATE OR REPLACE` a view that carries an RLS policy. Detach the policy first. Views with RLS cannot reference system tables. |
| Cursors | Do not change the session user between `DECLARE` and `FETCH` on RLS tables. |

### 10.3 Notes for DDM

- You cannot attach two different policies to the same column with equal priority, even for different roles. The same policy on different roles is allowed.
- A constant in a masking expression must be cast to the input type.
- Input and output types of a masking policy must match.
- Several policies on one column work with different priorities. The highest priority applies.

### 10.4 Cost and performance

- I found no separate charge for RLS, DDM, or RBAC in the AWS docs. You pay the normal Serverless RPU cost, and policy evaluation adds query compute.
- RLS can limit query optimization. A policy with a lookup table adds a scan on every query. AWS recommends testing performance before using RLS-protected views on large datasets.
- Masking expressions run on every query. Built-in SQL functions are cheap. Lambda UDFs add network latency and Lambda cost.
- If many masked users run the same heavy query, a pre-masked materialized view can be cheaper than evaluating the policy each time.
- Measure your own workload with `EXPLAIN` and `SYS_QUERY_HISTORY` with and without the policy.

## 11. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `SET SESSION AUTHORIZATION` fails | The tab is not connected as a superuser | Reconnect with the namespace admin user and password |
| Queries still run as a test user after an error | A failed statement stopped the run before `RESET` | Run `RESET SESSION AUTHORIZATION;` and check `SELECT current_user;` |
| `AccessDenied` or cannot connect in QEv2 (IAM option) | Missing `redshift-serverless:GetCredentials` on the workgroup ARN, or trust policy does not allow your user | Check the inline policy and ARN, and the trust policy |
| Connected as an IAM persona, but `SELECT` returns permission denied | DB user not mapped to a role, or the `current_user` string differs from the one in `GRANT ROLE` | Run `SELECT current_user;` and `SELECT usename FROM pg_user WHERE usename LIKE 'IAMR:%';`, then re-grant |
| Query returns 0 rows after enabling RLS | No RLS policy attached to the user's roles | Attach a policy (`p_all` for pass-through) |
| `permission denied for relation employees` on `SELECT *` | Column grant omits a column | Expected for CLS. Name only the granted columns |
| `RLS policy could not be rewritten` | Correlated subquery in the policy | Use an uncorrelated lookup or a simple predicate |
| `RLS protected relation does not support session level config on case sensitivity...` | Session option differs from the default | `RESET` the option or fix the user's default |
| Masking policy error about type mismatch | Policy output type differs from the column type | Cast the expression to the input type |
| Masking policy attach fails with a priority error | Two different policies on the same column with equal priority | Give them different priorities |
| `RLS-protected relation ... cannot be accessed via datasharing query` | RLS table shared through a datashare | Turn off RLS for datashares or use another control |

## 12. References

- [Row-level security](https://docs.aws.amazon.com/redshift/latest/dg/t_rls.html)
- [RLS considerations and limitations](https://docs.aws.amazon.com/redshift/latest/dg/t_rls_usage.html)
- [ATTACH RLS POLICY](https://docs.aws.amazon.com/redshift/latest/dg/r_ATTACH_RLS_POLICY.html)
- [Dynamic data masking](https://docs.aws.amazon.com/redshift/latest/dg/t_ddm.html)
- [CREATE MASKING POLICY](https://docs.aws.amazon.com/redshift/latest/dg/r_CREATE_MASKING_POLICY.html)
- [ATTACH MASKING POLICY](https://docs.aws.amazon.com/redshift/latest/dg/r_ATTACH_MASKING_POLICY.html)
- [Configuring your AWS account for query editor v2](https://docs.aws.amazon.com/redshift/latest/mgmt/query-editor-v2-getting-started.html)
- [Identity-based policies and managed policies for Amazon Redshift](https://docs.aws.amazon.com/redshift/latest/mgmt/redshift-iam-access-control-identity-based.html)

# Distribution styles: how they work, when to use each, best practices

A table's distribution style decides which slice stores each row. Redshift applies it when rows are written. The goal is to put rows where joins and aggregations need them before a query runs, so the query moves as little data between nodes as possible. Use `AUTO` unless testing shows a specific style is better.


## 1. How distribution works

- **Level:** distribution is set **per table**. A table has one style. With KEY, you choose **one column**, and each **row** is placed by that column's value.
- **When it's applied:** on write (COPY, INSERT, CTAS). The leader assigns each row to a slice, and the slice compresses and stores it. See [01-provisioned-architecture.md](01-provisioned-architecture.md#4-how-data-is-written-and-read).
- **Where the effect shows:** on read. If two joined tables have matching rows on the same slice, the join runs locally. If not, the optimizer redistributes or broadcasts rows across nodes during the query, which costs network and memory.
- **Serverless:** slices aren't exposed there, but distribution styles work and matter the same way.

```mermaid
flowchart LR
  subgraph KEY["KEY on order_id: matching rows on the same slice"]
    O1[fact_orders order_id=1] --- I1[fact_order_items order_id=1]
  end
  subgraph EVEN["EVEN: round-robin"]
    E1[row 1 -> slice 0] --> E2[row 2 -> slice 1] --> E3[row 3 -> slice 2]
  end
  subgraph ALL["ALL: full copy on every node"]
    A1[node 1: dim_region] ~~~ A2[node 2: dim_region]
  end
```

## 2. The four styles

| Style | How rows are placed | Good for | Watch out for |
|---|---|---|---|
| **AUTO** (default) | Redshift picks a style from table size and changes it in the background as the table grows: ALL while small, then KEY (often on the primary key), then EVEN if no column is a good key | Most tables, and teams that don't want to tune by hand | You give up control. Setting any other style explicitly removes the table from automatic optimization |
| **EVEN** | Round-robin across slices, ignoring column values | Tables not joined, or with no clear join key. Staging tables. Very large tables where no key spreads evenly | Joins with other large tables need redistribution |
| **KEY** | Rows with the same value in the DISTKEY column go to the same slice | Large tables joined on the same column, such as fact-to-fact or fact-to-large-dimension | Skew if the column has few distinct values, many NULLs, or one dominant value |
| **ALL** | Full copy of the table on every node | Small, slow-changing dimensions joined to a fact table on a column other than its DISTKEY | Storage × node count. Slower loads, updates and maintenance. Don't use for large or frequently updated tables |

AWS gives two pieces of guidance on ALL. The best-practices page suggests it for dimensions that can't be collocated with the fact table. The distribution-styles page notes that redistributing a small table at query time is cheap, so ALL gives small dimensions little benefit. Test it before you commit.

## 3. Use cases with the repo dataset

| Table | Suggested style | Why |
|---|---|---|
| `fact_order_items` (largest) | KEY on `order_id` | Joined to `fact_orders` on `order_id`. Collocating the two largest tables removes the most expensive redistribution |
| `fact_orders` | KEY on `order_id` | Same reason. A fact table can have only one DISTKEY, so joins on `customer_id` won't be collocated |
| `dim_customer` | AUTO or EVEN. Not KEY on a skewed column | The dataset skews customers on purpose to show a bad DISTKEY. Joins to `fact_orders` on `customer_id` get redistributed. Check the cost in EXPLAIN |
| `dim_product` | AUTO, or ALL if EXPLAIN shows `DS_BCAST_INNER` and the table is small and stable | Joined to `fact_order_items` on `product_id`, which isn't the fact table's DISTKEY |
| `dim_region`, `dim_country`, `dim_date` | ALL or AUTO (AUTO starts these at ALL) | Tiny, rarely updated, joined from many tables |
| `bridge_product_supplier` | KEY on `product_id`, or EVEN | Many-to-many join. Shows redistribution steps in EXPLAIN |
| Staging tables for COPY | EVEN | Load fast and evenly, then transform into the final tables |

## 4. Choosing a DISTKEY

AWS's suggestions, in order:

1. **Collocate the fact table with one dimension** on their common column. Pick the dimension by how often it's joined and the size of the joining rows. Set the DISTKEY on both the dimension's primary key and the fact table's matching foreign key.
2. **Judge size after filtering.** Only the rows used in the join get redistributed, so the filtered size matters, not the table size.
3. **Pick a column with high cardinality in the filtered result.** A date column may spread evenly overall, but queries filtering a narrow date range then hit only a few slices and skew the work.
4. **Use ALL for dimensions you can't collocate**, after weighing the extra storage and load time.

Avoid these as a DISTKEY:
- Low-cardinality columns such as `order_status`, `channel` or `segment`.
- Columns with many NULLs or one dominant value.
- Columns used mostly in WHERE filters rather than joins. Those belong in the sort key.

## 5. Reading the query plan

Run `EXPLAIN <query>` and look at the join labels:

| Label | Meaning | Verdict |
|---|---|---|
| `DS_DIST_NONE` | Joined tables collocated. No redistribution | Good |
| `DS_DIST_ALL_NONE` | Inner table is ALL. No redistribution | Good |
| `DS_DIST_INNER` | Inner table redistributed. Outer is already on the join key | Medium cost. Set the inner table's DISTKEY to the join key, or try ALL |
| `DS_DIST_OUTER` | Outer table redistributed | Medium to high cost |
| `DS_BCAST_INNER` | Full inner table broadcast to all nodes | Bad. Collocate on the join key, or make the inner table ALL |
| `DS_DIST_BOTH` | Both tables redistributed | Bad. Usually they aren't joined on their DISTKEYs |
| `DS_DIST_ALL_INNER` | Inner table sent to one slice because the outer table is ALL | Bad. The join runs serially. Don't use ALL on the outer (larger) table |
| `DS_DIST_ERR` | No distribution style selected | Fix the table definition |

When you compare designs, ignore the first run of a query, because it includes compile time.

## 6. Checking and changing distribution

```sql
-- Current style and skew per table (skew_rows: ratio of rows on the fullest slice to the emptiest)
select "schema", "table", diststyle, size as mb, tbl_rows, skew_rows
from svv_table_info
order by skew_rows desc nulls last;

-- Recommendations from automatic table optimization
select * from svv_alter_table_recommendations;

-- Changes Redshift made automatically
select * from svl_auto_worker_action;
```

```sql
ALTER TABLE fact_orders ALTER DISTSTYLE KEY DISTKEY order_id;
ALTER TABLE dim_region  ALTER DISTSTYLE ALL;
ALTER TABLE stage_orders ALTER DISTSTYLE EVEN;
ALTER TABLE dim_customer ALTER DISTSTYLE AUTO;
-- Change DISTKEY and SORTKEY in one statement
ALTER TABLE fact_orders ALTER DISTKEY order_id, ALTER SORTKEY (order_date_key);
```

Limits when changing distribution:
- **Locking:** ALTER TABLE locks the table for reads and writes until its transaction completes, unless the docs say otherwise for that clause. Run it in a quiet period.
- **Concurrency:** ALTER DISTSTYLE, ALTER DISTKEY, ALTER SORTKEY and VACUUM can't run at the same time on one table. Only one ALTER DISTKEY runs per table at a time.
- **Not supported:** tables with interleaved sort keys, and temporary tables for ALL and EVEN. For those, do a deep copy: create the new table, `INSERT INTO new SELECT * FROM old`, then swap the names.
- **Leaving AUTO:** setting ALL, EVEN or KEY explicitly removes the table from automatic table optimization. `ALTER DISTSTYLE AUTO` puts it back.

## 7. Best practices

1. **Start with AUTO** (and `SORTKEY AUTO`, `ENCODE AUTO`). Override only when EXPLAIN or skew data shows a problem.
2. **Collocate the biggest join.** Put the same DISTKEY on the fact table and the dimension or fact table it joins most, measured after filtering.
3. **Keep small, stable dimensions on ALL or AUTO.** Never use ALL for large or frequently updated tables.
4. **Use EVEN when no column is a good key**, and for staging tables.
5. **Check skew after loads** with `svv_table_info.skew_rows`. A high ratio means one slice does most of the work and the cluster runs at the speed of that slice.
6. **Test with representative data and queries**, including load times. ALL and KEY changes affect load speed.
7. **Keep distribution and sort keys separate.** The DISTKEY is for joins. The sort key is for filters, usually dates.
8. **Re-check after big changes.** Data growth, new query patterns and resizes can all change the best choice. AUTO adjusts on its own, and explicit styles don't.

## Sources

- [Distribution styles](https://docs.aws.amazon.com/redshift/latest/dg/c_choosing_dist_sort.html)
- [Choose the best distribution style](https://docs.aws.amazon.com/redshift/latest/dg/c_best-practices-best-dist-key.html)
- [Evaluating the query plan](https://docs.aws.amazon.com/redshift/latest/dg/c_data_redistribution.html)
- [ALTER TABLE](https://docs.aws.amazon.com/redshift/latest/dg/r_ALTER_TABLE.html)
- [SVV_TABLE_INFO](https://docs.aws.amazon.com/redshift/latest/dg/r_SVV_TABLE_INFO.html)
- [SVV_ALTER_TABLE_RECOMMENDATIONS](https://docs.aws.amazon.com/redshift/latest/dg/r_SVV_ALTER_TABLE_RECOMMENDATIONS.html)

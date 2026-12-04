# Sort keys: why they matter, the three types, best practices and anti-patterns

A sort key is the column, or columns, that Redshift keeps a table's rows ordered by inside each slice. Because rows are in order, the min/max value stored for every 1 MB block becomes a precise label, and a query's `WHERE` filter can skip blocks that can't match. Distribution style decides **which slice** a row lives on (see [06-distribution-styles.md](06-distribution-styles.md)). The sort key decides **the order of rows inside** that slice. Use `SORTKEY AUTO` unless testing shows a specific key is better.

## 1. Why a sort key is needed

Redshift stores each column in 1 MB blocks and records the **min and max value of every block** (a zone map). A scan first checks each block's min/max against the filter and reads only blocks that might match.

`fact_orders` with one year of orders across 4 blocks of `order_date_key`:

**No sort key**, rows in arrival order (late-arriving and backfilled data mixed in):
```
Block 1: min 20260103  max 20261229
Block 2: min 20260101  max 20261231
Block 3: min 20260105  max 20261230
Block 4: min 20260102  max 20261228
```
`WHERE order_date_key BETWEEN 20260601 AND 20260630` overlaps every block, so Redshift reads **4 of 4** blocks.

**`SORTKEY (order_date_key)`**:
```
Block 1: 20260101–20260331   Block 2: 20260401–20260630
Block 3: 20260701–20260930   Block 4: 20261001–20261231
```
The same filter matches only block 2, so Redshift reads **1 of 4**. AWS's example: on 5 years of data sorted by date, a one-month filter can skip up to 98% of blocks.

## 2. Benefits

| Benefit | How it works | Condition |
| --- | --- | --- |
| **Less I/O** | Zone maps skip blocks outside the filter range | The filter compares the sort key column directly (section 8) |
| **Faster queries, lower compute cost** | Fewer blocks read means shorter scans. That's fewer RPU-seconds on Serverless and more queries per node-hour on provisioned | Same as above |
| **Merge joins** | The fastest join. Redshift reads two sorted tables in order | The join column is both the DISTKEY and the sort key on both tables, and less than 20% of rows are unsorted |
| **Cheaper loads for time-series data** | Rows that arrive in key order (by time) append already sorted, so little sorting or vacuuming is needed | Compound or AUTO key on the arrival-time column |
| **Better compression of other columns** | Sorted data often groups similar values, so encodings such as AZ64 or ZSTD compress better | Depends on the data |

## 3. Types supported

| Type | Syntax | What it does |
| --- | --- | --- |
| **AUTO** (default when you specify nothing) | `SORTKEY AUTO` or no clause | Starts with no sort key. Redshift watches the workload and adds or changes the key in the background. It can also use a **multidimensional data layout**, which groups the rows that match repeated filters |
| **COMPOUND** (default when you list columns) | `[COMPOUND] SORTKEY (c1, c2, …)` | Sorts by c1, then c2 within c1, and so on, like a phone book. Up to **400** columns |
| **INTERLEAVED** | `INTERLEAVED SORTKEY (c1, c2, …)` | Gives equal weight to every column, so filters on any subset can skip blocks. Up to **8** columns |
| **None** | `ALTER SORTKEY NONE` | No ordering. Zone maps still exist, but they skip blocks only by chance |

### Quick comparison

| | AUTO | COMPOUND | INTERLEAVED |
| --- | --- | --- | --- |
| Filters on the leading column | Good | **Best** | Good |
| Filters on later columns only | Good if they repeat in the workload | **Weak** | Good |
| Date, timestamp or identity column in the key | Handled | **Ideal** as the leading column | **Never** (section 5) |
| Load speed | Normal | Fast | Slower |
| Maintenance | Automatic | Automatic sort, `VACUUM`, `RECLUSTER` | `VACUUM REINDEX` (slow). `RECLUSTER` not supported |
| Concurrency scaling | Yes | Yes | **No**. Queries on these tables can't use it |
| Merge join | Possible | Possible | No |
| `ALTER DISTKEY`, `ALTER DISTSTYLE`, `ALTER COLUMN ENCODE` | Supported | Supported | **Not supported** |
| Moving from provisioned to Serverless | Unchanged | Unchanged | Converted to compound if the table also has `DISTSTYLE KEY` |
| Recommendation | **Start here** | When you know the main filter | Rarely |

## 4. Examples for each type

### 4.1 AUTO: most tables, or when you're unsure

```sql
CREATE TABLE dim_customer (
  customer_id int, customer_name varchar(40), email varchar(80), phone varchar(20),
  country_id int, segment varchar(12), signup_date date, credit_limit decimal(12,2)
);                                         -- no SORTKEY clause, so AUTO

-- What Redshift chose, and what it changed in the background
SELECT "table", sortkey1, sortkey_num FROM svv_table_info WHERE "table" = 'dim_customer';
SELECT table_id, type, status, recorded_time FROM svl_auto_worker_action ORDER BY recorded_time DESC LIMIT 20;
```
- **Pros:** no design effort, adapts when query patterns change, and the multidimensional layout can serve several repeated filters.
- **Cons:** needs a real workload before it helps, so a new table starts unoptimized. Choices are less predictable. Setting any key yourself ends automatic optimization for that table.
- **Use it for:** dimensions, new tables, and any table whose query patterns you don't know yet.

To check whether a query used the multidimensional layout, look for `step_attribute = 'multi-dimensional'` in `SYS_QUERY_DETAIL`.

### 4.2 COMPOUND: time-series fact tables

```sql
CREATE TABLE fact_orders (
  order_id bigint, customer_id int, employee_id int, order_date_key int,
  ship_country_id int, order_status varchar(1), channel varchar(10),
  item_count int, total_amount decimal(14,2)
)
DISTKEY (order_id)
COMPOUND SORTKEY (order_date_key, channel);
```

| Query filter | Block skipping |
| --- | --- |
| `order_date_key BETWEEN 20261101 AND 20261130` | **Most.** Leading column |
| `order_date_key = 20261115 AND channel = 'web'` | **Even more.** Both columns, in key order |
| `channel = 'web'` only | **Almost none.** Second column alone, like looking up a first name in a phone book |

- **Pros:** cheap to load and maintain, appends stay sorted, works with concurrency scaling, and enables merge joins.
- **Cons:** only helps filters that include the leading columns. Each extra column helps less.
- **Use it for:** fact and event tables filtered by date or time, tables loaded continuously, and the tables in a merge join.

**Merge-join variant.** `fact_orders` and `fact_order_items` both use `DISTKEY (order_id)`. If both also use `SORTKEY (order_id)`, their join can be a merge join. The cost is that date filters lose block skipping. Choose based on which matters more for your workload: the join or the date filter. Check with `EXPLAIN` (`XN Merge Join` vs `XN Hash Join`).

### 4.3 INTERLEAVED: large, static tables filtered by many columns

```sql
CREATE TABLE dim_product_attr (
  product_id int, category varchar(20), brand varchar(20), color varchar(12), size varchar(6), ...
)
INTERLEAVED SORTKEY (category, brand, color);     -- stable values, no dates
```

| Query filter | Block skipping |
| --- | --- |
| `category = 'shoes'` | Some |
| `brand = 'acme'` | Some, even though brand isn't the leading column |
| `category = 'shoes' AND color = 'red'` | More. The benefit grows with the number of key columns filtered |

- **Pros:** filters on any key column, or any combination, can skip blocks. On a single column of strings with long shared prefixes (URLs), it can tell values apart better than compound.
- **Cons:**
  - Slower loads, and it needs `VACUUM REINDEX`, which takes longer than `VACUUM FULL` and can modify every block.
  - It degrades faster as rows are added.
  - Queries on these tables can't use concurrency scaling.
  - Many `ALTER` operations aren't supported.
- **Use it for:** large tables (many 1 MB blocks per slice) that rarely change and are queried by different, very selective filters. Test AUTO first, because its multidimensional layout targets the same need without `REINDEX`.

## 5. Why interleaved keys break with dates, timestamps and IDs

At the first load (or the last `VACUUM REINDEX`), Redshift analyzes each key column's values and uses that spread to interleave the columns. The ranges it plans for stay **fixed** until the next reindex. This is a simplified model, because AWS doesn't publish the exact algorithm.

**First load, January to April.** The date column is split into ranges that fit that data:
```
          Jan   Feb   Mar   Apr+        ← the last range has no upper limit
ASIA     [ 1 ] [ 2 ] [ 3 ] [ 4 ]
EU       [ 5 ] [ 6 ] [ 7 ] [ 8 ]
US       [ 9 ] [10 ] [11 ] [12 ]
LATAM    [13 ] [14 ] [15 ] [16 ]
```
A filter on Feb reads about 4 of 16 groups, and a filter on ASIA plus Feb reads 1 of 16.

**May to December loaded later.** Every new date is past the April boundary, so all of them land in the last range:
```
          Jan   Feb   Mar   Apr…Dec (9 months)
ASIA     [ 1 ] [ 2 ] [ 3 ] [ 4 ██████████ ]
...
```
A filter on Aug 15 now reads the whole "Apr…Dec" range, about 75% of the table, to find one day. That column is **skewed**: one range holds most of the rows. `VACUUM REINDEX` rebuilds the ranges, but next month the same thing happens again.

`region` doesn't have this problem, because new rows carry the same values (ASIA, EU…) and keep spreading across the existing ranges. With `COMPOUND SORTKEY (order_date_key)`, new dates simply append at the end in order.

```sql
SELECT tbl, col, interleaved_skew, last_reindex FROM svv_interleaved_columns;
-- 1.0 = balanced. Rising values mean the layout has drifted and REINDEX is due.
```

## 6. Compression and sort keys

| Rule | Why |
| --- | --- |
| Keep `ENCODE AUTO` (the default) on most tables | Redshift picks encodings and deliberately keeps sort key columns from being compressed much more than the other columns |
| If you set encodings yourself, use **RAW** for sort key columns | AWS recommends it. `ALTER SORTKEY` switches key columns to RAW unless you've set encodings, and `ANALYZE COMPRESSION` skips sort key columns |
| Date or timestamp sort key with many wide `VARCHAR` columns | AWS specifically suggests leaving the sort key uncompressed |

**Why RAW.** Redshift finds the matching rows using the sort key column's blocks, then reads the same row range from the other columns. If the key column is compressed 20x and `customer_name` only 2x, one key block covers the same rows as about 10 `customer_name` blocks. A filter matching part of that one key block still forces reading all 10. With RAW, key blocks cover fewer rows, so the row range is tighter and fewer blocks of the other columns are read. The extra storage is usually small, because one date or ID column is small next to wide text columns.

```sql
-- Blocks per column: a sort key column with far fewer blocks than the columns read with it suggests over-compression
SELECT a.attname, COUNT(*) AS blocks
FROM stv_blocklist b
JOIN stv_tbl_perm p ON b.tbl = p.id AND b.slice = p.slice
JOIN pg_attribute a ON a.attrelid = p.id AND a.attnum - 1 = b.col
WHERE p.name = 'fact_orders'
GROUP BY a.attname ORDER BY blocks;
```

## 7. Configure, check and change

### 7.1 Check

```sql
SELECT "table", sortkey1, sortkey_num, unsorted, vacuum_sort_benefit, size AS mb
FROM svv_table_info WHERE "table" IN ('fact_orders', 'fact_order_items', 'dim_customer');

SELECT "column", type, encoding, sortkey FROM pg_table_def WHERE tablename = 'fact_orders';

-- Advisor recommendations
SELECT * FROM svv_alter_table_recommendations WHERE type = 'sortkey';
```
- `pg_table_def.sortkey`: the column's position in the key. In an interleaved key, positions alternate between positive and negative (-1, 2, -3…). `pg_table_def` only lists tables in your `search_path`.
- `vacuum_sort_benefit`: the estimated query improvement if the table were fully sorted. It matters more than `unsorted`.

### 7.2 Change

```sql
ALTER TABLE fact_orders ALTER COMPOUND SORTKEY (order_date_key, channel);  -- Redshift reorders the data
ALTER TABLE fact_orders ALTER SORTKEY AUTO;   -- keeps the current key, then lets Redshift manage it
ALTER TABLE fact_orders ALTER SORTKEY NONE;   -- removes the sort key
-- Combine with a distribution change in one rewrite:
ALTER TABLE fact_orders ALTER SORTKEY (order_date_key), ALTER DISTKEY order_id;
```

| Change | Allowed | How |
| --- | --- | --- |
| Compound → other compound columns | Yes | `ALTER [COMPOUND] SORTKEY (...)` |
| Any → AUTO | Yes | `ALTER SORTKEY AUTO` |
| Any → none | Yes | `ALTER SORTKEY NONE` |
| Interleaved → compound or none | Yes | `ALTER [COMPOUND] SORTKEY` or `ALTER SORTKEY NONE` |
| **Compound or none → interleaved** | **No** | Deep copy: `CREATE TABLE new (...) INTERLEAVED SORTKEY (...)`, `INSERT INTO new SELECT * FROM old`, then swap the names |

Before you run `ALTER ... SORTKEY`:
- **It rewrites the table.** Run it in a quiet window. `ALTER TABLE` locks the table for reads and writes until its transaction ends, unless the docs say otherwise for that clause.
- **It can't run alongside `VACUUM`, `ALTER DISTKEY` or `ALTER DISTSTYLE`** on the same table.
- **The new key columns may switch to RAW encoding,** so the table can grow.
- **Temporary tables aren't supported.**
- **An explicit key ends AUTO.** If the table used AUTO, setting a key yourself stops automatic optimization for it.

## 8. Performance and cost

| Area | Effect |
| --- | --- |
| Query time and compute | The main lever. Block skipping cuts scan I/O, which means fewer RPU-seconds or more work per node-hour |
| RMS storage | RAW key columns add a little. Better compression of other columns in sorted data can offset it |
| Loads | Compound and AUTO are low. Interleaved is higher |
| Background sorting | Automatic table sort uses cluster resources when load allows. On Serverless, `--extra-compute-for-automatic-optimization` lets this work use extra RPU, which is billed |
| Manual maintenance | `VACUUM SORT` and `RECLUSTER` are moderate. `VACUUM REINDEX` on interleaved tables is the most expensive |
| `ALTER SORTKEY` | One-time rewrite of the table, which costs compute and temporary space |
| Concurrency scaling | Queries on interleaved tables queue on the main cluster instead of scaling out |

## 9. Best practices

1. **Start with `SORTKEY AUTO`.** Override it only when `EXPLAIN` and the runtime views show a better key.
2. **Lead with the column most queries filter on,** usually a date or timestamp for facts and events.
3. **Keep compound keys short:** 1 to 3 columns. The limit is 400, but later columns add little.
4. **Write filters that compare the column directly.** `WHERE order_date_key >= 20260101` skips blocks. `WHERE date_part(year, full_date) = 2026` and `WHERE cast(order_date_key AS varchar) LIKE '2026%'` may not.
5. **Load data in sort-key order** (by time) so new rows append sorted and little vacuuming is needed.
6. **Leave sort key columns RAW,** or keep `ENCODE AUTO`, so they're never compressed far beyond the other columns.
7. **Consider a merge join** for two large tables joined on the same column. Use that column as both DISTKEY and sort key on both tables, and keep them under 20% unsorted.
8. **Vacuum based on numbers, not on a schedule:** high `vacuum_sort_benefit`, rising `unsorted`, or after a large out-of-order load. Use `VACUUM SORT ONLY` or, for large append-heavy tables queried on recent data, `VACUUM RECLUSTER`.
9. **Check plans and runtime.** `EXPLAIN` shows estimates only. Use `SYS_QUERY_DETAIL` or `STL_SCAN` (`rows_pre_filter` vs `rows`) to see how many rows were actually read.

## 10. Anti-patterns

| Anti-pattern | Why it hurts | Instead |
| --- | --- | --- |
| Date, timestamp or identity column in an **interleaved** key | New values pile into the last range, the layout skews, and `REINDEX` never stays fixed | Compound with the date leading, or AUTO |
| Wrapping the sort key column in a function in `WHERE` | Can prevent zone-map block skipping | Compare the raw column against literal ranges |
| Long compound keys "just in case" | Later columns help little. RAW encoding on each adds storage. Loads do more work | 1 to 3 columns, chosen from real query filters |
| A low-cardinality column leading a compound key (`order_status`, `channel`), when most filters are by date | Date filters on the second column barely skip | Put the date first. Let the low-cardinality column follow, or leave it out |
| Heavy compression on the sort key column (RUNLENGTH, high-ratio ZSTD) | One key block covers too many rows, so more blocks of the other columns are read | RAW, or `ENCODE AUTO` |
| Interleaved keys on tables with frequent inserts, updates or deletes | Slow loads, constant `REINDEX`, faster decline | Compound or AUTO |
| Interleaved tables in a workload that relies on concurrency scaling | Those queries can't scale out, so they queue during peaks | Convert with `ALTER SORTKEY AUTO` or `ALTER COMPOUND SORTKEY` |
| Many small, out-of-order inserts or updates on a sorted table | The unsorted region grows and zone maps blur | Batch through staging. Load in key order. Use `MERGE` |
| `ALTER SORTKEY` during business hours on a large table | A full rewrite that blocks writes | A quiet window, or deep copy and swap |
| Setting a key by hand on a table that was AUTO, without measuring | Turns off automatic optimization with no proof it helps | Compare before and after with runtime views, or keep AUTO |
| Confusing sort key with distribution style | Choosing the right column for the wrong job | DISTKEY for joins and `GROUP BY` placement. Sort key for `WHERE` filtering |

## Sources

- [Sort keys](https://docs.aws.amazon.com/redshift/latest/dg/t_Sorting_data.html), [Compound sort key](https://docs.aws.amazon.com/redshift/latest/dg/t_Sorting_data-compound.html), [Interleaved sort key](https://docs.aws.amazon.com/redshift/latest/dg/t_Sorting_data-interleaved.html), [Multidimensional data layout sorting](https://docs.aws.amazon.com/redshift/latest/dg/t_Sorting_mutidimensional-sort-key.html)
- [Choose the best sort key](https://docs.aws.amazon.com/redshift/latest/dg/c_best-practices-sort-key.html)
- [CREATE TABLE: SORTKEY options and limits](https://docs.aws.amazon.com/redshift/latest/dg/r_CREATE_TABLE_NEW.html), [ALTER TABLE: ALTER SORTKEY](https://docs.aws.amazon.com/redshift/latest/dg/r_ALTER_TABLE.html)
- [Query plan: merge join conditions](https://docs.aws.amazon.com/redshift/latest/dg/c-the-query-plan.html)
- [Let COPY choose compression encodings](https://docs.aws.amazon.com/redshift/latest/dg/c_best-practices-use-auto-compression.html), [ANALYZE COMPRESSION](https://docs.aws.amazon.com/redshift/latest/dg/r_ANALYZE_COMPRESSION.html)
- [Vacuuming tables](https://docs.aws.amazon.com/redshift/latest/dg/t_Reclaiming_storage_space202.html), [VACUUM](https://docs.aws.amazon.com/redshift/latest/dg/r_VACUUM_command.html)
- [Concurrency scaling limitations](https://docs.aws.amazon.com/redshift/latest/dg/concurrency-scaling.html)
- [SVV_TABLE_INFO](https://docs.aws.amazon.com/redshift/latest/dg/r_SVV_TABLE_INFO.html), [SVV_INTERLEAVED_COLUMNS](https://docs.aws.amazon.com/redshift/latest/dg/r_SVV_INTERLEAVED_COLUMNS.html), [SVV_ALTER_TABLE_RECOMMENDATIONS](https://docs.aws.amazon.com/redshift/latest/dg/r_SVV_ALTER_TABLE_RECOMMENDATIONS.html)

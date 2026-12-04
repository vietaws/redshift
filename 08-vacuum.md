# Vacuum

Vacuum Delete: When you perform delete on a table, the rows are marked for deletion(soft deletion), but are not removed. When you perform an update, the existing rows are marked for deletion(soft deletion) and updated rows are inserted as new rows. Amazon Redshift automatically runs a VACUUM DELETE operation in the background to reclaim disk space occupied by rows that were marked for deletion by UPDATE and DELETE operations, and compacts the table to free up the consumed space. To minimize impact to your system performance, automatic VACUUM DELETE runs during periods when workloads are light.

If you need to reclaim diskspace immediately after a large delete operation, for example after a large data load, then you can still manually run the VACUUM DELETE command. Lets see how VACUUM DELETE reclaims table space after delete operation.

First, capture tbl_rows(Total number of rows in the table. This value includes rows marked for deletion, but not yet vacuumed) and estimated_visible_rows(The estimated visible rows in the table. This value does not include rows marked for deletion) for the ORDERS table. Copy the following command and run it.

```sql
select "table", size, tbl_rows, estimated_visible_rows
from SVV_TABLE_INFO
where "table" = 'orders';

-- output: size=6100; tbl_rows=76000000; estimated_visible_rows=76000000
```

Next, delete rows from the ORDERS table. Copy the following command and run it.

```sql
delete orders where o_orderdate between '1997-01-01' and '1998-01-01';
```

Next, capture the tbl_rows and estimated_visible_rows for ORDERS table after the deletion.

Copy the following command and run it. Notice that the tbl_rows value hasn't changed, after deletion. This is because rows are marked for soft deletion, but VACUUM DELETE is not yet run to reclaim space.

```sql
select "table", size, tbl_rows, estimated_visible_rows
from SVV_TABLE_INFO
where "table" = 'orders';

-- output: size=5972; tbl_rows=76000000; estimated_visible_rows=64436860
```

Now, run the VACUUM DELETE command. Copy the following command and run it.

```sql
vacuum delete only orders;

select "table", size, tbl_rows, estimated_visible_rows
from SVV_TABLE_INFO
where "table" = 'orders';

-- output: size=5248; tbl_rows=64436859; estimated_visible_rows=64436860
```

# When VACUUM is not happen

Deleted rows hurt query performance as well as storage. A DELETE only marks rows as deleted, so they stay in the same blocks as live rows. Every scan still reads them and then filters them out. AWS calls these `"ghost rows"`.

Effect: Scan I/O (Blocks holding deleted rows are still read from SSD, or fetched from RMS on a cache miss), CPU, Storage cost (The blocks stay in RMS and are billed until vacuum reclaims them)

Deleting 1% of a table makes little difference. Deleting 30 to 50%, or running many UPDATEs, makes scans noticeably slower until vacuum runs. In Redshift an UPDATE is a delete plus an insert, so it leaves ghost rows and adds unsorted rows.

# Best practices - Redshift

 Let automatic vacuum handle routine cleanup, design your loads so little vacuuming is needed, and run VACUUM yourself only on specific tables after large deletes or loads, when the monitoring numbers below show it would help. Redshift's VACUUM behaves very differently from PostgreSQL's: plain VACUUM means VACUUM FULL, which re-sorts the table and reclaims space.

 ## 1 - Rely on automatic vacuum first

- **Automatic VACUUM DELETE** - Reclaims space from deleted rows: Based on deleted-row counts, during low load. It pauses under high load or when DDL needs an exclusive lock.
- **Automatic table sort** - Sorts the parts of a table that queries actually scan: Depending on system load and scan patterns 

Both run on provisioned clusters and on Serverless. Run a manual vacuum only when the numbers show the automatic tasks are falling behind.

## 2 - Design tables and loads to avoid vacuum

- Load data in sort-key order, for example a timestamp sort key with data arriving in time order.  New rows land already sorted, so no re-sort is needed 
-  Use time-series tables (one table per month, behind a UNION ALL view) and remove old data with DROP TABLE or TRUNCATE. No ghost rows at all 
- Use TRUNCATE instead of DELETE without a filter. Removes everything instantly and needs no vacuum. It commits immediately and can't be rolled back.
- Avoid many small UPDATEs and DELETEs. Stage changes and apply them in batches, or use MERGE. Each update is a delete plus an insert, which creates ghost rows and unsorted rows
- Do a deep copy when a table is badly unsorted or has many deleted rows (CREATE TABLE ... AS, or INSERT INTO new SELECT, then swap the tables). It is often faster than a long VACUUM FULL on a very unsorted table
- Use AUTO or compound sort keys. Avoid interleaved sort keys. Interleaved keys need VACUUM REINDEX, which is slow

## 3 - Using Vacuum Mode

- VACUUM FULL (default): Sorts is YES, Reclaim space is YES. After large mixed loads and deletes
- VACCUM DELETE ONLY: Sort is NO, Reclaim space is YES.  After a large delete, when sort order doesn't matter
- VACUUM SORT ONLY: Sort is YES, Reclaim space is NO. After large out-of-order loads. Disk space isn't a concern
- VACUUM RECLUSTER: Only the unsorted part, Reclaim space is partialy. Large tables with constant loading, where queries read recent data. Not for DISTSTYLE ALL or interleaved tables

# Vacuum SORT

When you define SORT KEYS  on your tables, Amazon Redshift automatically sorts data in the background to maintain table data in the order of its sort key. Having sort keys on frequently filtered columns makes block level pruning, which is already efficient in Amazon Redshift, more efficient.

Amazon Redshift keeps track of your scan queries to determine which sections of the table will benefit from sorting and it automatically runs VACUUM SORT to maintain sort key order. To minimize impact to your system performance, automatic VACUUM SORT runs during periods when workloads are light.

COPY command automatically sorts and loads the data in sort key order. As a result, if you are loading an empty table using COPY command, the data is already in sort key order. If you are loading a non-empty table using COPY command, you can optimize the loads by loading data in incremental sort key order because VACUUM SORT will not be needed when your load is already in sort key order

For example, orderdate is the sort key on orders table. If you always load data into orders table where orderdate is the current date, since current date is forward incrementing, data will always be loaded in incremental sortkey(orderdate) order. Hence, in that case VACUUM SORT will not be needed for orders table.

If you need to run VACUUM SORT, you can still manually run it as shown below. Copy the following command and run it.

```sql
vacuum sort only orders;
```

# Vacuum recluster

Use VACUUM recluster whenever possible for manual VACUUM operations. This is especially important for large objects with frequent ingestion and queries that access only the most recent data. Vacuum recluster only sorts the portions of the table that are unsorted and hence runs faster. Portions of the table that are already sorted are left intact. This command doesn't merge the newly sorted data with the sorted region. It also doesn't reclaim all space that is marked for deletion. In order to run vacuum recluster on orders, copy the following command and run it.

```sql
vacuum recluster orders;
```

# Vacuum boost

Boost runs the VACUUM command with additional compute resources, as they're available. With the BOOST option, VACUUM operates in one window and blocks concurrent deletes and updates for the duration of the VACUUM operation. Note that running vacuum with the BOOST option contends for system resources, which might affect performance of other queries. As a result, it is recommended to run the VACUUM BOOST when the load on the system is light, such as during maintenance operations. In order to run vacuum recluster on orders table in boost mode, copy the following command and run it.

```sql
vacuum recluster orders boost;
```

# Chapter 236 - Organize Large Tables with Partitions

| [Previous: Chapter 235 - Build a Replication and Failover Plan](./235-build-a-replication-and-failover-plan.md) | [All chapters](./) | [Next: Chapter 237 - Harden MySQL Accounts and Connections](./237-harden-mysql-accounts-and-connections.md) |

**Course section:** Database design and operations  
**Prerequisites:** CREATE TABLE, indexes, date ranges, EXPLAIN, and backups  
**Core idea:** Partitioning divides a table's rows into smaller physical segments while keeping one logical table name. It can help with data lifecycle management and certain queries, but it adds design constraints and is not a universal performance switch.

## 1. Horizontal partitioning

Partitioning is horizontal: different rows are placed in different partitions according to a partitioning rule. A query still refers to one table:

~~~sql
SELECT sale_id, sale_date, total
FROM sales
WHERE sale_date >= '2026-01-01'
  AND sale_date <  '2026-02-01';
~~~

The optimizer may access only relevant partitions when it can determine that other partitions cannot contain matching rows. This is called **partition pruning**. If a query does not filter on the partitioning expression, it may need to inspect many or all partitions.

## 2. Choose a partitioning strategy

- **RANGE / RANGE COLUMNS:** Divide rows by ordered ranges, often dates or numeric identifiers. Useful when old ranges can be archived or removed as a unit.
- **LIST / LIST COLUMNS:** Assign rows to explicit categories, such as region codes.
- **HASH:** Spread integer-expression values across a fixed number of partitions.
- **KEY:** Let MySQL hash one or more columns to distribute rows.

Start by asking what operational problem partitioning solves. A regular index may be simpler and faster for selective lookups. Partitioning is especially useful for lifecycle operations on very large time-based data, but it does not guarantee faster queries.

## 3. Partition a date-based table by month

`RANGE COLUMNS` accepts date values directly. This example creates a rolling set of monthly partitions and a catch-all partition:

~~~sql
CREATE TABLE sales_archive (
  sale_id BIGINT NOT NULL AUTO_INCREMENT,
  sale_date DATE NOT NULL,
  customer_id BIGINT NOT NULL,
  total DECIMAL(10,2) NOT NULL,
  PRIMARY KEY (sale_id, sale_date),
  KEY ix_sales_customer_date (customer_id, sale_date)
)
PARTITION BY RANGE COLUMNS (sale_date) (
  PARTITION p_before_2026 VALUES LESS THAN ('2026-01-01'),
  PARTITION p_2026_q1 VALUES LESS THAN ('2026-04-01'),
  PARTITION p_2026_q2 VALUES LESS THAN ('2026-07-01'),
  PARTITION p_2026_q3 VALUES LESS THAN ('2026-10-01'),
  PARTITION p_2026_q4 VALUES LESS THAN ('2027-01-01'),
  PARTITION p_future VALUES LESS THAN (MAXVALUE)
);
~~~

The range boundary is exclusive. A row dated `2026-04-01` belongs in the partition whose upper bound is after that date, not in the partition ending at `2026-04-01`.

### Important unique-key rule

Every unique key on a partitioned table must include all columns used in the partitioning expression. Here the partitioning column is `sale_date`, so the primary key includes both `sale_id` and `sale_date`. This affects how you design identifiers and constraints.

## 4. Partition rows by category

Use LIST partitioning when the set of categories is known and manageable:

~~~sql
CREATE TABLE regional_orders (
  region_code CHAR(2) NOT NULL,
  order_id BIGINT NOT NULL,
  order_total DECIMAL(10,2) NOT NULL,
  PRIMARY KEY (region_code, order_id)
)
PARTITION BY LIST COLUMNS (region_code) (
  PARTITION p_north VALUES IN ('NR', 'NE'),
  PARTITION p_south VALUES IN ('SR', 'SE'),
  PARTITION p_west VALUES IN ('WR', 'WE')
);
~~~

An insert with an unlisted region fails unless you have a suitable partition for it. Plan how new categories are added, and validate category values in the application or with constraints where supported.

## 5. Use HASH or KEY to distribute rows

HASH partitioning computes a partition from an integer expression:

~~~sql
CREATE TABLE event_lookup (
  event_id BIGINT NOT NULL,
  account_id BIGINT NOT NULL,
  occurred_at DATETIME NOT NULL,
  PRIMARY KEY (event_id)
)
PARTITION BY HASH (event_id)
PARTITIONS 8;
~~~

KEY partitioning delegates the hash method to MySQL:

~~~sql
CREATE TABLE user_lookup (
  user_id BIGINT NOT NULL,
  username VARCHAR(100) NOT NULL,
  PRIMARY KEY (user_id)
)
PARTITION BY KEY (user_id)
PARTITIONS 8;
~~~

Hash-style partitioning spreads records but is usually less helpful for dropping a historical time range. Changing the number or design of partitions can require substantial data movement.

## 6. Verify partition layout

Inspect partition metadata:

~~~sql
SELECT
  partition_name,
  partition_method,
  partition_expression,
  partition_description,
  table_rows
FROM information_schema.partitions
WHERE table_schema = 'analytics'
  AND table_name = 'sales_archive'
ORDER BY partition_ordinal_position;
~~~

Partition row counts for InnoDB are estimates. Use this query to review the intended partition map, not as an exact accounting report.

You can also ask for a table definition:

~~~sql
SHOW CREATE TABLE analytics.sales_archive;
~~~

## 7. Query with pruning in mind

Filter directly on the partition column with ranges that line up with the data:

~~~sql
SELECT COUNT(*)
FROM sales_archive
WHERE sale_date >= '2026-04-01'
  AND sale_date < '2026-07-01';
~~~

Wrapping the partition column in an expression can make pruning harder for some plans:

~~~sql
-- Prefer the direct range predicate above for a date interval.
SELECT COUNT(*)
FROM sales_archive
WHERE YEAR(sale_date) = 2026;
~~~

Use `EXPLAIN` with realistic predicates to inspect the plan. Do not assume a query is pruned just because the table is partitioned. Also keep useful indexes: partitioning does not replace indexing.

## 8. Add and reorganize future partitions

If a catch-all `MAXVALUE` partition exists, split it when adding a new bounded range:

~~~sql
ALTER TABLE sales_archive
REORGANIZE PARTITION p_future INTO (
  PARTITION p_2027_q1 VALUES LESS THAN ('2027-04-01'),
  PARTITION p_future VALUES LESS THAN (MAXVALUE)
);
~~~

Partition changes can take time and use significant I/O depending on the operation, server version, table size, and storage. Test on a representative copy and plan maintenance capacity.

## 9. Archive or remove old ranges

Dropping an old partition can remove a whole time range efficiently:

~~~sql
ALTER TABLE sales_archive DROP PARTITION p_before_2026;
~~~

This is destructive. Before removal, verify the partition contents, backup or export required records, confirm retention rules, and rehearse the operation. If you need to keep the data, exchange or copy it using a tested archival process instead of dropping it.

## 10. Know the design constraints

- In MySQL 8.4, user-defined partitioning is horizontal; it does not split columns vertically.
- InnoDB user-partitioned tables have foreign-key limitations. They cannot define or participate in foreign-key relationships in the ordinary way.
- Every unique key must include every partitioning column/expression column.
- Not every expression or data type is valid for every partitioning method.
- All partitions of one table use the same storage engine.
- Many partitions increase metadata and operational complexity; use a reasonable count.
- Partitioning is not sharding: one MySQL server still manages the table and its partitions.
- Partitioning does not automatically improve every query and should be justified with a measured workload.

## Common mistakes

- Creating partitions without a data lifecycle or pruning requirement.
- Writing queries that filter only on a different column and expect date partition pruning.
- Forgetting to create next month's or next year's partition, then seeing inserts route to a catch-all partition.
- Using `MAXVALUE` but never monitoring how much data accumulates there.
- Attempting to keep a unique key that omits the partition column.
- Expecting an InnoDB partitioned table to support foreign keys normally.
- Dropping a partition without verifying its range and taking an appropriate backup.

## Quick questions with answers

1. **Does partitioning create multiple logical tables?** No. Applications query one logical table; MySQL manages its partitions.
2. **What is partition pruning?** Skipping partitions that cannot contain rows matching a query predicate.
3. **Can partitioning replace indexes?** No. Appropriate indexes are still important inside the partitioned design.
4. **What must every unique key include?** All columns used by the partitioning expression.
5. **Is dropping a partition reversible?** Not without a backup or other retained copy; it removes that partition's rows.

## Exercises with solved answers

### Exercise 1: pick a partition type

A telemetry table is retained for 18 months, and data older than that is deleted by month. Which partition style is a reasonable candidate?

**Solution:** `RANGE COLUMNS` on a date or datetime column, because it maps time intervals to manageable partitions. Test whether the operational benefits justify the constraints.

### Exercise 2: fix the unique key

A table partitions by `RANGE COLUMNS (created_on)`, but declares `PRIMARY KEY (id)`. What is the issue?

**Solution:** The unique key omits the partition column. A valid key must include `created_on`, for example `PRIMARY KEY (id, created_on)`, after considering how that changes application-level uniqueness.

### Exercise 3: write a pruning-friendly filter

Return July 2026 rows from a table partitioned by `event_date`.

**Solution:**

~~~sql
SELECT *
FROM events
WHERE event_date >= '2026-07-01'
  AND event_date < '2026-08-01';
~~~

### Exercise 4: decide whether partitioning helps

A small `countries` table has 200 rows and is queried by its primary key. Should you partition it by country code?

**Solution:** Usually no. A primary-key index is simple and likely sufficient; partitioning would add complexity without a clear lifecycle or measured performance need.

## Coding challenge: create and inspect a monthly event table

Create a table that stores events by date, includes a usable primary key, has partitions for 2026 and a future catch-all, then write a metadata query to list its partitions.

**Solved solution:**

~~~sql
CREATE TABLE events_by_day (
  event_id BIGINT NOT NULL AUTO_INCREMENT,
  event_date DATE NOT NULL,
  payload JSON NOT NULL,
  PRIMARY KEY (event_id, event_date)
)
PARTITION BY RANGE COLUMNS (event_date) (
  PARTITION p_before_2026 VALUES LESS THAN ('2026-01-01'),
  PARTITION p_2026 VALUES LESS THAN ('2027-01-01'),
  PARTITION p_future VALUES LESS THAN (MAXVALUE)
);

SELECT partition_name, partition_description
FROM information_schema.partitions
WHERE table_schema = DATABASE()
  AND table_name = 'events_by_day'
ORDER BY partition_ordinal_position;
~~~

Review unique-key requirements, foreign-key limitations, and operational cost for the intended MySQL version before adapting this pattern.

## Key takeaways

- Partitioning organizes rows according to a rule; it can help lifecycle operations and queries that enable pruning.
- RANGE and LIST are explicit; HASH and KEY distribute rows.
- Indexes still matter, and partitioning is not an automatic speedup or a substitute for sharding.
- Design unique keys and relationships around partitioning constraints before creating the table.
- Test partition maintenance and destructive archival steps with realistic data and backups.

| [Previous: Chapter 235 - Build a Replication and Failover Plan](./235-build-a-replication-and-failover-plan.md) | [All chapters](./) | [Next: Chapter 237 - Harden MySQL Accounts and Connections](./237-harden-mysql-accounts-and-connections.md) |
## References

- [Partitioning](https://dev.mysql.com/doc/refman/8.4/en/partitioning.html)

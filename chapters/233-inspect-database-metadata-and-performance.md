# Chapter 233 - Inspect Database Metadata and Performance

| [Previous: Chapter 232 - Build Stored Programs with Parameters and Handlers](./232-build-stored-programs-with-parameters-and-handlers.md) | [All chapters](./) | [Next: Chapter 234 - Recover Data to a Chosen Point in Time](./234-recover-data-to-a-chosen-point-in-time.md) |

**Course section:** Database design and operations  
**Prerequisites:** SELECT, indexes, EXPLAIN, users and privileges  
**Core idea:** MySQL exposes information about schemas, tables, columns, indexes, running work, and server activity through system schemas and diagnostic statements. Inspect these views before changing a database or guessing at a performance problem.

## 1. What counts as metadata?

Metadata describes the database itself: which schemas exist, how tables are defined, which columns and indexes they contain, and what server configuration is active. Your application data might be rows in `shop.orders`; metadata tells you that `orders` exists and has an `order_date` column.

MySQL provides several complementary ways to inspect metadata:

- `SHOW` statements are quick and readable for interactive checks.
- `INFORMATION_SCHEMA` provides queryable descriptions of objects.
- `performance_schema` exposes runtime activity and instrumentation.
- `sys` provides convenient summaries built from Performance Schema data.

These are inspection tools. Avoid modifying system-schema tables directly.

## 2. Discover schemas and tables

List schemas visible to the current account:

~~~sql
SHOW DATABASES;
~~~

The queryable equivalent is useful when you want filtering or sorting:

~~~sql
SELECT schema_name
FROM information_schema.schemata
ORDER BY schema_name;
~~~

List tables in the current schema:

~~~sql
SHOW TABLES;
~~~

Or list tables and their type from a named schema:

~~~sql
SELECT table_name, table_type
FROM information_schema.tables
WHERE table_schema = 'shop'
ORDER BY table_name;
~~~

`table_type` commonly identifies a base table or a view. Metadata visibility depends on your privileges; an empty result does not always mean an object does not exist.

## 3. Read a table definition

For a fast overview, ask MySQL to describe a table:

~~~sql
DESCRIBE shop.orders;
SHOW CREATE TABLE shop.orders;
~~~

`SHOW CREATE TABLE` is particularly useful because it includes the complete definition, such as keys, constraints, defaults, engine, and character set.

For a structured column listing, query `INFORMATION_SCHEMA.COLUMNS`:

~~~sql
SELECT
  column_name,
  column_type,
  is_nullable,
  column_default,
  column_key,
  extra
FROM information_schema.columns
WHERE table_schema = 'shop'
  AND table_name = 'orders'
ORDER BY ordinal_position;
~~~

`ordinal_position` preserves the column order. `column_type` includes details such as a numeric size or enum values; `is_nullable` reports whether NULL is allowed.

Filter for potentially nullable fields across a schema:

~~~sql
SELECT table_name, column_name, column_type
FROM information_schema.columns
WHERE table_schema = 'shop'
  AND is_nullable = 'YES'
ORDER BY table_name, ordinal_position;
~~~

## 4. Inspect indexes and constraints

Inspect an index definition interactively:

~~~sql
SHOW INDEX FROM shop.orders;
~~~

Or query key metadata, including the order of columns in a multi-column index:

~~~sql
SELECT
  index_name,
  non_unique,
  seq_in_index,
  column_name,
  index_type
FROM information_schema.statistics
WHERE table_schema = 'shop'
  AND table_name = 'orders'
ORDER BY index_name, seq_in_index;
~~~

For constraints, inspect `TABLE_CONSTRAINTS` and `KEY_COLUMN_USAGE`:

~~~sql
SELECT constraint_name, constraint_type
FROM information_schema.table_constraints
WHERE table_schema = 'shop'
  AND table_name = 'orders'
ORDER BY constraint_type, constraint_name;

SELECT
  constraint_name,
  column_name,
  referenced_table_name,
  referenced_column_name
FROM information_schema.key_column_usage
WHERE table_schema = 'shop'
  AND table_name = 'orders'
ORDER BY constraint_name, ordinal_position;
~~~

The second query helps trace foreign keys. For a non-foreign-key constraint, the referenced-table fields are NULL.

## 5. Check table size estimates

`INFORMATION_SCHEMA.TABLES` can help find large tables:

~~~sql
SELECT
  table_name,
  engine,
  table_rows,
  data_length,
  index_length,
  data_free
FROM information_schema.tables
WHERE table_schema = 'shop'
ORDER BY data_length + index_length DESC;
~~~

For InnoDB, `table_rows` and some size values are estimates, not guaranteed exact counts. Use `SELECT COUNT(*)` when an exact row count is necessary, understanding it may require more work.

Convert byte counts into readable units:

~~~sql
SELECT
  table_name,
  ROUND((data_length + index_length) / 1024 / 1024, 2) AS approximate_mb
FROM information_schema.tables
WHERE table_schema = 'shop'
ORDER BY data_length + index_length DESC;
~~~

## 6. Inspect configuration and server status

Use `SHOW VARIABLES` to inspect configuration values. A pattern narrows the output:

~~~sql
SHOW VARIABLES LIKE 'character_set%';
SHOW VARIABLES LIKE 'time_zone';
~~~

For a queryable view of variables:

~~~sql
SELECT variable_name, variable_value
FROM performance_schema.global_variables
WHERE variable_name IN ('max_connections', 'time_zone');
~~~

Session variables may differ from global defaults:

~~~sql
SHOW SESSION VARIABLES LIKE 'sql_mode';
SHOW GLOBAL VARIABLES LIKE 'sql_mode';
~~~

Status counters summarize server activity:

~~~sql
SHOW GLOBAL STATUS LIKE 'Threads_connected';
SHOW GLOBAL STATUS LIKE 'Questions';
~~~

Status counters are measurements over a server or session lifetime. Interpret them with uptime, workload, and sampling interval in mind; a large counter alone does not prove a problem.

## 7. See what is running

List currently visible connections and statements:

~~~sql
SHOW FULL PROCESSLIST;
~~~

The `FULL` form avoids truncating statement text. To query process data, inspect `performance_schema.threads` and statement event tables where instrumentation and privileges allow it. For example, current thread states can be reviewed with:

~~~sql
SELECT processlist_id, processlist_user, processlist_db,
       processlist_time, processlist_state, processlist_info
FROM performance_schema.threads
WHERE type = 'FOREGROUND'
ORDER BY processlist_time DESC;
~~~

Process-list output can contain SQL text or account names. Share diagnostic output carefully and avoid exposing secrets embedded in query literals.

## 8. Find expensive statements carefully

Performance Schema keeps runtime measurements for instrumented events. A summary table can help identify statements with high accumulated time:

~~~sql
SELECT
  digest_text,
  count_star,
  ROUND(sum_timer_wait / 1000000000000, 3) AS total_seconds,
  ROUND(avg_timer_wait / 1000000000000, 6) AS average_seconds
FROM performance_schema.events_statements_summary_by_digest
WHERE digest_text IS NOT NULL
ORDER BY sum_timer_wait DESC
LIMIT 10;
~~~

This is an aggregate over collected events, not a promise that one execution took the total time shown. A frequent query with moderate latency can use more total time than a rare slow query. Check the execution plan, indexes, result size, and workload before changing SQL.

The `sys` schema often offers friendlier summaries, for example:

~~~sql
SELECT *
FROM sys.statement_analysis
ORDER BY total_latency DESC
LIMIT 10;
~~~

Available views and columns can vary with server version and configuration. Inspect them before relying on a particular diagnostic query:

~~~sql
SHOW FULL TABLES FROM sys;
DESCRIBE sys.statement_analysis;
~~~

## 9. Slow query logging: a measured tool

The slow query log records statements that meet configured thresholds. First inspect its state and destination:

~~~sql
SHOW VARIABLES WHERE variable_name IN
  ('slow_query_log', 'long_query_time', 'log_output', 'slow_query_log_file');
~~~

On systems you administer, a DBA can enable or configure logging according to the environment's change process. Turning it on can add disk and operational overhead, and log entries may contain sensitive query values. Protect the log, choose a suitable threshold, and disable or rotate it according to the retention plan.

Do not assume every slow query is caused by a missing index. Large result sets, locks, poor join estimates, network transfer, and application behavior can also dominate elapsed time. Use `EXPLAIN` and representative measurements.

## 10. Build a schema inventory report

This query summarizes every table in one schema:

~~~sql
SELECT
  table_name,
  table_type,
  engine,
  table_rows AS estimated_rows,
  ROUND(data_length / 1024 / 1024, 2) AS data_mb,
  ROUND(index_length / 1024 / 1024, 2) AS index_mb
FROM information_schema.tables
WHERE table_schema = 'shop'
ORDER BY table_name;
~~~

To create a column catalog:

~~~sql
SELECT
  table_name,
  ordinal_position,
  column_name,
  column_type,
  is_nullable,
  column_default
FROM information_schema.columns
WHERE table_schema = 'shop'
ORDER BY table_name, ordinal_position;
~~~

These are read-only reports. Save the query text in a controlled admin toolkit rather than granting broad privileges to ordinary application accounts.

## Common mistakes

- Treating estimated InnoDB row counts as exact.
- Assuming metadata is visible to every account regardless of privileges.
- Querying Performance Schema without checking whether relevant instruments collect data.
- Interpreting lifetime counters without calculating a rate over a known interval.
- Changing indexes or server settings before identifying and measuring the actual problem.
- Copying process lists or slow logs into public tickets when they may expose sensitive information.

## Quick questions with answers

1. **Which view lists a table's columns in order?** `INFORMATION_SCHEMA.COLUMNS`, ordered by `ORDINAL_POSITION`.
2. **How do you see the full table DDL?** Run `SHOW CREATE TABLE schema_name.table_name`.
3. **Is `TABLE_ROWS` always exact for InnoDB?** No. It is an estimate.
4. **Does a large statement total mean one execution was that slow?** No. It is accumulated across collected executions.
5. **Why might an object not appear in metadata?** The account may not have privileges to see it, or the selected schema/filter may be wrong.

## Exercises with solved answers

### Exercise 1: list all views in a schema

Write a query that lists views in `shop` alphabetically.

**Solution:**

~~~sql
SELECT table_name
FROM information_schema.views
WHERE table_schema = 'shop'
ORDER BY table_name;
~~~

### Exercise 2: identify nullable columns in one table

List nullable columns in `shop.customers` in their defined order.

**Solution:**

~~~sql
SELECT ordinal_position, column_name, column_type
FROM information_schema.columns
WHERE table_schema = 'shop'
  AND table_name = 'customers'
  AND is_nullable = 'YES'
ORDER BY ordinal_position;
~~~

### Exercise 3: find tables with indexes

Show each table and the number of index entries represented in metadata for `shop`.

**Solution:**

~~~sql
SELECT table_name, COUNT(DISTINCT index_name) AS index_count
FROM information_schema.statistics
WHERE table_schema = 'shop'
GROUP BY table_name
ORDER BY table_name;
~~~

### Exercise 4: choose an appropriate diagnostic

You need a one-time readable definition of a table. Should you start with `SHOW CREATE TABLE` or a Performance Schema digest summary?

**Solution:** Start with `SHOW CREATE TABLE`; a digest summary describes runtime query activity, not table DDL.

## Coding challenge: create a read-only schema report

Write one query that reports each base table's name, engine, approximate row count, and combined data/index size in MiB for `shop`, largest first.

**Solved solution:**

~~~sql
SELECT
  table_name,
  engine,
  table_rows AS estimated_rows,
  ROUND((data_length + index_length) / 1024 / 1024, 2) AS total_mb
FROM information_schema.tables
WHERE table_schema = 'shop'
  AND table_type = 'BASE TABLE'
ORDER BY data_length + index_length DESC;
~~~

The row count remains an estimate on InnoDB. To verify an exact count for a specific table, run a separate `SELECT COUNT(*)` when the cost is acceptable.

## Key takeaways

- Use `SHOW` for quick inspection and `INFORMATION_SCHEMA` for filtered, reusable metadata queries.
- Use Performance Schema and `sys` summaries to investigate runtime behavior, while checking instrumentation and measurement windows.
- Confirm estimates, query plans, and workload before making tuning changes.
- Treat diagnostic output and logs as sensitive operational data.

| [Previous: Chapter 232 - Build Stored Programs with Parameters and Handlers](./232-build-stored-programs-with-parameters-and-handlers.md) | [All chapters](./) | [Next: Chapter 234 - Recover Data to a Chosen Point in Time](./234-recover-data-to-a-chosen-point-in-time.md) |
## References

- [INFORMATION_SCHEMA and Performance Schema](https://dev.mysql.com/doc/refman/8.4/en/information-schema.html)

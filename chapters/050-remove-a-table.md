# Chapter 050 - Remove a Table

| [Previous: Create a Table](./049-create-a-table.md) | [Next: Change a Table with ALTER](./051-change-a-table-with-alter.md) |
| --- | ---: |

**Course section:** Databases, tables, and integrity
**Prerequisites:** Chapter 049
**Core idea:** Remove a Table safely and understand its effect on stored data.

## The idea

DROP TABLE permanently removes a table definition and all rows stored in it. Use it only when you intend to discard that table's data.

## Verify the target

~~~sql
SHOW TABLES;
DESCRIBE reading_log;
SELECT * FROM reading_log LIMIT 5;
~~~

Inspect the active database and target table before dropping anything. A backup may be needed if the data is valuable.

## Drop a table

~~~sql
DROP TABLE reading_log;
~~~

Use IF EXISTS when the table might not exist:

~~~sql
DROP TABLE IF EXISTS reading_log;
~~~

This prevents an error for a missing table. It does not preserve an existing table.

## Drop multiple tables

~~~sql
DROP TABLE IF EXISTS old_import, old_import_errors;
~~~

Check every listed table name carefully before running a multi-table drop.

## Questions with answers

1. What does DROP TABLE remove? The table and all of its rows.
2. Does IF EXISTS make the drop reversible? No.
3. What should you inspect first? The selected database, table name, and whether its data must be retained.

## Exercises with solutions

1. Remove a temporary table if present.

~~~sql
DROP TABLE IF EXISTS temp_results;
~~~

2. Which command lists tables in the current database?

~~~sql
SHOW TABLES;
~~~

## Coding challenge: clean up a test table

Check the available tables and remove the named practice table only if it exists.

~~~sql
SHOW TABLES;
DROP TABLE IF EXISTS practice_cleanup;
~~~

Confirm the table name in the listing before executing the destructive command.

| [Previous: Create a Table](./049-create-a-table.md) | [Next: Change a Table with ALTER](./051-change-a-table-with-alter.md) |
## References

- [DROP TABLE](https://dev.mysql.com/doc/refman/8.4/en/drop-table.html)

# Chapter 048 - Remove a MySQL Database

| [Previous: Create a MySQL Database](./047-create-a-mysql-database.md) | [Next: Create a Table](./049-create-a-table.md) |
| --- | ---: |

**Course section:** Databases, tables, and integrity
**Prerequisites:** Chapter 047
**Core idea:** Remove a MySQL Database safely and understand its effect on stored data.

## The idea

DROP DATABASE permanently removes a database and its objects, including tables and their data. Treat this as a destructive operation.

## Check before dropping

~~~sql
SHOW DATABASES;
~~~

Confirm the exact target name and ensure you have a backup if the data matters. Never run a destructive statement against a production database unless the removal is deliberate and authorized.

## Drop a database

~~~sql
DROP DATABASE learning_store;
~~~

To avoid an error if it is already absent:

~~~sql
DROP DATABASE IF EXISTS learning_store;
~~~

IF EXISTS only handles the missing-database case. It does not make deletion reversible.

## Questions with answers

1. What does DROP DATABASE remove? The database and its contained objects and data.
2. Does IF EXISTS protect existing data? No, it only suppresses an error when the database is absent.
3. What should you verify first? The exact database name and whether it is safe to permanently remove.

## Exercises with solutions

1. Remove a temporary database named scratch_db only if it exists.

~~~sql
DROP DATABASE IF EXISTS scratch_db;
~~~

2. Which command lists databases before you decide what to remove?

~~~sql
SHOW DATABASES;
~~~

## Coding challenge: safe practice cleanup

Write a sequence that checks available database names and then removes only the explicitly named practice database.

~~~sql
SHOW DATABASES;
DROP DATABASE IF EXISTS reading_tracker_practice;
~~~

Read the result of SHOW DATABASES and verify the target name before executing the DROP statement.

| [Previous: Create a MySQL Database](./047-create-a-mysql-database.md) | [Next: Create a Table](./049-create-a-table.md) |
## References

- [DROP DATABASE](https://dev.mysql.com/doc/refman/8.4/en/drop-database.html)

# Chapter 047 - Create a MySQL Database

| [Previous: Understand MySQL Operators](./046-understand-mysql-operators.md) | [Next: Remove a MySQL Database](./048-remove-a-mysql-database.md) |
| --- | ---: |

**Course section:** Databases, tables, and integrity
**Prerequisites:** Chapter 046
**Core idea:** Create a MySQL Database safely and understand its effect on stored data.

## The idea

A database is a named container that holds related tables and other database objects. Create a database before creating its tables.

## Create and select a database

~~~sql
CREATE DATABASE learning_store;
USE learning_store;
~~~

Database and table names are often written in lowercase with underscores. Choose a name that describes the data it will contain.

## Avoid an error if it already exists

~~~sql
CREATE DATABASE IF NOT EXISTS learning_store;
USE learning_store;
~~~

IF NOT EXISTS prevents the create statement from failing just because the database is already present. It does not replace or reset that database.

## Check the active database

~~~sql
SELECT DATABASE();
~~~

This returns the database currently selected for the session. USE changes the default database for later statements.

## Questions with answers

1. What does CREATE DATABASE do? It creates a named database if the account has permission.
2. What does USE do? It selects the database for following statements in the session.
3. Does IF NOT EXISTS erase existing contents? No.

## Exercises with solutions

1. Create a database named book_club and select it.

~~~sql
CREATE DATABASE book_club;
USE book_club;
~~~

2. Safely create a database named course_lab if it is missing.

~~~sql
CREATE DATABASE IF NOT EXISTS course_lab;
~~~

## Coding challenge: initialize a reading tracker

Create a database for a reading tracker, select it, then verify it is active.

~~~sql
CREATE DATABASE IF NOT EXISTS reading_tracker;
USE reading_tracker;
SELECT DATABASE();
~~~

The final query shows which database the session has selected.

| [Previous: Understand MySQL Operators](./046-understand-mysql-operators.md) | [Next: Remove a MySQL Database](./048-remove-a-mysql-database.md) |
## References

- [CREATE DATABASE](https://dev.mysql.com/doc/refman/8.4/en/create-database.html)

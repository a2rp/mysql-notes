# Chapter 049 - Create a Table

| [Previous: Remove a MySQL Database](./048-remove-a-mysql-database.md) | [Next: Remove a Table](./050-remove-a-table.md) |
| --- | ---: |

**Course section:** Databases, tables, and integrity
**Prerequisites:** Chapter 048
**Core idea:** Create a Table safely and understand its effect on stored data.

## The idea

A table stores rows with a consistent set of columns. Each column has a name and a data type.

## Create a table

Select a database first, then define its columns:

~~~sql
CREATE DATABASE IF NOT EXISTS library_lab;
USE library_lab;

CREATE TABLE books (
  book_id INT,
  title VARCHAR(150),
  author VARCHAR(100),
  published_year SMALLINT,
  price DECIMAL(8, 2)
);
~~~

INT stores whole numbers; VARCHAR stores variable-length text; DECIMAL stores exact decimal values suitable for money.

## Insert a row and inspect the structure

~~~sql
INSERT INTO books (book_id, title, author, published_year, price)
VALUES (1, 'The Quiet Planet', 'Mira Sen', 2021, 18.50);

SELECT * FROM books;
DESCRIBE books;
~~~

Listing columns explicitly makes INSERT statements easier to understand.

## Create only when missing

~~~sql
CREATE TABLE IF NOT EXISTS reading_log (
  log_id INT,
  book_title VARCHAR(150),
  finished_on DATE
);
~~~

This does not alter a table that already exists.

## Questions with answers

1. What describes the kind of value a column stores? Its data type.
2. Which type can store an exact price such as 18.50? DECIMAL.
3. What does DESCRIBE show? The table's columns, types, and related properties.

## Exercises with solutions

1. Create a members table with an integer ID, name, and join date.

~~~sql
CREATE TABLE members (
  member_id INT,
  member_name VARCHAR(100),
  joined_on DATE
);
~~~

2. Add one member record.

~~~sql
INSERT INTO members (member_id, member_name, joined_on)
VALUES (1, 'Asha Rao', '2026-01-15');
~~~

## Coding challenge: reading list schema

Create a table for a personal reading list with ID, title, author, page count, and completion status.

~~~sql
CREATE TABLE reading_list (
  list_id INT,
  title VARCHAR(150),
  author VARCHAR(100),
  page_count INT,
  is_finished BOOLEAN
);
~~~

DESCRIBE reading_list to review the structure you created.

| [Previous: Remove a MySQL Database](./048-remove-a-mysql-database.md) | [Next: Remove a Table](./050-remove-a-table.md) |
## References

- [CREATE TABLE](https://dev.mysql.com/doc/refman/8.4/en/create-table.html)

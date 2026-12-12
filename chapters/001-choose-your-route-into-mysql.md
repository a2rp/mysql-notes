| [All chapters](./) | [Next: Understand MySQL as a Database System](002-understand-mysql-as-a-database-system.md) |
| --- | ---: |

# 001 - Choose Your Route into MySQL

**Course section:** MySQL foundations  
**Prerequisites:** No database experience is needed. Basic familiarity with files and tables is useful.  
**Core idea:** Learn the purpose of MySQL, then build skill in small steps by reading examples, writing queries, and checking results.

## What this course will help you do

MySQL stores organized information and answers questions about it. A shop might keep products and orders. A school might keep students and classes. Instead of searching through separate text files, an application can ask MySQL for the data it needs.

This opening course section builds the foundation in three steps:

1. Recognize the learning path and try a safe first query.
2. Understand what MySQL is and how a database application uses it.
3. Learn how relational databases arrange information in tables and connect related records.

Later chapters can add SQL statements for creating tables, reading and changing rows, filtering results, and joining related data. Each idea is easier to understand when the table structure is clear first.

## MySQL and SQL have different jobs

**MySQL** is a database management system. It stores and manages databases. **SQL** is the language used to ask a database system to perform tasks. A MySQL server reads SQL statements and returns a result or applies a requested change.

For example, this query asks MySQL to calculate a value. It does not need a table and it does not alter stored data:

~~~sql
SELECT 6 * 7 AS answer;
~~~

The result has one column named `answer` and one value, `42`. `SELECT` begins a query, `6 * 7` is the expression to calculate, and `AS answer` gives the result column a readable name.

You can ask for more than one calculated value:

~~~sql
SELECT
    'MySQL practice' AS activity,
    6 * 7 AS answer,
    CURRENT_DATE() AS practice_date;
~~~

Each expression becomes a column in the one-row result. This is a safe way to practice query structure before you have created any tables.

## Read a query in small pieces

SQL keywords are commonly written in uppercase to make statements easy to scan. MySQL accepts lowercase keywords too. Spacing and line breaks help people read a query, while the semicolon marks the end of a statement.

~~~sql
SELECT 'Starter query' AS lesson;
~~~

- `SELECT` tells the database to produce a result.
- `'Starter query'` is a text value. Text is enclosed in single quotes.
- `AS lesson` labels the result column.
- `;` ends the statement.

This is also valid, though it is less readable:

~~~sql
select 'Starter query' as lesson;
~~~

Consistent formatting is a habit for clear code, not a requirement to capitalize every keyword.

## Make practice safe

Start with read-only statements such as `SELECT`. When you later practice `INSERT`, `UPDATE`, or `DELETE`, use sample tables that you can recreate. Before changing rows, inspect the table and write a condition that identifies exactly which records should change.

For example, do not run a data-changing statement until you understand its target table and conditions. A missing `WHERE` condition can affect every row in that table. The chapters about modifying data will practice this carefully.

## Solved review questions

### Question 1: Is MySQL the same thing as SQL?

**Answer:** No. MySQL is a database management system. SQL is the language used to give database systems instructions.

### Question 2: What does this statement return?

~~~sql
SELECT 10 + 5 AS total;
~~~

**Answer:** A one-row result with a column named `total` containing `15`.

### Question 3: Does a `SELECT` query always require a table?

**Answer:** No. MySQL can calculate expressions or return values without reading a table, as in `SELECT 6 * 7;`.

## Solved exercises

### Exercise 1: Display a welcome message

Write a query that returns the text `Welcome to MySQL` under a column named `message`.

~~~sql
SELECT 'Welcome to MySQL' AS message;
~~~

### Exercise 2: Calculate a practice total

Return the result of adding 125 and 275 under the name `combined_total`.

~~~sql
SELECT 125 + 275 AS combined_total;
~~~

The result is `400`. A named result column makes the output easier to understand.

### Exercise 3: Show two values in one result

Return a text label and the result of multiplying 8 by 9.

~~~sql
SELECT
    'multiplication practice' AS task,
    8 * 9 AS result;
~~~

The result contains `task` with the text label and `result` with the value `72`.

## Solved coding challenge

Create a small learning dashboard query that displays a course name, a calculated number of completed lessons, and today's date. Use `3 * 2` for the lesson count.

~~~sql
SELECT
    'MySQL foundations' AS course_name,
    3 * 2 AS completed_lessons,
    CURRENT_DATE() AS today;
~~~

The query returns one row with three clearly labeled columns. `CURRENT_DATE()` asks MySQL for the current date, so the date changes when the query is run on another day.

| [All chapters](./) | [Next: Understand MySQL as a Database System](002-understand-mysql-as-a-database-system.md) |
| --- | ---: |
## References

- [MySQL Reference Manual](https://dev.mysql.com/doc/refman/8.4/en/)

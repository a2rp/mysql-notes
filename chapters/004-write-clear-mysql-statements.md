| [Previous: Organize Information in Relational Tables](003-organize-information-in-relational-tables.md) | [Next: Choose the Data You Need with SELECT](choose-columns-with-select.md) |
| --- | ---: |

# 004 - Write Clear MySQL Statements

**Course section:** SQL query fundamentals  
**Prerequisites:** Chapters 001 to 003, or familiarity with MySQL tables and basic SELECT queries.  
**Core idea:** A SQL statement is a complete instruction. Keywords describe the action, clauses provide details, and a semicolon marks the end of a statement.

## What makes up a statement

A statement tells MySQL to perform one task. A query often has clauses, and each clause has a particular job. A statement can be written on one line or across several lines.

~~~sql
SELECT 'Hello, database' AS greeting;
~~~

Here SELECT requests a result, the quoted text is a string value, AS gives its output column a name, and the semicolon ends the statement.

## Keep statements readable

Uppercase keywords are a convention that helps distinguish SQL structure from table and column names. MySQL also accepts lowercase keywords.

~~~sql
select 'Practice' as activity;
~~~

This is valid, but a consistent format is easier to scan. Put clauses on separate lines when a query grows:

~~~sql
SELECT product_name, price
FROM products
WHERE price < 500
ORDER BY price;
~~~

The line breaks do not change the meaning. The clauses still form one statement.

## Use identifiers and values carefully

Identifiers name objects such as tables and columns. Values are the data being compared or inserted. Text values use single quotes.

~~~sql
SELECT product_name
FROM products
WHERE category = 'Stationery';
~~~

Do not put quotes around a column name when you mean to read that column. In the condition above, category is an identifier and 'Stationery' is a text value.

## Statements can read or change information

A SELECT statement reads a result. INSERT, UPDATE, and DELETE change rows. CREATE TABLE changes the database structure. These commands have different effects, so identify the operation before executing it.

~~~sql
SELECT 3 + 4 AS total;
~~~

~~~sql
CREATE TABLE practice_note (
    note_id INT PRIMARY KEY,
    note_text VARCHAR(100) NOT NULL
);
~~~

The first query only calculates a result. The second creates a table and changes database structure.

## Solved review questions

### Question 1: What marks the end of a SQL statement?

**Answer:** A semicolon is the common statement terminator in MySQL clients.

### Question 2: Which part is a value in the statement below?

~~~sql
SELECT product_name FROM products WHERE category = 'Stationery';
~~~

**Answer:** 'Stationery' is the text value. product_name, products, and category are identifiers.

### Question 3: Does changing line breaks change a query's meaning?

**Answer:** No. Line breaks and indentation improve readability. SQL clauses determine the query.

## Solved exercises

### Exercise 1: Name the output column

Return the number 24 in a column named hours.

~~~sql
SELECT 24 AS hours;
~~~

### Exercise 2: Read the clauses

Explain the purpose of each clause.

~~~sql
SELECT product_name
FROM products
WHERE price < 500;
~~~

**Solution:** SELECT chooses the output column, FROM names the table, and WHERE keeps rows whose price is below 500.

## Solved coding challenge

Write a readable query that returns a label, the result of 12 multiplied by 8, and the current MySQL database name.

~~~sql
SELECT
    'statement practice' AS task,
    12 * 8 AS result,
    DATABASE() AS current_database;
~~~

The result has three labeled columns. If no database is selected, current_database is NULL.

| [Previous: Organize Information in Relational Tables](003-organize-information-in-relational-tables.md) | [Next: Choose the Data You Need with SELECT](choose-columns-with-select.md) |
| --- | ---: |
## References

- [MySQL SQL statements](https://dev.mysql.com/doc/refman/8.4/en/sql-statements.html)

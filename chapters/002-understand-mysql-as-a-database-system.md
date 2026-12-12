| [Previous: Choose Your Route into MySQL](001-choose-your-route-into-mysql.md) | [Next: Organize Information in Relational Tables](003-organize-information-in-relational-tables.md) |
| --- | ---: |

# 002 - Understand MySQL as a Database System

**Course section:** MySQL foundations  
**Prerequisites:** Chapter 001, or a basic understanding that SQL is used to query data.  
**Core idea:** MySQL is the system that manages stored databases, while SQL is the language an application or person uses to work with them.

## Separate the four ideas

These terms are related, but they do not mean the same thing:

| Term | What it means | Example in a bookshop |
| --- | --- | --- |
| MySQL | Database management system that stores and manages data | The software service that handles requests |
| Database | A named container for related tables and other database objects | `bookshop` |
| Table | A structured collection of records with named columns | `books` |
| SQL | The language used to query and manage the database | `SELECT title FROM books;` |

An easy comparison is a filing office. MySQL is the office system, a database is one cabinet, tables are organized folders, rows are individual records, and SQL is the set of instructions used to find or update records.

## See how an application uses MySQL

A database-backed website commonly has three layers:

~~~text
Browser interface  ->  Application server  ->  MySQL server
HTML and CSS          PHP, JavaScript, etc.    databases and tables
~~~

1. A visitor selects a category in a website.
2. The application server prepares a database request.
3. MySQL evaluates the SQL statement and returns matching rows.
4. The application turns the result into a page for the visitor.

The browser normally should not connect directly to the database with a private database password. The application server handles the connection and controls what data can be requested.

For example, the application might ask MySQL for available books:

~~~sql
SELECT title, author
FROM books
WHERE is_available = 1;
~~~

This statement names the columns it needs, the table to search, and a condition for choosing rows. The result can be used by the application to display a book list. The later query chapters will explain each clause in detail.

## MySQL manages more than saved rows

MySQL can create databases and tables, check rules on data, control access, and process queries. It can also help keep related operations reliable through transactions. For example, an online store may need to create an order and reduce inventory as one logical operation. If a failure occurs partway through, transaction rules can prevent a half-finished result.

For now, separate the responsibilities:

- The database system manages the database service and stored objects.
- A database holds related tables and other objects.
- Tables organize data into columns and rows.
- SQL statements request a read, a change, or a structure operation.
- An application presents results and decides when to send requests.

## A first MySQL query

When a client sends this statement to a MySQL server, MySQL returns its version string:

~~~sql
SELECT VERSION() AS mysql_version;
~~~

This is useful because it demonstrates the client-server request and result pattern without needing any existing database. The client sends SQL. The server evaluates it and returns a result with a column named `mysql_version`.

You can also ask which database is currently selected for the connection:

~~~sql
SELECT DATABASE() AS selected_database;
~~~

If no database has been selected, the result is `NULL`. `NULL` here means there is no current database selection. It is not the same as the text `'NULL'` or the number `0`.

## MySQL uses SQL with product-specific details

SQL is used by many database systems. The shared ideas include tables, columns, rows, queries, and conditions. Some statement details and data types differ between MySQL and other database products.

For example, MySQL can limit the number of returned rows with `LIMIT`:

~~~sql
SELECT title
FROM books
ORDER BY title
LIMIT 5;
~~~

If you switch to a different database system, check its syntax before assuming every statement works unchanged. This course uses MySQL syntax in its examples.

## Solved review questions

### Question 1: Is a database the same thing as MySQL?

**Answer:** No. MySQL is software that manages databases. A database is a named collection of related objects, such as tables.

### Question 2: Which component should keep the database password in a typical website?

**Answer:** The application server. The browser should not receive private database credentials.

### Question 3: What does `SELECT DATABASE()` return?

**Answer:** It returns the name of the database currently selected for the connection, or `NULL` when none is selected.

## Solved exercises

### Exercise 1: Ask the server for its version

Write a query with a readable result column name.

~~~sql
SELECT VERSION() AS server_version;
~~~

`VERSION()` is evaluated by MySQL. The returned version value appears under `server_version`.

### Exercise 2: Label the objects

In the statement below, identify MySQL, the database, the table, and SQL.

~~~sql
SELECT email
FROM members;
~~~

**Solution:** MySQL is the database system that executes the statement. `members` is the table. `email` is a requested column. The full statement is SQL. The database name is not shown in this query.

### Exercise 3: Sketch a request path

Show the route from a user clicking a page button to a list of results appearing in the browser.

**Solution:**

~~~text
User clicks button -> browser sends request -> application server
-> application sends SQL to MySQL -> MySQL returns rows
-> application creates a response -> browser displays the result
~~~

The application server acts as the controlled connection between the browser and the database.

## Solved coding challenge

Write a small diagnostic query that returns the MySQL version, the currently selected database, and a message explaining what the query is checking.

~~~sql
SELECT
    VERSION() AS server_version,
    DATABASE() AS selected_database,
    'Connection check' AS diagnostic;
~~~

The query returns one row. If the connection has not selected a database, `selected_database` is `NULL`, while the version and diagnostic fields still have values.

| [Previous: Choose Your Route into MySQL](001-choose-your-route-into-mysql.md) | [Next: Organize Information in Relational Tables](003-organize-information-in-relational-tables.md) |
| --- | ---: |
## References

- [MySQL introduction](https://dev.mysql.com/doc/refman/8.4/en/what-is.html)

# Chapter 064 - Use Prepared Statements

| [Previous: Understand SQL Injection](./063-understand-sql-injection.md) | [All chapters](./) |
| --- | ---: |

**Course section:** Databases, tables, and integrity
**Prerequisites:** Chapter 063
**Core idea:** Use Prepared Statements with clear rules, examples, and practical SQL.

## The idea

A prepared statement separates a SQL command from the values supplied to it. A statement can be executed with different values without rebuilding the command text. This improves safety and can make repeated operations more efficient.

## Prepare and execute a parameterized query

~~~sql
SET @query_text =
  'SELECT product_name, price FROM products WHERE category = ?';
PREPARE product_search FROM @query_text;

SET @chosen_category = 'Stationery';
EXECUTE product_search USING @chosen_category;

DEALLOCATE PREPARE product_search;
~~~

The question mark is a parameter marker. It stands for a value, not a column or table name.

## Reuse the prepared statement with another value

~~~sql
PREPARE product_search FROM @query_text;

SET @chosen_category = 'Outdoor';
EXECUTE product_search USING @chosen_category;

DEALLOCATE PREPARE product_search;
~~~

A prepared statement created with SQL PREPARE in a session must be deallocated when no longer needed.

## Prepared INSERT

~~~sql
SET @insert_sql =
  'INSERT INTO products (product_name, category, price, stock) VALUES (?, ?, ?, ?)';
PREPARE add_product FROM @insert_sql;

SET @name = 'Pocket Compass';
SET @category = 'Outdoor';
SET @price = 450.00;
SET @stock = 15;

EXECUTE add_product USING @name, @category, @price, @stock;
DEALLOCATE PREPARE add_product;
~~~

## Application note

Database drivers commonly provide prepared-statement APIs that bind values using typed parameters. Prefer those APIs for application code. Placeholders bind values; for dynamic sort columns or table names, map a user choice to a fixed allowlist and add only the trusted identifier to the query.

## Questions with answers

1. What does a parameter marker represent? A value supplied separately when executing the prepared statement.
2. Can a marker replace a table name? No, identifiers require a controlled allowlist or fixed query structure.
3. What does DEALLOCATE PREPARE do? Releases a prepared statement from the current session.

## Exercises with solutions

1. Prepare a lookup by product ID.

~~~sql
SET @query_text =
  'SELECT product_name, price FROM products WHERE product_id = ?';
PREPARE find_product FROM @query_text;
SET @id = 101;
EXECUTE find_product USING @id;
DEALLOCATE PREPARE find_product;
~~~

2. Prepare an update that changes stock for one product.

~~~sql
SET @query_text =
  'UPDATE products SET stock = ? WHERE product_id = ?';
PREPARE change_stock FROM @query_text;
SET @new_stock = 20;
SET @product_id = 101;
EXECUTE change_stock USING @new_stock, @product_id;
DEALLOCATE PREPARE change_stock;
~~~

## Coding challenge: safe price filter

Prepare and run a query that lists products below a supplied price limit.

~~~sql
SET @query_text =
  'SELECT product_name, price FROM products WHERE price < ? ORDER BY price';
PREPARE products_under_limit FROM @query_text;
SET @price_limit = 500.00;
EXECUTE products_under_limit USING @price_limit;
DEALLOCATE PREPARE products_under_limit;
~~~

The price is bound as a value instead of being concatenated into the SQL command.

| [Previous: Understand SQL Injection](./063-understand-sql-injection.md) | [All chapters](./) |
## References

- [SQL prepared statements](https://dev.mysql.com/doc/refman/8.4/en/sql-prepared-statements.html)

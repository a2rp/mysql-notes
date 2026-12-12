# Chapter 044 - Store Reusable Queries with Procedures

| [Previous: Fill Missing Results with IFNULL](./043-fill-missing-results-with-ifnull.md) | [Next: Add Helpful SQL Comments](./045-add-helpful-sql-comments.md) |
| --- | ---: |

**Course section:** MySQL queries and relationships
**Prerequisites:** Chapter 043
**Core idea:** Store Reusable Queries with Procedures with clear queries and practical examples.

## The idea

A stored procedure is a named collection of SQL statements saved in the database. Applications or database clients can call it, optionally passing parameters.

## Create a simple procedure

In a MySQL command-line client, DELIMITER temporarily changes how the client recognizes the end of a statement:

~~~sql
DELIMITER //

CREATE PROCEDURE ListProducts()
BEGIN
  SELECT product_id, product_name, price
  FROM products
  ORDER BY product_name;
END //

DELIMITER ;
~~~

DELIMITER is a client command, not part of the SQL routine body sent by every database API.

## Call the procedure

~~~sql
CALL ListProducts();
~~~

## Add an input parameter

~~~sql
DELIMITER //

CREATE PROCEDURE ProductsInCategory(IN chosen_category VARCHAR(60))
BEGIN
  SELECT product_name, price
  FROM products
  WHERE category = chosen_category
  ORDER BY product_name;
END //

DELIMITER ;

CALL ProductsInCategory('Stationery');
~~~

Use parameters for values rather than building SQL text by concatenating user input.

## Parameter modes

- IN passes a value into a procedure.
- OUT returns a value through a parameter.
- INOUT accepts and returns a value.

## Questions with answers

1. What does CALL do? It runs a stored procedure.
2. Why change DELIMITER while defining a multi-statement routine? So the client does not treat an internal semicolon as the end of the whole CREATE statement.
3. Does DELIMITER belong to the procedure itself? No, it is a command for certain interactive clients.

## Exercises with solutions

1. Create a procedure that lists products below a supplied maximum price.

~~~sql
DELIMITER //

CREATE PROCEDURE ProductsBelowPrice(IN max_price DECIMAL(10, 2))
BEGIN
  SELECT product_name, price
  FROM products
  WHERE price < max_price
  ORDER BY price;
END //

DELIMITER ;
~~~

2. Call it with a maximum price of 500.

~~~sql
CALL ProductsBelowPrice(500);
~~~

## Coding challenge: reusable stock lookup

Create and call a procedure that shows products with stock below a supplied limit.

~~~sql
DELIMITER //

CREATE PROCEDURE LowStockProducts(IN stock_limit INT)
BEGIN
  SELECT product_name, stock
  FROM products
  WHERE stock < stock_limit
  ORDER BY stock, product_name;
END //

DELIMITER ;

CALL LowStockProducts(10);
~~~

The procedure packages a reusable, parameterized query.

| [Previous: Fill Missing Results with IFNULL](./043-fill-missing-results-with-ifnull.md) | [Next: Add Helpful SQL Comments](./045-add-helpful-sql-comments.md) |
| --- | ---: |
## References

- [Stored procedures](https://dev.mysql.com/doc/refman/8.4/en/create-procedure.html)

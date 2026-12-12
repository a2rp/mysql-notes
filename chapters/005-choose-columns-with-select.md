| [Previous: Write Clear MySQL Statements](write-clear-mysql-statements.md) | [Next: Show Unique Values with DISTINCT](show-unique-values-with-distinct.md) |
| --- | ---: |

# 005 - Choose the Data You Need with SELECT

**Course section:** SQL query fundamentals  
**Prerequisites:** Chapters 001 to 004, or familiarity with MySQL tables and basic SELECT queries.  
**Core idea:** SELECT chooses which columns appear in a result, while FROM names the table that supplies the rows.

## Prepare a small practice table

The examples in this course use a products table. Create it in a practice database:

~~~sql
CREATE TABLE products (
    product_id INT PRIMARY KEY,
    product_name VARCHAR(100) NOT NULL,
    category VARCHAR(40) NOT NULL,
    price DECIMAL(8, 2) NOT NULL,
    stock INT NOT NULL
);

INSERT INTO products (product_id, product_name, category, price, stock)
VALUES
    (101, 'Field Journal', 'Stationery', 240.00, 18),
    (102, 'Trail Bottle', 'Outdoor', 680.00, 7),
    (103, 'Desk Lamp', 'Home', 1250.00, 12),
    (104, 'Graph Notebook', 'Stationery', 95.00, 42),
    (105, 'Canvas Tote', 'Accessories', 320.00, 0);
~~~

If you already created the table, do not run the CREATE TABLE statement again. Use a fresh practice database or remove the old practice table before rebuilding it.

## Return every column

Use an asterisk to request every column:

~~~sql
SELECT *
FROM products;
~~~

This is handy for exploring a table. In a saved query or an application, naming the needed columns is usually clearer and avoids returning data the caller does not use.

## Choose specific columns

~~~sql
SELECT product_name, price
FROM products;
~~~

The output includes only the product name and price. Column order in the SELECT list controls the result order:

~~~sql
SELECT price, product_name
FROM products;
~~~

The same rows are returned, but the price column appears first.

## Calculate values in a result

SELECT can return expressions as well as stored columns:

~~~sql
SELECT
    product_name,
    price,
    price * 1.10 AS price_with_tax
FROM products;
~~~

The expression calculates a 10 percent increase for display. It does not update the stored price.

You can combine a stored value with a label:

~~~sql
SELECT
    product_name,
    stock,
    stock * 2 AS units_in_two_boxes
FROM products;
~~~

## Solved review questions

### Question 1: What does SELECT * request?

**Answer:** It requests every column from the named table.

### Question 2: Does price * 1.10 change the products table?

**Answer:** No. It calculates a value in the query result. UPDATE is used to change stored values.

### Question 3: How do you return only product names and prices?

**Answer:** Write SELECT product_name, price FROM products.

## Solved exercises

### Exercise 1: Return identifiers and categories

~~~sql
SELECT product_id, category
FROM products;
~~~

### Exercise 2: Show a price after a 5 percent increase

~~~sql
SELECT
    product_name,
    price,
    price * 1.05 AS adjusted_display_price
FROM products;
~~~

This is a calculation only. No row is changed.

## Solved coding challenge

Create an inventory overview that returns the product name, category, stock count, and an estimated inventory value for each row.

~~~sql
SELECT
    product_name,
    category,
    stock,
    price * stock AS inventory_value
FROM products;
~~~

The inventory value is a calculated result. A product with no stock has value zero in this calculation.

| [Previous: Write Clear MySQL Statements](write-clear-mysql-statements.md) | [Next: Show Unique Values with DISTINCT](show-unique-values-with-distinct.md) |
| --- | ---: |
## References

- [SELECT statement](https://dev.mysql.com/doc/refman/8.4/en/select.html)

| [Previous: Exclude Matches with NOT](011-exclude-matches-with-not.md) | [Next: Understand NULL Values](013-understand-null-values.md) |
| --- | ---: |

# 012 - Add Rows with INSERT

**Course section:** Query conditions and data changes  
**Prerequisites:** Chapters 001 to 011, or familiarity with SELECT and WHERE.  
**Core idea:** INSERT adds new records to a table; naming columns explicitly makes the values easier to verify.

## Insert one row

Name the target table, the columns to fill, and values in the same order:

~~~sql
INSERT INTO products (product_id, product_name, category, price, stock)
VALUES (106, 'Travel Mug', 'Outdoor', 410.00, 14);
~~~

The new row receives product_id 106. Text values are quoted, while numeric values are not. The value order must match the column order.

## Insert several rows at once

A multi-row INSERT uses one VALUES clause with several parenthesized records:

~~~sql
INSERT INTO products (product_id, product_name, category, price, stock)
VALUES
    (107, 'Desk Calendar', 'Stationery', 160.00, 25),
    (108, 'Reading Light', 'Home', 540.00, 9);
~~~

This is concise and lets the server process the rows as one statement.

## Verify the inserted data

After inserting, read back the new rows:

~~~sql
SELECT product_id, product_name, price, stock
FROM products
WHERE product_id IN (106, 107, 108)
ORDER BY product_id;
~~~

A primary-key conflict or a value that violates a constraint can reject an insert. Read the error and correct the row rather than silently changing data.

## Insert only named columns

If a table has columns with defaults or nullable values, it is possible to omit those columns. The omitted columns must allow the omission:

~~~sql
INSERT INTO products (product_id, product_name, category, price, stock)
VALUES (109, 'Foldable Stand', 'Accessories', 290.00, 11);
~~~

Naming every required column is still a safe beginner habit. Do not rely on the physical order of table columns.

## Solved review questions

### Question 1: Why list columns in an INSERT?

**Answer:** It makes the mapping between each value and its column explicit, and it avoids depending on the table's column order.

### Question 2: Which values need quotes in this example?

**Answer:** Text values such as product name and category use quotes. The integer and decimal values do not.

### Question 3: How do you insert more than one row?

**Answer:** Put multiple value groups after one VALUES keyword, separated by commas.

## Solved exercises

### Exercise 1: Add a $75.50 storage pouch with stock 20

~~~sql
INSERT INTO products (product_id, product_name, category, price, stock)
VALUES (110, 'Storage Pouch', 'Outdoor', 75.50, 20);
~~~

### Exercise 2: Add two office products

~~~sql
INSERT INTO products (product_id, product_name, category, price, stock)
VALUES
    (111, 'Marker Set', 'Stationery', 85.00, 32),
    (112, 'Cable Tray', 'Home', 360.00, 8);
~~~

## Solved coding challenge

Add two products with explicit identifiers, then verify their names, prices, and categories.

~~~sql
INSERT INTO products (product_id, product_name, category, price, stock)
VALUES
    (113, 'Pocket Planner', 'Stationery', 135.00, 16),
    (114, 'Bottle Sleeve', 'Outdoor', 210.00, 6);

SELECT product_name, category, price
FROM products
WHERE product_id IN (113, 114)
ORDER BY product_id;
~~~

The SELECT statement checks exactly the rows created by the challenge.

| [Previous: Exclude Matches with NOT](011-exclude-matches-with-not.md) | [Next: Understand NULL Values](013-understand-null-values.md) |
| --- | ---: |
## References

- [INSERT statement](https://dev.mysql.com/doc/refman/8.4/en/insert.html)

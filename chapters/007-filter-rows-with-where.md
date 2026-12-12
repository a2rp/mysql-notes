| [Previous: Show Unique Values with DISTINCT](show-unique-values-with-distinct.md) | [Next: Sort Query Results](008-sort-query-results.md) |
| --- | ---: |

# 007 - Filter Rows with WHERE

**Course section:** SQL query fundamentals  
**Prerequisites:** Chapters 001 to 006, or familiarity with MySQL tables and basic SELECT queries.  
**Core idea:** WHERE keeps only the rows that satisfy a condition, allowing a query to answer a narrower question.

## Keep only matching rows

Without WHERE, a query reads every row in the table. Add a condition when you need a subset:

~~~sql
SELECT product_name, price
FROM products
WHERE price < 500;
~~~

Only products with a price below 500 appear. The comparison uses each row's price.

Text conditions use quoted values:

~~~sql
SELECT product_name, category
FROM products
WHERE category = 'Stationery';
~~~

Text matching follows the collation configured for the column. Some collations compare text without distinguishing letter case, while others are case-sensitive.

## Compare numbers and text

Common comparison operators include equals (=), not equal (<>, !=), greater than (>), less than (<), and their inclusive forms (>=, <=).

~~~sql
SELECT product_name, stock
FROM products
WHERE stock >= 10;
~~~

~~~sql
SELECT product_name, category
FROM products
WHERE category <> 'Home';
~~~

A condition can use a date or numeric literal too. Numeric values are not enclosed in quotes. Text and date literals are quoted.

## Combine a filter with selected columns

~~~sql
SELECT product_id, product_name, price, stock
FROM products
WHERE price <= 320
ORDER BY price;
~~~

WHERE chooses the rows. ORDER BY controls how the chosen rows are arranged. The next lessons add more ways to combine conditions.

## Be precise with NULL

NULL represents a missing or unknown value. It cannot be tested with = NULL. Use IS NULL or IS NOT NULL:

~~~sql
SELECT product_name
FROM products
WHERE category IS NULL;
~~~

The current products table requires category values, so this query returns no rows. It illustrates the correct test when a nullable column is used.

## Solved review questions

### Question 1: Which products match price < 500?

**Answer:** Field Journal, Graph Notebook, and Canvas Tote in the sample data.

### Question 2: What is the difference between WHERE and ORDER BY?

**Answer:** WHERE filters source rows. ORDER BY arranges the resulting rows.

### Question 3: Is WHERE category = NULL a correct NULL check?

**Answer:** No. Use WHERE category IS NULL.

## Solved exercises

### Exercise 1: Find products with fewer than 10 units

~~~sql
SELECT product_name, stock
FROM products
WHERE stock < 10;
~~~

The result includes Trail Bottle and Canvas Tote.

### Exercise 2: Find products that cost at least 300

~~~sql
SELECT product_name, price
FROM products
WHERE price >= 300;
~~~

The result includes Trail Bottle, Desk Lamp, and Canvas Tote.

## Solved coding challenge

Find products that are priced from 100 through 700, inclusive, and show their name, category, price, and stock.

~~~sql
SELECT product_name, category, price, stock
FROM products
WHERE price >= 100
  AND price <= 700
ORDER BY price;
~~~

This version uses two comparisons. The BETWEEN operator can express the same inclusive range and is covered later.

| [Previous: Show Unique Values with DISTINCT](show-unique-values-with-distinct.md) | [Next: Sort Query Results](008-sort-query-results.md) |
| --- | ---: |
## References

- [SELECT WHERE clause](https://dev.mysql.com/doc/refman/8.4/en/select.html)

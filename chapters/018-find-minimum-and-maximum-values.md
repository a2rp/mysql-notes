| [Previous: Summarize Data with Aggregate Functions](017-summarize-data-with-aggregate-functions.md) | [Next: Find the Largest Value with MAX](019-find-the-largest-value-with-max.md) |
| --- | ---: |

# 018 - Find Minimum and Maximum Values

**Course section:** Querying and changing data  
**Prerequisites:** Chapters 001 to 017, or familiarity with the products practice table.  
**Core idea:** MIN and MAX return the smallest and largest non-NULL values in the selected set.

## Find the endpoints of a range

MIN returns the smallest value and MAX returns the largest:

~~~sql
SELECT
    MIN(price) AS lowest_price,
    MAX(price) AS highest_price
FROM products;
~~~

Both functions ignore NULL values. If no non-NULL input values exist, the result is NULL.

## Find text endpoints

MIN and MAX can also compare text values according to the column's collation:

~~~sql
SELECT
    MIN(product_name) AS first_name,
    MAX(product_name) AS last_name
FROM products;
~~~

These are the first and last values in the database's text sort order. They are not necessarily the earliest and latest records inserted.

## Apply a filter before measuring

~~~sql
SELECT
    MIN(price) AS lowest_stationery_price,
    MAX(price) AS highest_stationery_price
FROM products
WHERE category = 'Stationery';
~~~

Only stationery rows contribute to the two results.

## Find the row that owns the maximum

MAX returns a value, not the complete row that contains it. To retrieve the product name too, use a subquery:

~~~sql
SELECT product_name, price
FROM products
WHERE price = (
    SELECT MAX(price)
    FROM products
);
~~~

If several products share the maximum price, this query returns all of them.

## Solved review questions

### Question 1: Does MAX(price) return the most expensive product's name?

**Answer:** No. It returns only the maximum price. A query or subquery is needed to return matching row details.

### Question 2: What does MIN return when all candidate values are NULL?

**Answer:** NULL.

### Question 3: Are text MIN and MAX based on insertion order?

**Answer:** No. They use the column's comparison order.

## Solved exercises

### Exercise 1: Find the highest stock amount

~~~sql
SELECT MAX(stock) AS highest_stock
FROM products;
~~~

### Exercise 2: Find the least expensive outdoor product

~~~sql
SELECT MIN(price) AS lowest_outdoor_price
FROM products
WHERE category = 'Outdoor';
~~~

## Solved coding challenge

Return every product tied for the lowest price in the Accessories category.

~~~sql
SELECT product_name, category, price
FROM products
WHERE category = 'Accessories'
  AND price = (
      SELECT MIN(price)
      FROM products
      WHERE category = 'Accessories'
  );
~~~

The inner query finds the minimum for Accessories. The outer query returns each matching product row.

| [Previous: Summarize Data with Aggregate Functions](017-summarize-data-with-aggregate-functions.md) | [Next: Find the Largest Value with MAX](019-find-the-largest-value-with-max.md) |
| --- | ---: |
## References

- [MIN() and MAX()](https://dev.mysql.com/doc/refman/8.4/en/aggregate-functions.html)

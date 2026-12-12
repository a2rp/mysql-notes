| [Previous: Find Minimum and Maximum Values](018-018-find-minimum-and-maximum-values.md) | [Next: Count Rows and Values with COUNT](020-count-rows-and-values.md) |
| --- | ---: |

# 019 - Find the Largest Value with MAX

**Course section:** Summaries and text search  
**Prerequisites:** Chapters 001 to 018, or familiarity with the products practice table.  
**Core idea:** MAX returns the greatest non-NULL value in a group of rows.

## Return the greatest value

~~~sql
SELECT MAX(price) AS highest_price
FROM products;
~~~

MAX reads the price values and returns one value. The aggregate does not return the row that contains the price.

Use a filter to find the maximum within one category:

~~~sql
SELECT MAX(price) AS highest_outdoor_price
FROM products
WHERE category = 'Outdoor';
~~~

WHERE limits the input rows before MAX calculates its result.

## Return the row with the maximum

Use a subquery to compare each product price to the greatest price:

~~~sql
SELECT product_id, product_name, price
FROM products
WHERE price = (
    SELECT MAX(price)
    FROM products
);
~~~

If two products tie for the largest price, both rows are returned. If the table has no non-NULL prices, MAX returns NULL and the equality condition returns no matching rows.

## Compare groups

GROUP BY can calculate one maximum per category:

~~~sql
SELECT category, MAX(price) AS top_price
FROM products
GROUP BY category
ORDER BY category;
~~~

Each output row represents a category. A later lesson explains grouping more deeply.

## Solved review questions

### Question 1: Does MAX return a product name?

**Answer:** No. It returns the maximum value of the expression. Use a query with a subquery to return associated row details.

### Question 2: What happens when several rows share the largest price?

**Answer:** A query comparing price to the maximum returns every tied row.

### Question 3: Does WHERE category = 'Outdoor' happen before MAX?

**Answer:** Yes. WHERE filters the rows used by the aggregate.

## Solved exercises

### Exercise 1: Find the maximum stock

~~~sql
SELECT MAX(stock) AS greatest_stock
FROM products;
~~~

### Exercise 2: Find the highest price in Home

~~~sql
SELECT MAX(price) AS highest_home_price
FROM products
WHERE category = 'Home';
~~~

## Solved coding challenge

Find every product with the greatest stock in its own category.

~~~sql
SELECT p.category, p.product_name, p.stock
FROM products AS p
WHERE p.stock = (
    SELECT MAX(p2.stock)
    FROM products AS p2
    WHERE p2.category = p.category
)
ORDER BY p.category, p.product_name;
~~~

The inner query is correlated to the current outer category. Ties are kept.

| [Previous: Find Minimum and Maximum Values](018-018-find-minimum-and-maximum-values.md) | [Next: Count Rows and Values with COUNT](020-count-rows-and-values.md) |
| --- | ---: |
## References

- [MAX() aggregate function](https://dev.mysql.com/doc/refman/8.4/en/aggregate-functions.html#function_max)

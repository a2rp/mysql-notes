| [Previous: Remove Rows with DELETE](015-remove-rows-with-delete.md) | [Next: Summarize Data with Aggregate Functions](017-summarize-data-with-aggregate-functions.md) |
| --- | ---: |

# 016 - Limit Query Results

**Course section:** Querying and changing data  
**Prerequisites:** Chapters 001 to 015, or familiarity with the products practice table.  
**Core idea:** LIMIT caps how many rows a query returns, and OFFSET lets a query skip an initial portion of the ordered result.

## Return only the first few rows

LIMIT sets the maximum number of result rows:

~~~sql
SELECT product_name, price
FROM products
ORDER BY price
LIMIT 3;
~~~

The query sorts first, then returns at most three rows. Without ORDER BY, the chosen rows are not guaranteed to be the same on each run.

## Skip rows with OFFSET

~~~sql
SELECT product_name, price
FROM products
ORDER BY price, product_name
LIMIT 3 OFFSET 2;
~~~

This skips the first two rows of the ordered result and returns up to three rows afterward. This is useful for basic pagination.

MySQL also supports the comma form LIMIT offset, count:

~~~sql
SELECT product_name, price
FROM products
ORDER BY price, product_name
LIMIT 2, 3;
~~~

This also skips two rows and returns the next three. The LIMIT count OFFSET offset form is often easier to read.

## Find the most expensive items

~~~sql
SELECT product_name, price
FROM products
ORDER BY price DESC
LIMIT 2;
~~~

The order is important. ORDER BY chooses which rows are at the top, and LIMIT restricts the number returned.

## Solved review questions

### Question 1: What does LIMIT 4 mean?

**Answer:** Return no more than four rows from the query result.

### Question 2: Why should a limited query use ORDER BY?

**Answer:** Ordering makes it clear which rows count as the first ones.

### Question 3: What does LIMIT 5 OFFSET 10 do?

**Answer:** It skips ten rows and returns up to the next five rows.

## Solved exercises

### Exercise 1: Show the three cheapest products

~~~sql
SELECT product_name, price
FROM products
ORDER BY price, product_name
LIMIT 3;
~~~

### Exercise 2: Show products 4 through 6 in price order

~~~sql
SELECT product_name, price
FROM products
ORDER BY price, product_name
LIMIT 3 OFFSET 3;
~~~

## Solved coding challenge

Return the two most stocked products, with product name and stock. Resolve ties by product name.

~~~sql
SELECT product_name, stock
FROM products
ORDER BY stock DESC, product_name ASC
LIMIT 2;
~~~

The secondary sort makes the result predictable when multiple products have equal stock.

| [Previous: Remove Rows with DELETE](015-remove-rows-with-delete.md) | [Next: Summarize Data with Aggregate Functions](017-summarize-data-with-aggregate-functions.md) |
| --- | ---: |
## References

- [LIMIT clause](https://dev.mysql.com/doc/refman/8.4/en/select.html#limit-optimization)

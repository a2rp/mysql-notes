| [Previous: Filter Rows with WHERE](007-007-filter-rows-with-where.md) | [Next: Combine Conditions with AND](009-combine-filters-with-and.md) |
| --- | ---: |

# 008 - Sort Query Results

**Course section:** Query conditions and data changes  
**Prerequisites:** Chapters 001 to 007, or familiarity with SELECT and WHERE.  
**Core idea:** ORDER BY controls the presentation order of rows without changing how those rows are stored.

## Sort by one column

A table does not promise to return rows in a particular order unless the query requests one. Sort product names alphabetically:

~~~sql
SELECT product_name, price
FROM products
ORDER BY product_name;
~~~

Ascending order is the default. You can write ASC to make that choice explicit:

~~~sql
SELECT product_name, price
FROM products
ORDER BY price ASC;
~~~

## Reverse the order

Use DESC for descending order:

~~~sql
SELECT product_name, price
FROM products
ORDER BY price DESC;
~~~

For text, descending order reverses the collation order. For numbers, it starts with the largest value.

## Add a tie-breaker

When several rows share the same first sort value, add another column:

~~~sql
SELECT product_name, category, price
FROM products
ORDER BY category ASC, price DESC, product_name ASC;
~~~

MySQL sorts by category first. Within each category, it sorts higher prices first. Product names break any remaining ties.

Sort order is separate from selection. This query sorts only products with stock:

~~~sql
SELECT product_name, stock
FROM products
WHERE stock > 0
ORDER BY stock DESC;
~~~

## Solved review questions

### Question 1: What is the default sort direction?

**Answer:** Ascending, equivalent to ASC.

### Question 2: Does ORDER BY change stored row order?

**Answer:** No. It arranges only the query result.

### Question 3: Why list a second sort column?

**Answer:** It provides a predictable order among rows tied on the first column.

## Solved exercises

### Exercise 1: List the least expensive products first

~~~sql
SELECT product_name, price
FROM products
ORDER BY price ASC;
~~~

### Exercise 2: Show products with the most stock first

~~~sql
SELECT product_name, stock
FROM products
ORDER BY stock DESC, product_name ASC;
~~~

The name provides a tie-breaker for equal stock counts.

## Solved coding challenge

Return all products ordered by category, then by price from lowest to highest, then by name.

~~~sql
SELECT product_id, product_name, category, price
FROM products
ORDER BY category ASC, price ASC, product_name ASC;
~~~

The result is deterministic for this dataset because the product name breaks price ties within each category.

| [Previous: Filter Rows with WHERE](007-007-filter-rows-with-where.md) | [Next: Combine Conditions with AND](009-combine-filters-with-and.md) |
| --- | ---: |
## References

- [ORDER BY optimization](https://dev.mysql.com/doc/refman/8.4/en/order-by-optimization.html)

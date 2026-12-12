| [Previous: Choose the Data You Need with SELECT](choose-columns-with-select.md) | [Next: Filter Rows with WHERE](filter-rows-with-where.md) |
| --- | ---: |

# 006 - Show Unique Values with DISTINCT

**Course section:** SQL query fundamentals  
**Prerequisites:** Chapters 001 to 005, or familiarity with MySQL tables and basic SELECT queries.  
**Core idea:** DISTINCT removes duplicate result rows so you can inspect the different values represented in a column or a combination of columns.

## Why repeated results appear

A table can contain many products in the same category. A regular query returns a category value once for every matching product:

~~~sql
SELECT category
FROM products;
~~~

If Stationery appears on multiple product rows, it appears multiple times in this result. Sometimes that is useful. To make a list of different categories, add DISTINCT:

~~~sql
SELECT DISTINCT category
FROM products;
~~~

MySQL returns one row for each distinct category value. The table itself is unchanged.

## DISTINCT can compare multiple columns

When more than one column is selected, DISTINCT removes rows only when the entire selected combination repeats:

~~~sql
SELECT DISTINCT category, stock
FROM products;
~~~

A category can appear more than once if it has different stock values. DISTINCT compares each pair of category and stock values together, not only the first column.

## Sort a distinct list

DISTINCT does not promise alphabetical presentation. Add ORDER BY when the order matters:

~~~sql
SELECT DISTINCT category
FROM products
ORDER BY category;
~~~

This produces a sorted list of categories. Filtering and sorting can also be combined:

~~~sql
SELECT DISTINCT category
FROM products
WHERE stock > 0
ORDER BY category;
~~~

## DISTINCT and COUNT

COUNT(DISTINCT column) counts different non-NULL values. It is useful when you want a number rather than the values themselves:

~~~sql
SELECT COUNT(DISTINCT category) AS category_count
FROM products;
~~~

The output is one row containing the number of distinct categories.

## Solved review questions

### Question 1: Does DISTINCT change or delete table rows?

**Answer:** No. It removes duplicate rows from the query result only.

### Question 2: What does DISTINCT category, stock compare?

**Answer:** It compares the complete pair of values. A repeated category with a different stock count remains a separate result row.

### Question 3: How can the number of different categories be returned?

**Answer:** Use COUNT(DISTINCT category).

## Solved exercises

### Exercise 1: List every category once

~~~sql
SELECT DISTINCT category
FROM products
ORDER BY category;
~~~

### Exercise 2: Count categories that currently have stocked products

~~~sql
SELECT COUNT(DISTINCT category) AS stocked_category_count
FROM products
WHERE stock > 0;
~~~

The WHERE condition is applied to source rows before the distinct category count is calculated.

## Solved coding challenge

Return a sorted list of unique product category and price pairs for products priced below 700.

~~~sql
SELECT DISTINCT category, price
FROM products
WHERE price < 700
ORDER BY category, price;
~~~

Two rows are considered duplicates only when both category and price match.

| [Previous: Choose the Data You Need with SELECT](choose-columns-with-select.md) | [Next: Filter Rows with WHERE](filter-rows-with-where.md) |
| --- | ---: |
## References

- [SELECT DISTINCT](https://dev.mysql.com/doc/refman/8.4/en/select.html#select-distinct)

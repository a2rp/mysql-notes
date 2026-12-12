| [Previous: Sort Query Results](008-sort-query-results.md) | [Next: Match Alternative Filters with OR](010-match-alternative-filters-with-or.md) |
| --- | ---: |

# 009 - Combine Conditions with AND

**Course section:** Query conditions and data changes  
**Prerequisites:** Chapters 001 to 008, or familiarity with SELECT and WHERE.  
**Core idea:** AND keeps a row only when every joined condition evaluates to true.

## Require every condition

A product may need to satisfy more than one rule. For example, find stationery priced below 300:

~~~sql
SELECT product_name, category, price
FROM products
WHERE category = 'Stationery'
  AND price < 300;
~~~

Both comparisons must be true for a row to appear. The sample result includes Field Journal and Graph Notebook.

## Combine numeric boundaries

~~~sql
SELECT product_name, price, stock
FROM products
WHERE price >= 100
  AND price <= 700
  AND stock > 0;
~~~

All three conditions must match. This returns products in the inclusive price range that are currently stocked.

## Use parentheses with mixed conditions

AND has higher precedence than OR in SQL. Parentheses make the intended grouping visible:

~~~sql
SELECT product_name, category, price
FROM products
WHERE (category = 'Stationery' OR category = 'Outdoor')
  AND price < 700;
~~~

This finds either selected category, then applies the price requirement to both. Without parentheses, a mixed AND and OR condition can mean something different than a reader expects.

## Combine a filter with ordering

~~~sql
SELECT product_name, price
FROM products
WHERE stock >= 10
  AND price < 1000
ORDER BY price;
~~~

WHERE determines which rows qualify. ORDER BY sorts those rows.

## Solved review questions

### Question 1: When does a row pass A AND B?

**Answer:** Only when both A and B are true.

### Question 2: Does price <= 700 include exactly 700?

**Answer:** Yes. The less-than-or-equal operator includes its boundary.

### Question 3: Why use parentheses in mixed conditions?

**Answer:** They show the intended grouping and prevent precedence from changing the meaning.

## Solved exercises

### Exercise 1: Find outdoor items with stock

~~~sql
SELECT product_name, stock
FROM products
WHERE category = 'Outdoor'
  AND stock > 0;
~~~

### Exercise 2: Find low-cost stationery that is available

~~~sql
SELECT product_name, price, stock
FROM products
WHERE category = 'Stationery'
  AND price < 250
  AND stock > 0;
~~~

## Solved coding challenge

Find products from Stationery or Home that cost no more than 500 and have at least one unit in stock.

~~~sql
SELECT product_name, category, price, stock
FROM products
WHERE (category = 'Stationery' OR category = 'Home')
  AND price <= 500
  AND stock >= 1
ORDER BY category, price;
~~~

The parentheses ensure the price and stock rules apply to both categories.

| [Previous: Sort Query Results](008-sort-query-results.md) | [Next: Match Alternative Filters with OR](010-match-alternative-filters-with-or.md) |
| --- | ---: |
## References

- [Logical AND operator](https://dev.mysql.com/doc/refman/8.4/en/logical-operators.html)

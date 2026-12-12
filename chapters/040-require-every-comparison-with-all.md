# Chapter 040 - Require Every Comparison with ALL

| [Previous: Compare Values with ANY](./039-compare-values-with-any.md) | [Next: Copy Query Results with INSERT INTO SELECT](./041-copy-query-results-with-insert-into-select.md) |
| --- | ---: |

**Course section:** MySQL queries and relationships
**Prerequisites:** Chapter 039
**Core idea:** Require Every Comparison with ALL with clear queries and practical examples.

## The idea

ALL compares one value with every value returned by a subquery. The condition must hold for all those values.

## Find products more expensive than every Outdoor product

~~~sql
SELECT product_name, price
FROM products
WHERE price > ALL (
  SELECT price
  FROM products
  WHERE category = 'Outdoor'
);
~~~

For a non-empty subquery, price > ALL is equivalent to being greater than the maximum selected price.

## Compare ANY and ALL

- > ANY means greater than at least one returned value.
- > ALL means greater than every returned value.
- < ALL means less than every returned value.

## Empty result and NULL caution

A comparison with ALL over an empty set is true in SQL's set logic. NULL values can cause an unknown result, so subqueries should normally exclude values that should not participate:

~~~sql
WHERE price > ALL (
  SELECT price FROM products
  WHERE category = 'Outdoor' AND price IS NOT NULL
)
~~~

## Questions with answers

1. What does > ALL require? The value must be greater than each returned value.
2. For a non-empty set, what is > ALL equivalent to? Greater than the maximum.
3. Is > ALL weaker or stricter than > ANY? Stricter.

## Exercises with solutions

1. Find students whose score exceeds every score in group B.

~~~sql
SELECT student_name, score
FROM scores
WHERE score > ALL (
  SELECT score FROM scores WHERE group_name = 'B'
);
~~~

2. Find products cheaper than every Home product.

~~~sql
SELECT product_name, price
FROM products
WHERE price < ALL (
  SELECT price FROM products WHERE category = 'Home'
);
~~~

## Coding challenge: premium price comparison

Find products priced higher than all Stationery products and show their name, category, and price.

~~~sql
SELECT product_name, category, price
FROM products
WHERE price > ALL (
  SELECT price FROM products
  WHERE category = 'Stationery'
)
ORDER BY price;
~~~

ALL makes the query compare against every price in the subquery.

| [Previous: Compare Values with ANY](./039-compare-values-with-any.md) | [Next: Copy Query Results with INSERT INTO SELECT](./041-copy-query-results-with-insert-into-select.md) |
| --- | ---: |
## References

- [ALL subqueries](https://dev.mysql.com/doc/refman/8.4/en/all-subqueries.html)

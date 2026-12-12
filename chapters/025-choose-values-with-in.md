# Chapter 025 - Choose Values with IN

| [Previous: Use Wildcards to Match Text](./024-use-wildcards-to-match-text.md) | [Next: Filter Ranges with BETWEEN](./026-filter-ranges-with-between.md) |
| --- | ---: |

**Course section:** MySQL queries and relationships
**Prerequisites:** Chapter 024
**Core idea:** Choose Values with IN with clear queries and practical examples.

## The idea

IN checks whether one value matches any value in a list. It can make several alternatives clearer than a long chain of OR conditions.

## Match a list of categories

~~~sql
SELECT product_name, category, price
FROM products
WHERE category IN ('Stationery', 'Outdoor');
~~~

This is equivalent to checking category = 'Stationery' OR category = 'Outdoor'.

## Exclude listed values

~~~sql
SELECT product_name, category
FROM products
WHERE category NOT IN ('Home', 'Accessories');
~~~

## IN with a subquery

The list can come from another query:

~~~sql
SELECT product_name
FROM products
WHERE category IN (
  SELECT category
  FROM featured_categories
);
~~~

The subquery should return one column. Be cautious when a NOT IN subquery could contain NULL, because NULL affects comparison results. NOT EXISTS is often a safer anti-match pattern.

## Questions with answers

1. Does IN mean every listed value must match? No. A row matches when its value equals at least one item.
2. What is the OR equivalent of category IN ('Home', 'Outdoor')? category = 'Home' OR category = 'Outdoor'.
3. How many columns should an IN subquery return? One.

## Exercises with solutions

1. Find products from Outdoor or Home.

~~~sql
SELECT product_name FROM products
WHERE category IN ('Outdoor', 'Home');
~~~

2. Find products whose category is not Stationery.

~~~sql
SELECT product_name FROM products
WHERE category NOT IN ('Stationery');
~~~

## Coding challenge: selected category stock report

Show products from Outdoor or Accessories that have stock available, ordered by category and name.

~~~sql
SELECT product_name, category, stock
FROM products
WHERE category IN ('Outdoor', 'Accessories')
  AND stock > 0
ORDER BY category, product_name;
~~~

IN keeps the alternatives compact while the stock condition removes unavailable items.

| [Previous: Use Wildcards to Match Text](./024-use-wildcards-to-match-text.md) | [Next: Filter Ranges with BETWEEN](./026-filter-ranges-with-between.md) |
| --- | ---: |
## References

- [IN() operator](https://dev.mysql.com/doc/refman/8.4/en/comparison-operators.html#function_in)

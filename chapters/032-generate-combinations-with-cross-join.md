# Chapter 032 - Generate Combinations with CROSS JOIN

| [Previous: Keep Right-Side Rows with RIGHT JOIN](./031-keep-right-side-rows-with-right-join.md) | [Next: Compare Rows with a Self Join](./033-compare-rows-with-a-self-join.md) |
| --- | ---: |

**Course section:** MySQL queries and relationships
**Prerequisites:** Chapter 031
**Core idea:** Generate Combinations with CROSS JOIN with clear queries and practical examples.

## The idea

CROSS JOIN returns the Cartesian product: every row from the first table paired with every row from the second. If one table has 3 rows and the other has 4, the result has 12 pairs.

## Basic example

~~~sql
SELECT colors.color_name, sizes.size_name
FROM colors
CROSS JOIN sizes
ORDER BY colors.color_name, sizes.size_name;
~~~

This is useful for generating combinations such as available color-size options.

## Control the result

Because the result can grow quickly, filter intentionally:

~~~sql
SELECT colors.color_name, sizes.size_name
FROM colors
CROSS JOIN sizes
WHERE colors.is_available = 1
  AND sizes.is_available = 1;
~~~

A CROSS JOIN has no matching condition. Adding an ON relationship changes the purpose and should generally use the appropriate join type.

## Questions with answers

1. What does CROSS JOIN produce? Every possible pair of rows.
2. How many rows result from 5 by 6 rows? 30.
3. Does CROSS JOIN require ON? No.

## Exercises with solutions

1. Generate every combination of 3 toppings and 2 crusts.

~~~sql
SELECT t.topping_name, c.crust_name
FROM toppings AS t
CROSS JOIN crusts AS c;
~~~

2. Count the combinations created by two tables.

~~~sql
SELECT COUNT(*) AS combination_count
FROM colors
CROSS JOIN sizes;
~~~

## Coding challenge: product option matrix

Generate every available color and size option, ordered by color and size.

~~~sql
SELECT c.color_name, s.size_name
FROM colors AS c
CROSS JOIN sizes AS s
WHERE c.is_available = 1
  AND s.is_available = 1
ORDER BY c.color_name, s.size_name;
~~~

The two availability filters limit which combinations are offered.

| [Previous: Keep Right-Side Rows with RIGHT JOIN](./031-keep-right-side-rows-with-right-join.md) | [Next: Compare Rows with a Self Join](./033-compare-rows-with-a-self-join.md) |
| --- | ---: |
## References

- [CROSS JOIN](https://dev.mysql.com/doc/refman/8.4/en/join.html)

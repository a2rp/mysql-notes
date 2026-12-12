# Chapter 039 - Compare Values with ANY

| [Previous: Test Related Rows with EXISTS](./038-test-related-rows-with-exists.md) | [Next: Require Every Comparison with ALL](./040-require-every-comparison-with-all.md) |
| --- | ---: |

**Course section:** MySQL queries and relationships
**Prerequisites:** Chapter 038
**Core idea:** Compare Values with ANY with clear queries and practical examples.

## The idea

ANY compares one value with the values returned by a subquery. The condition is true if the comparison is true for at least one returned value. SOME is a synonym for ANY in MySQL.

## Find products priced above any Outdoor product

~~~sql
SELECT product_name, price
FROM products
WHERE price > ANY (
  SELECT price
  FROM products
  WHERE category = 'Outdoor'
);
~~~

This means the price is greater than at least one price in the subquery. For a non-empty set of values, price > ANY is equivalent to being greater than the minimum value.

## Other comparisons

~~~sql
-- Less than at least one selected value
WHERE price < ANY (SELECT price FROM products WHERE category = 'Home')

-- Equal to at least one selected value
WHERE price = ANY (SELECT price FROM products WHERE category = 'Outdoor')
~~~

For equality membership, IN is often clearer.

## Empty result and NULL caution

If the subquery returns no rows, an ANY comparison is false. NULL values can make comparisons unknown, so design subqueries to return the intended non-NULL values.

## Questions with answers

1. What does > ANY mean? Greater than at least one value returned.
2. Is ANY the same as ALL? No. ALL requires the comparison to hold for every returned value.
3. What is a synonym for ANY? SOME.

## Exercises with solutions

1. Find scores greater than any score in group B.

~~~sql
SELECT score FROM scores
WHERE score > ANY (
  SELECT score FROM scores WHERE group_name = 'B'
);
~~~

2. Find products with a price equal to any product in the Outdoor category.

~~~sql
SELECT product_name
FROM products
WHERE price = ANY (
  SELECT price FROM products WHERE category = 'Outdoor'
);
~~~

## Coding challenge: beat at least one category price

Find products whose price exceeds at least one Stationery product's price.

~~~sql
SELECT product_name, category, price
FROM products
WHERE price > ANY (
  SELECT price FROM products WHERE category = 'Stationery'
)
ORDER BY price;
~~~

The comparison is existential: one lower Stationery price is enough.

| [Previous: Test Related Rows with EXISTS](./038-test-related-rows-with-exists.md) | [Next: Require Every Comparison with ALL](./040-require-every-comparison-with-all.md) |
| --- | ---: |
## References

- [ANY and SOME subqueries](https://dev.mysql.com/doc/refman/8.4/en/any-in-some-subqueries.html)

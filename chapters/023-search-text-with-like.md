# Chapter 023 - Search Text with LIKE

| [Previous: Calculate Average Values with AVG](./022-calculate-average-values-with-avg.md) | [Next: Use Wildcards to Match Text](./024-use-wildcards-to-match-text.md) |
| --- | ---: |

**Course section:** MySQL queries and filtering
**Prerequisites:** Chapter 022
**Core idea:** Learn to search text with like with clear, reusable queries.

## The idea

LIKE tests whether text matches a pattern. The percent sign (%) stands for zero or more characters. The underscore (_) stands for exactly one character. Pattern matching behavior can depend on the column collation, especially for letter case.

## Starts with, ends with, or contains

~~~sql
-- Names beginning with Trail
SELECT product_name FROM products
WHERE product_name LIKE 'Trail%';

-- Names ending with Book
SELECT product_name FROM products
WHERE product_name LIKE '%Book';

-- Names containing the letters ote
SELECT product_name FROM products
WHERE product_name LIKE '%ote%';
~~~

The percent signs can match an empty sequence, so '%Book' also matches a value that is exactly 'Book'.

## Match a fixed character position

~~~sql
-- A name whose first character is D
SELECT product_name FROM products
WHERE product_name LIKE 'D%';

-- A four-character name beginning with T
SELECT product_name FROM products
WHERE product_name LIKE 'T___';
~~~

Each underscore represents one character.

## Combine with other conditions

~~~sql
SELECT product_name, category, price
FROM products
WHERE product_name LIKE '%a%'
  AND price < 700;
~~~

## Escape wildcard characters

If you need to search for a literal percent or underscore, use ESCAPE to define an escape character:

~~~sql
SELECT message
FROM notices
WHERE message LIKE '%!_%' ESCAPE '!';
~~~

Here, !_ means a literal underscore.

## Common mistakes

- LIKE 'Trail' is an exact pattern; use 'Trail%' for a prefix.
- '%' matches any sequence; '_' matches one character.
- A wildcard is a pattern tool, not a substitute for a safely parameterized application query.
- Case sensitivity can depend on collation.

## Questions with answers

1. Which wildcard matches any number of characters? Percent sign (%).
2. Which wildcard matches exactly one character? Underscore (_).
3. What pattern finds names ending in Lamp? '%Lamp'.

## Exercises with solutions

1. Find product names containing 'a'.

~~~sql
SELECT product_name FROM products
WHERE product_name LIKE '%a%';
~~~

2. Find names beginning with 'G'.

~~~sql
SELECT product_name FROM products
WHERE product_name LIKE 'G%';
~~~

## Coding challenge: low-cost stationery search

Find stationery products whose names contain the letter 'o' and whose price is below 300.

~~~sql
SELECT product_name, price
FROM products
WHERE category = 'Stationery'
  AND product_name LIKE '%o%'
  AND price < 300
ORDER BY price;
~~~

The filter checks category, text pattern, and price, then orders the matches from least expensive.

| [Previous: Calculate Average Values with AVG](./022-calculate-average-values-with-avg.md) | [Next: Use Wildcards to Match Text](./024-use-wildcards-to-match-text.md) |
| --- | ---: |
## References

- [Pattern matching with LIKE](https://dev.mysql.com/doc/refman/8.4/en/string-comparison-functions.html#operator_like)

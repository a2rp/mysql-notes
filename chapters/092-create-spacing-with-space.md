# Chapter 092 - Create Spacing with SPACE

| [Previous: Trim Trailing Spaces with RTRIM](./091-trim-trailing-spaces-with-rtrim.md) | [Next: ## The idea
SPACE(count) returns a string containing count space characters. A zero or negative count returns an empty string.

## Examples
~~~sql
SELECT CONCAT('left', SPACE(3), 'right') AS spaced_text;
SELECT CHAR_LENGTH(SPACE(5)) AS number_of_spaces; -- 5
~~~

Use it for a text-only display:
~~~sql
SELECT CONCAT(product_name, SPACE(2), category) AS inventory_line
FROM products;
~~~
For formatted reports, application-side layout is often more suitable than storing extra spaces in data.

## Questions with answers
1. What does SPACE(4) return? Four space characters.
2. Does SPACE add spaces to a table column? No, it creates an expression.
3. What happens for SPACE(0)? An empty string.

## Exercises with solutions
1. Put two spaces between 'A' and 'B'.
~~~sql
SELECT CONCAT('A', SPACE(2), 'B') AS result;
~~~
2. Verify a six-space result by counting its characters.
~~~sql
SELECT CHAR_LENGTH(SPACE(6)) AS count; -- 6
~~~

## Coding challenge: readable inventory line
Display a product name, three spaces, then its stock quantity.
~~~sql
SELECT CONCAT(product_name, SPACE(3), stock) AS inventory_line
FROM products;
~~~
The spacing is created only in the query output.](./093-compare-strings-with-strcmp.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 091
**Core idea:** Create Spacing with SPACE with practical query examples and solved practice.

undefined

| [Previous: Trim Trailing Spaces with RTRIM](./091-trim-trailing-spaces-with-rtrim.md) | [Next: ## The idea
SPACE(count) returns a string containing count space characters. A zero or negative count returns an empty string.

## Examples
~~~sql
SELECT CONCAT('left', SPACE(3), 'right') AS spaced_text;
SELECT CHAR_LENGTH(SPACE(5)) AS number_of_spaces; -- 5
~~~

Use it for a text-only display:
~~~sql
SELECT CONCAT(product_name, SPACE(2), category) AS inventory_line
FROM products;
~~~
For formatted reports, application-side layout is often more suitable than storing extra spaces in data.

## Questions with answers
1. What does SPACE(4) return? Four space characters.
2. Does SPACE add spaces to a table column? No, it creates an expression.
3. What happens for SPACE(0)? An empty string.

## Exercises with solutions
1. Put two spaces between 'A' and 'B'.
~~~sql
SELECT CONCAT('A', SPACE(2), 'B') AS result;
~~~
2. Verify a six-space result by counting its characters.
~~~sql
SELECT CHAR_LENGTH(SPACE(6)) AS count; -- 6
~~~

## Coding challenge: readable inventory line
Display a product name, three spaces, then its stock quantity.
~~~sql
SELECT CONCAT(product_name, SPACE(3), stock) AS inventory_line
FROM products;
~~~
The spacing is created only in the query output.](./093-compare-strings-with-strcmp.md) |

# Chapter 078 - Take Text from the Left with LEFT

| [Previous: Convert Text to Lowercase with LCASE](./077-convert-text-to-lowercase-with-lcase.md) | [Next: ## The idea
LEFT(text, count) returns the first count characters from the left side of text. If count is zero or negative, the result is an empty string.

## Examples
~~~sql
SELECT LEFT('database', 4) AS prefix; -- data
SELECT LEFT('MySQL', 1) AS first_character; -- M
~~~

Use it with data:
~~~sql
SELECT product_name, LEFT(product_name, 5) AS short_label
FROM products;
~~~

LEFT extracts characters. To get the first bytes, use a binary-aware expression instead of assuming every character is one byte.

## Questions with answers
1. Which side does LEFT read from? The beginning of the string.
2. What does LEFT('hello', 2) return? 'he'.
3. Does it change the stored value? No, it returns an expression.

## Exercises with solutions
1. Return the first three characters of 'Compass'.
~~~sql
SELECT LEFT('Compass', 3) AS prefix; -- Com
~~~
2. Show the first four characters of each product name.
~~~sql
SELECT product_name, LEFT(product_name, 4) AS prefix
FROM products;
~~~

## Coding challenge: category initials
Show each product name and the first two characters of its category.
~~~sql
SELECT product_name, LEFT(category, 2) AS category_prefix
FROM products;
~~~
The function uses the category value for every product row.](./079-count-bytes-with-length.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 077
**Core idea:** Take Text from the Left with LEFT with practical query examples and solved practice.

undefined

| [Previous: Convert Text to Lowercase with LCASE](./077-convert-text-to-lowercase-with-lcase.md) | [Next: ## The idea
LEFT(text, count) returns the first count characters from the left side of text. If count is zero or negative, the result is an empty string.

## Examples
~~~sql
SELECT LEFT('database', 4) AS prefix; -- data
SELECT LEFT('MySQL', 1) AS first_character; -- M
~~~

Use it with data:
~~~sql
SELECT product_name, LEFT(product_name, 5) AS short_label
FROM products;
~~~

LEFT extracts characters. To get the first bytes, use a binary-aware expression instead of assuming every character is one byte.

## Questions with answers
1. Which side does LEFT read from? The beginning of the string.
2. What does LEFT('hello', 2) return? 'he'.
3. Does it change the stored value? No, it returns an expression.

## Exercises with solutions
1. Return the first three characters of 'Compass'.
~~~sql
SELECT LEFT('Compass', 3) AS prefix; -- Com
~~~
2. Show the first four characters of each product name.
~~~sql
SELECT product_name, LEFT(product_name, 4) AS prefix
FROM products;
~~~

## Coding challenge: category initials
Show each product name and the first two characters of its category.
~~~sql
SELECT product_name, LEFT(category, 2) AS category_prefix
FROM products;
~~~
The function uses the category value for every product row.](./079-count-bytes-with-length.md) |

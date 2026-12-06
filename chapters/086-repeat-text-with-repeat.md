# Chapter 086 - Repeat Text with REPEAT

| [Previous: Search with POSITION](./085-search-with-position.md) | [Next: ## The idea
REPEAT(text, count) repeats text count times. A zero or negative count returns an empty string. It returns NULL if an argument is NULL.

## Examples
~~~sql
SELECT REPEAT('ha', 3) AS result; -- hahaha
SELECT REPEAT('-', 8) AS divider; -- --------
SELECT REPEAT('x', 0) AS empty_text;
~~~

Use it to create a simple text bar:
~~~sql
SELECT product_name,
       REPEAT('*', LEAST(stock, 20)) AS stock_bar
FROM products;
~~~
LEAST caps the bar at 20 characters so a large stock count does not create an overly long output.

## Questions with answers
1. What does REPEAT('ab', 2) return? 'abab'.
2. What happens for count 0? An empty string.
3. Does REPEAT update table contents? No.

## Exercises with solutions
1. Create a 5-character equals divider.
~~~sql
SELECT REPEAT('=', 5) AS divider;
~~~
2. Display three dots.
~~~sql
SELECT REPEAT('.', 3) AS ellipsis;
~~~

## Coding challenge: visual stock indicator
Create a bar of at most 10 plus signs for every product.
~~~sql
SELECT product_name,
       REPEAT('+', LEAST(stock, 10)) AS stock_indicator
FROM products
ORDER BY stock DESC;
~~~
The LEAST function protects the display from unbounded repetition.](./087-replace-text-with-replace.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 085
**Core idea:** Repeat Text with REPEAT with practical query examples and solved practice.

undefined

| [Previous: Search with POSITION](./085-search-with-position.md) | [Next: ## The idea
REPEAT(text, count) repeats text count times. A zero or negative count returns an empty string. It returns NULL if an argument is NULL.

## Examples
~~~sql
SELECT REPEAT('ha', 3) AS result; -- hahaha
SELECT REPEAT('-', 8) AS divider; -- --------
SELECT REPEAT('x', 0) AS empty_text;
~~~

Use it to create a simple text bar:
~~~sql
SELECT product_name,
       REPEAT('*', LEAST(stock, 20)) AS stock_bar
FROM products;
~~~
LEAST caps the bar at 20 characters so a large stock count does not create an overly long output.

## Questions with answers
1. What does REPEAT('ab', 2) return? 'abab'.
2. What happens for count 0? An empty string.
3. Does REPEAT update table contents? No.

## Exercises with solutions
1. Create a 5-character equals divider.
~~~sql
SELECT REPEAT('=', 5) AS divider;
~~~
2. Display three dots.
~~~sql
SELECT REPEAT('.', 3) AS ellipsis;
~~~

## Coding challenge: visual stock indicator
Create a bar of at most 10 plus signs for every product.
~~~sql
SELECT product_name,
       REPEAT('+', LEAST(stock, 10)) AS stock_indicator
FROM products
ORDER BY stock DESC;
~~~
The LEAST function protects the display from unbounded repetition.](./087-replace-text-with-replace.md) |

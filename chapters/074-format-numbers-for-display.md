# Chapter 074 - Format Numbers for Display with FORMAT

| [Previous: Search a Comma-Separated List with FIND_IN_SET](./073-search-a-comma-list-with-find-in-set.md) | [Next: ## The idea
FORMAT(number, decimal_places) rounds a number to the requested number of decimal places and returns text with thousands separators. An optional locale controls the separators.

## Examples
~~~sql
SELECT FORMAT(1234567.5, 2) AS formatted; -- 1,234,567.50
SELECT FORMAT(42.7, 0) AS whole_number;  -- 43
~~~
Use it for display, not for numeric calculations, because the result is text.

~~~sql
SELECT product_name, CONCAT('$', FORMAT(price, 2)) AS display_price
FROM products;
~~~

Locale example:
~~~sql
SELECT FORMAT(1234567.5, 2, 'de_DE') AS localized_text;
~~~
Locale names affect decimal and grouping symbols; available locale behavior depends on the server configuration.

## Questions with answers
1. What type of result does FORMAT return? Formatted text.
2. Should FORMAT be applied before numeric sorting? No; sort the original numeric column.
3. What does the second argument control? The number of decimal places.

## Exercises with solutions
1. Show 9876.543 with two decimal places.
~~~sql
SELECT FORMAT(9876.543, 2) AS amount_text;
~~~
2. Display product prices with two decimal digits.
~~~sql
SELECT product_name, FORMAT(price, 2) AS price_text
FROM products;
~~~

## Coding challenge: inventory value report
Display each product's stock value with two decimal places while ordering by the numeric value.
~~~sql
SELECT product_name,
       FORMAT(price * stock, 2) AS stock_value_display
FROM products
ORDER BY price * stock DESC;
~~~
Formatting is for presentation; the ORDER BY expression remains numeric.](./075-replace-text-with-insert.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 073
**Core idea:** Format Numbers for Display with FORMAT with practical query examples and solved practice.

undefined

| [Previous: Search a Comma-Separated List with FIND_IN_SET](./073-search-a-comma-list-with-find-in-set.md) | [Next: ## The idea
FORMAT(number, decimal_places) rounds a number to the requested number of decimal places and returns text with thousands separators. An optional locale controls the separators.

## Examples
~~~sql
SELECT FORMAT(1234567.5, 2) AS formatted; -- 1,234,567.50
SELECT FORMAT(42.7, 0) AS whole_number;  -- 43
~~~
Use it for display, not for numeric calculations, because the result is text.

~~~sql
SELECT product_name, CONCAT('$', FORMAT(price, 2)) AS display_price
FROM products;
~~~

Locale example:
~~~sql
SELECT FORMAT(1234567.5, 2, 'de_DE') AS localized_text;
~~~
Locale names affect decimal and grouping symbols; available locale behavior depends on the server configuration.

## Questions with answers
1. What type of result does FORMAT return? Formatted text.
2. Should FORMAT be applied before numeric sorting? No; sort the original numeric column.
3. What does the second argument control? The number of decimal places.

## Exercises with solutions
1. Show 9876.543 with two decimal places.
~~~sql
SELECT FORMAT(9876.543, 2) AS amount_text;
~~~
2. Display product prices with two decimal digits.
~~~sql
SELECT product_name, FORMAT(price, 2) AS price_text
FROM products;
~~~

## Coding challenge: inventory value report
Display each product's stock value with two decimal places while ordering by the numeric value.
~~~sql
SELECT product_name,
       FORMAT(price * stock, 2) AS stock_value_display
FROM products
ORDER BY price * stock DESC;
~~~
Formatting is for presentation; the ORDER BY expression remains numeric.](./075-replace-text-with-insert.md) |

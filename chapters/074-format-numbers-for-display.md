# Chapter 074 - Format Numbers for Display with FORMAT

| [Previous: Search a Comma-Separated List with FIND_IN_SET](./073-search-a-comma-list-with-find-in-set.md) | [Next: Replace Part of a String with INSERT](./075-replace-text-with-insert.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 073
**Core idea:** Format Numbers for Display with FORMAT with practical query examples and solved practice.

## The idea
FORMAT(number, decimals) rounds a number to the requested decimal places and returns formatted text with grouping separators. An optional locale can change separators.

## Examples
~~~sql
SELECT FORMAT(1234567.5, 2) AS formatted; -- 1,234,567.50
SELECT FORMAT(42.7, 0) AS whole_number; -- 43
SELECT FORMAT(1234567.5, 2, 'de_DE') AS localized_text;
~~~
Locale formatting depends on available server locale behavior.

Use it for display:
~~~sql
SELECT product_name, FORMAT(price, 2) AS price_display
FROM products;
~~~
The result is text, so keep the numeric source column for calculations and numeric sorting.

## Questions with answers
1. What does the second argument control? Decimal places.
2. What type does FORMAT return? Text.
3. Should formatted output be used for numeric sorting? No.

## Exercises with solutions
1. Format 9876.543 to two decimal places.
~~~sql
SELECT FORMAT(9876.543, 2) AS amount_text;
~~~
2. Display each product price with two decimal places.
~~~sql
SELECT product_name, FORMAT(price, 2) AS price_text
FROM products;
~~~

## Coding challenge: inventory value report
~~~sql
SELECT product_name,
       FORMAT(price * stock, 2) AS stock_value_display
FROM products
ORDER BY price * stock DESC;
~~~
The output is formatted text while sorting still uses the numeric expression.

| [Previous: Search a Comma-Separated List with FIND_IN_SET](./073-search-a-comma-list-with-find-in-set.md) | [Next: Replace Part of a String with INSERT](./075-replace-text-with-insert.md) |
## References

- [FORMAT() function](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html#function_format)

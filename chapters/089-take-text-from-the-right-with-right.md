# Chapter 089 - Take Text from the Right with RIGHT

| [Previous: Reverse Text with REVERSE](./088-reverse-text-with-reverse.md) | [Next: ## The idea
RIGHT(text, count) returns the final count characters from the right side of text.

## Examples
~~~sql
SELECT RIGHT('database', 4) AS suffix; -- base
SELECT RIGHT('INV-0042', 4) AS sequence_part; -- 0042
~~~

Use it to inspect product labels:
~~~sql
SELECT product_name, RIGHT(product_name, 3) AS final_characters
FROM products;
~~~

A count of zero or less returns an empty string. If count exceeds the string length, the whole string is returned.

## Questions with answers
1. Which end does RIGHT use? The end/right side of the text.
2. What does RIGHT('hello', 2) return? 'lo'.
3. Does it modify the source column? No.

## Exercises with solutions
1. Return the final four characters of 'ABCD1234'.
~~~sql
SELECT RIGHT('ABCD1234', 4); -- 1234
~~~
2. Show the final two characters of each postal code.
~~~sql
SELECT postal_code, RIGHT(postal_code, 2) AS suffix
FROM addresses;
~~~

## Coding challenge: inspect SKU endings
Show each SKU and its final three characters, ordered by SKU.
~~~sql
SELECT sku, RIGHT(sku, 3) AS sku_suffix
FROM inventory_items
ORDER BY sku;
~~~
The suffix can help inspect a consistent code format, but should not replace a proper key.](./090-pad-text-on-the-right-with-rpad.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 088
**Core idea:** Take Text from the Right with RIGHT with practical query examples and solved practice.

undefined

| [Previous: Reverse Text with REVERSE](./088-reverse-text-with-reverse.md) | [Next: ## The idea
RIGHT(text, count) returns the final count characters from the right side of text.

## Examples
~~~sql
SELECT RIGHT('database', 4) AS suffix; -- base
SELECT RIGHT('INV-0042', 4) AS sequence_part; -- 0042
~~~

Use it to inspect product labels:
~~~sql
SELECT product_name, RIGHT(product_name, 3) AS final_characters
FROM products;
~~~

A count of zero or less returns an empty string. If count exceeds the string length, the whole string is returned.

## Questions with answers
1. Which end does RIGHT use? The end/right side of the text.
2. What does RIGHT('hello', 2) return? 'lo'.
3. Does it modify the source column? No.

## Exercises with solutions
1. Return the final four characters of 'ABCD1234'.
~~~sql
SELECT RIGHT('ABCD1234', 4); -- 1234
~~~
2. Show the final two characters of each postal code.
~~~sql
SELECT postal_code, RIGHT(postal_code, 2) AS suffix
FROM addresses;
~~~

## Coding challenge: inspect SKU endings
Show each SKU and its final three characters, ordered by SKU.
~~~sql
SELECT sku, RIGHT(sku, 3) AS sku_suffix
FROM inventory_items
ORDER BY sku;
~~~
The suffix can help inspect a consistent code format, but should not replace a proper key.](./090-pad-text-on-the-right-with-rpad.md) |

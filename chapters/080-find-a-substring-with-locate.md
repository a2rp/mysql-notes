# Chapter 080 - Find a Substring with LOCATE

| [Previous: Count Bytes with LENGTH](./079-count-bytes-with-length.md) | [Next: ## The idea
LOCATE(needle, text) returns the 1-based position of needle in text, or 0 when it is absent. An optional third argument gives a starting position.

## Examples
~~~sql
SELECT LOCATE('SQL', 'Learn SQL now'); -- 7
SELECT LOCATE('a', 'banana', 3); -- 4
SELECT LOCATE('xyz', 'banana'); -- 0
~~~

Search a product column:
~~~sql
SELECT product_name, LOCATE('o', product_name) AS first_o
FROM products;
~~~
The search comparison follows the string's collation behavior.

## LOCATE and INSTR
LOCATE(needle, text) puts the searched value first. INSTR(text, needle) reverses the argument order.

## Questions with answers
1. Is the result position 0-based? No, the first character is position 1.
2. What does 0 mean? No occurrence was found.
3. What does the optional start position change? It chooses where searching begins.

## Exercises with solutions
1. Find 'SQL' in 'MySQL guide'.
~~~sql
SELECT LOCATE('SQL', 'MySQL guide'); -- 3
~~~
2. Find the first dash in a code.
~~~sql
SELECT LOCATE('-', 'AB-109') AS dash_position; -- 3
~~~

## Coding challenge: find a separator after the prefix
Return codes with a colon and its position, searching from character 2.
~~~sql
SELECT code, LOCATE(':', code, 2) AS colon_position
FROM inventory_codes
WHERE LOCATE(':', code, 2) > 0;
~~~
The start position avoids treating a leading character as the separator.](./081-convert-text-with-lower.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 079
**Core idea:** Find a Substring with LOCATE with practical query examples and solved practice.

undefined

| [Previous: Count Bytes with LENGTH](./079-count-bytes-with-length.md) | [Next: ## The idea
LOCATE(needle, text) returns the 1-based position of needle in text, or 0 when it is absent. An optional third argument gives a starting position.

## Examples
~~~sql
SELECT LOCATE('SQL', 'Learn SQL now'); -- 7
SELECT LOCATE('a', 'banana', 3); -- 4
SELECT LOCATE('xyz', 'banana'); -- 0
~~~

Search a product column:
~~~sql
SELECT product_name, LOCATE('o', product_name) AS first_o
FROM products;
~~~
The search comparison follows the string's collation behavior.

## LOCATE and INSTR
LOCATE(needle, text) puts the searched value first. INSTR(text, needle) reverses the argument order.

## Questions with answers
1. Is the result position 0-based? No, the first character is position 1.
2. What does 0 mean? No occurrence was found.
3. What does the optional start position change? It chooses where searching begins.

## Exercises with solutions
1. Find 'SQL' in 'MySQL guide'.
~~~sql
SELECT LOCATE('SQL', 'MySQL guide'); -- 3
~~~
2. Find the first dash in a code.
~~~sql
SELECT LOCATE('-', 'AB-109') AS dash_position; -- 3
~~~

## Coding challenge: find a separator after the prefix
Return codes with a colon and its position, searching from character 2.
~~~sql
SELECT code, LOCATE(':', code, 2) AS colon_position
FROM inventory_codes
WHERE LOCATE(':', code, 2) > 0;
~~~
The start position avoids treating a leading character as the separator.](./081-convert-text-with-lower.md) |

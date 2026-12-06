# Chapter 094 - Extract Text with SUBSTR

| [Previous: Compare Strings with STRCMP](./093-compare-strings-with-strcmp.md) | [Next: ## The idea
SUBSTR(text, position, length) extracts part of a string. SUBSTR() is a synonym for SUBSTRING(). Positions start at 1; a negative position counts backward from the end.

## Examples
~~~sql
SELECT SUBSTR('database', 1, 4) AS start_piece; -- data
SELECT SUBSTR('database', 5) AS ending; -- base
SELECT SUBSTR('database', -4, 2) AS piece; -- ba
~~~

Extract a fixed section of a code:
~~~sql
SELECT SUBSTR('ORD-2026-091', 5, 4) AS year_value; -- 2026
~~~

## Questions with answers
1. What is the first position? 1.
2. What does a negative position mean? Count the starting position from the end of the string.
3. Is SUBSTR different from SUBSTRING? No, they are synonyms.

## Exercises with solutions
1. Extract 'SQL' from 'MySQL guide'.
~~~sql
SELECT SUBSTR('MySQL guide', 3, 3); -- SQL
~~~
2. Return the final three characters of a product code.
~~~sql
SELECT SUBSTR(product_code, -3, 3)
FROM product_codes;
~~~

## Coding challenge: split a fixed prefix code
For IDs formatted as 'CAT-1234', return the category prefix.
~~~sql
SELECT item_code, SUBSTR(item_code, 1, 3) AS category_prefix
FROM inventory_codes;
~~~
This relies on a consistent three-character prefix format.](./095-extract-text-with-substring.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 093
**Core idea:** Extract Text with SUBSTR with practical query examples and solved practice.

undefined

| [Previous: Compare Strings with STRCMP](./093-compare-strings-with-strcmp.md) | [Next: ## The idea
SUBSTR(text, position, length) extracts part of a string. SUBSTR() is a synonym for SUBSTRING(). Positions start at 1; a negative position counts backward from the end.

## Examples
~~~sql
SELECT SUBSTR('database', 1, 4) AS start_piece; -- data
SELECT SUBSTR('database', 5) AS ending; -- base
SELECT SUBSTR('database', -4, 2) AS piece; -- ba
~~~

Extract a fixed section of a code:
~~~sql
SELECT SUBSTR('ORD-2026-091', 5, 4) AS year_value; -- 2026
~~~

## Questions with answers
1. What is the first position? 1.
2. What does a negative position mean? Count the starting position from the end of the string.
3. Is SUBSTR different from SUBSTRING? No, they are synonyms.

## Exercises with solutions
1. Extract 'SQL' from 'MySQL guide'.
~~~sql
SELECT SUBSTR('MySQL guide', 3, 3); -- SQL
~~~
2. Return the final three characters of a product code.
~~~sql
SELECT SUBSTR(product_code, -3, 3)
FROM product_codes;
~~~

## Coding challenge: split a fixed prefix code
For IDs formatted as 'CAT-1234', return the category prefix.
~~~sql
SELECT item_code, SUBSTR(item_code, 1, 3) AS category_prefix
FROM inventory_codes;
~~~
This relies on a consistent three-character prefix format.](./095-extract-text-with-substring.md) |

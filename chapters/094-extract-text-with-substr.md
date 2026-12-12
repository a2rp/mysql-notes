# Chapter 094 - Extract Text with SUBSTR

| [Previous: Compare Strings with STRCMP](./093-compare-strings-with-strcmp.md) | [Next: Extract Text with SUBSTRING](./095-extract-text-with-substring.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 093
**Core idea:** Extract Text with SUBSTR with practical query examples and solved practice.

## The idea
SUBSTR(text, position, length) extracts part of a string. It is a synonym for SUBSTRING(). Positions begin at 1; negative positions count backward from the end.

## Examples
~~~sql
SELECT SUBSTR('database', 1, 4); -- data
SELECT SUBSTR('database', 5); -- base
SELECT SUBSTR('database', -4, 2); -- ba
~~~
Extract a section from a consistent code:
~~~sql
SELECT SUBSTR('ORD-2026-091', 5, 4) AS year_part;
~~~

## Questions with answers
1. What is the first character's position? 1.
2. What does a negative position mean? Count from the end.
3. Is SUBSTR distinct from SUBSTRING? They are synonyms.

## Exercises with solutions
1. Extract SQL from 'MySQL guide'.
~~~sql
SELECT SUBSTR('MySQL guide', 3, 3); -- SQL
~~~
2. Return the last three characters of a code.
~~~sql
SELECT SUBSTR(product_code, -3, 3)
FROM product_codes;
~~~

## Coding challenge: parse a fixed code
~~~sql
SELECT item_code, SUBSTR(item_code, 1, 3) AS category_prefix
FROM inventory_codes;
~~~
The example assumes the code begins with a three-character category prefix.

| [Previous: Compare Strings with STRCMP](./093-compare-strings-with-strcmp.md) | [Next: Extract Text with SUBSTRING](./095-extract-text-with-substring.md) |
## References

- [SUBSTR() function](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html#function_substr)

# Chapter 076 - Find Substrings with INSTR

| [Previous: Replace Part of a String with INSERT](./075-replace-text-with-insert.md) | [Next: Convert Text to Lowercase with LCASE](./077-convert-text-to-lowercase-with-lcase.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 075
**Core idea:** Find Substrings with INSTR with practical query examples and solved practice.

## The idea
INSTR(text, substring) returns the 1-based position of the first occurrence of substring. It returns 0 when no match exists.

## Examples
~~~sql
SELECT INSTR('database', 'base') AS position; -- 5
SELECT INSTR('database', 'table') AS position; -- 0
~~~
Filter rows containing a word:
~~~sql
SELECT product_name
FROM products
WHERE INSTR(product_name, 'Desk') > 0;
~~~
The search follows applicable string comparison rules.

## Questions with answers
1. What does 0 mean? The substring was not found.
2. Which argument comes first? The larger text, then the substring.
3. Does position begin at 0? No, it begins at 1.

## Exercises with solutions
1. Find 'SQL' in 'Learn SQL today'.
~~~sql
SELECT INSTR('Learn SQL today', 'SQL'); -- 7
~~~
2. Select product names containing 'Book'.
~~~sql
SELECT product_name FROM products
WHERE INSTR(product_name, 'Book') > 0;
~~~

## Coding challenge: locate code separators
~~~sql
SELECT code, INSTR(code, '-') AS dash_position
FROM inventory_codes
WHERE INSTR(code, '-') > 0;
~~~
The filter keeps only records with a dash.

| [Previous: Replace Part of a String with INSERT](./075-replace-text-with-insert.md) | [Next: Convert Text to Lowercase with LCASE](./077-convert-text-to-lowercase-with-lcase.md) |
## References

- [INSTR() function](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html#function_instr)

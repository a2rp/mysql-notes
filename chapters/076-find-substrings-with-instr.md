# Chapter 076 - Find Substrings with INSTR

| [Previous: Replace Part of a String with INSERT](./075-replace-text-with-insert.md) | [Next: ## The idea
INSTR(string, substring) returns the 1-based position of the first occurrence of substring inside string. It returns 0 when no match is found.

## Examples
~~~sql
SELECT INSTR('database', 'base') AS position; -- 5
SELECT INSTR('database', 'table') AS position; -- 0
~~~

Search a column:
~~~sql
SELECT product_name
FROM products
WHERE INSTR(product_name, 'Desk') > 0;
~~~
Matching behavior can depend on the collation. INSTR uses the argument order string first, substring second.

## Questions with answers
1. What is the first character position? 1.
2. What does 0 indicate? The substring was not found.
3. Which argument comes first? The larger string, then the substring to search for.

## Exercises with solutions
1. Find 'SQL' in 'Learn SQL today'.
~~~sql
SELECT INSTR('Learn SQL today', 'SQL') AS position; -- 7
~~~
2. Select product names containing 'Book'.
~~~sql
SELECT product_name
FROM products
WHERE INSTR(product_name, 'Book') > 0;
~~~

## Coding challenge: locate a separator
Return codes containing a dash and the dash's character position.
~~~sql
SELECT code, INSTR(code, '-') AS dash_position
FROM inventory_codes
WHERE INSTR(code, '-') > 0;
~~~
The WHERE clause removes rows without a dash, so every result has a positive position.](./077-convert-text-to-lowercase-with-lcase.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 075
**Core idea:** Find Substrings with INSTR with practical query examples and solved practice.

undefined

| [Previous: Replace Part of a String with INSERT](./075-replace-text-with-insert.md) | [Next: ## The idea
INSTR(string, substring) returns the 1-based position of the first occurrence of substring inside string. It returns 0 when no match is found.

## Examples
~~~sql
SELECT INSTR('database', 'base') AS position; -- 5
SELECT INSTR('database', 'table') AS position; -- 0
~~~

Search a column:
~~~sql
SELECT product_name
FROM products
WHERE INSTR(product_name, 'Desk') > 0;
~~~
Matching behavior can depend on the collation. INSTR uses the argument order string first, substring second.

## Questions with answers
1. What is the first character position? 1.
2. What does 0 indicate? The substring was not found.
3. Which argument comes first? The larger string, then the substring to search for.

## Exercises with solutions
1. Find 'SQL' in 'Learn SQL today'.
~~~sql
SELECT INSTR('Learn SQL today', 'SQL') AS position; -- 7
~~~
2. Select product names containing 'Book'.
~~~sql
SELECT product_name
FROM products
WHERE INSTR(product_name, 'Book') > 0;
~~~

## Coding challenge: locate a separator
Return codes containing a dash and the dash's character position.
~~~sql
SELECT code, INSTR(code, '-') AS dash_position
FROM inventory_codes
WHERE INSTR(code, '-') > 0;
~~~
The WHERE clause removes rows without a dash, so every result has a positive position.](./077-convert-text-to-lowercase-with-lcase.md) |

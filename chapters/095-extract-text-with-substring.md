# Chapter 095 - Extract Text with SUBSTRING

| [Previous: Extract Text with SUBSTR](./094-extract-text-with-substr.md) | [Next: ## The idea
SUBSTRING(text, position, length) returns part of a string. Its starting position is 1-based. A negative starting position counts from the end. SUBSTRING() also supports a FROM/FOR form.

## Examples
~~~sql
SELECT SUBSTRING('database', 2, 3) AS piece; -- ata
SELECT SUBSTRING('database', 5) AS ending; -- base
SELECT SUBSTRING('database', FROM 5 FOR 2) AS piece; -- ba
~~~

Extract data from a consistent code:
~~~sql
SELECT SUBSTRING('INV-2026-0042', 5, 4) AS year_part;
~~~

## Questions with answers
1. Does indexing begin at 0 or 1? 1.
2. How can the remainder from a position be returned? Omit the length.
3. What does a negative starting position do? Counts backward from the end.

## Exercises with solutions
1. Extract four characters from position 3 in 'ABCDEFGHI'.
~~~sql
SELECT SUBSTRING('ABCDEFGHI', 3, 4); -- CDEF
~~~
2. Return the final two characters.
~~~sql
SELECT SUBSTRING('AB1234', -2); -- 34
~~~

## Coding challenge: extract a year from an order code
For a code formatted as 'ORD-YYYY-NNNN', return the four year characters.
~~~sql
SELECT SUBSTRING('ORD-2026-0912', 5, 4) AS order_year;
~~~
A fixed position works only when every code follows the same format.](./096-split-text-with-substring-index.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 094
**Core idea:** Extract Text with SUBSTRING with practical query examples and solved practice.

undefined

| [Previous: Extract Text with SUBSTR](./094-extract-text-with-substr.md) | [Next: ## The idea
SUBSTRING(text, position, length) returns part of a string. Its starting position is 1-based. A negative starting position counts from the end. SUBSTRING() also supports a FROM/FOR form.

## Examples
~~~sql
SELECT SUBSTRING('database', 2, 3) AS piece; -- ata
SELECT SUBSTRING('database', 5) AS ending; -- base
SELECT SUBSTRING('database', FROM 5 FOR 2) AS piece; -- ba
~~~

Extract data from a consistent code:
~~~sql
SELECT SUBSTRING('INV-2026-0042', 5, 4) AS year_part;
~~~

## Questions with answers
1. Does indexing begin at 0 or 1? 1.
2. How can the remainder from a position be returned? Omit the length.
3. What does a negative starting position do? Counts backward from the end.

## Exercises with solutions
1. Extract four characters from position 3 in 'ABCDEFGHI'.
~~~sql
SELECT SUBSTRING('ABCDEFGHI', 3, 4); -- CDEF
~~~
2. Return the final two characters.
~~~sql
SELECT SUBSTRING('AB1234', -2); -- 34
~~~

## Coding challenge: extract a year from an order code
For a code formatted as 'ORD-YYYY-NNNN', return the four year characters.
~~~sql
SELECT SUBSTRING('ORD-2026-0912', 5, 4) AS order_year;
~~~
A fixed position works only when every code follows the same format.](./096-split-text-with-substring-index.md) |

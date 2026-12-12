# Chapter 095 - Extract Text with SUBSTRING

| [Previous: Extract Text with SUBSTR](./094-extract-text-with-substr.md) | [Next: Split Text with SUBSTRING_INDEX](./096-split-text-with-substring-index.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 094
**Core idea:** Extract Text with SUBSTRING with practical query examples and solved practice.

## The idea
SUBSTRING(text, position, length) extracts part of a string. Positions start at 1; a negative position counts from the end. The FROM/FOR syntax is an alternative form.

## Examples
~~~sql
SELECT SUBSTRING('database', 2, 3) AS piece; -- ata
SELECT SUBSTRING('database', 5) AS ending; -- base
SELECT SUBSTRING('database' FROM 5 FOR 2) AS piece; -- ba
~~~
Extract fields from a fixed-format code:
~~~sql
SELECT SUBSTRING('INV-2026-0042', 5, 4) AS year_part;
~~~

## Questions with answers
1. Does indexing start at zero? No, it starts at 1.
2. What does a negative start position mean? Count backward from the end.
3. How do you return the remainder from a start position? Omit the length.

## Exercises with solutions
1. Extract four characters from position 3.
~~~sql
SELECT SUBSTRING('ABCDEFGHI', 3, 4); -- CDEF
~~~
2. Return the final two characters.
~~~sql
SELECT SUBSTRING('AB1234', -2); -- 34
~~~

## Coding challenge: parse an order code
~~~sql
SELECT SUBSTRING('ORD-2026-0912', 5, 4) AS order_year;
~~~
This assumes the code uses the same fixed positions every time.

| [Previous: Extract Text with SUBSTR](./094-extract-text-with-substr.md) | [Next: Split Text with SUBSTRING_INDEX](./096-split-text-with-substring-index.md) |
## References

- [SUBSTRING() function](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html#function_substring)

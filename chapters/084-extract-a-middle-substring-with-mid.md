# Chapter 084 - Extract a Middle Substring with MID

| [Previous: Trim Leading Spaces with LTRIM](./083-trim-left-spaces-with-ltrim.md) | [Next: ## The idea
MID(text, position, length) extracts a substring. MID() is a synonym for SUBSTRING(). Positions start at 1; negative positions count backward from the end.

## Examples
~~~sql
SELECT MID('database', 2, 3) AS piece; -- ata
SELECT MID('database', -4, 3) AS piece; -- bas
~~~

Extract part of a code:
~~~sql
SELECT MID('SKU-2026-041', 5, 4) AS year_part; -- 2026
~~~

If length is omitted in the compatible two-argument form, the remainder from position is returned:
~~~sql
SELECT MID('database', 5) AS ending; -- base
~~~

## Questions with answers
1. What does the second argument mean? Starting position, beginning at 1.
2. What is MID's relation to SUBSTRING? They are synonyms.
3. Can a negative position count from the end? Yes.

## Exercises with solutions
1. Extract 'SQL' from 'MySQL' starting at position 3.
~~~sql
SELECT MID('MySQL', 3, 3); -- SQL
~~~
2. Extract the final two characters of a code.
~~~sql
SELECT MID('ABCD', -2, 2); -- CD
~~~

## Coding challenge: parse a fixed-width code
From a value formatted as 3 letters, a dash, then 4 digits, return the digit portion.
~~~sql
SELECT MID('SKU-2048', 5, 4) AS numeric_part;
~~~
Use the same start position only when the code format is consistently fixed-width.](./085-search-with-position.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 083
**Core idea:** Extract a Middle Substring with MID with practical query examples and solved practice.

undefined

| [Previous: Trim Leading Spaces with LTRIM](./083-trim-left-spaces-with-ltrim.md) | [Next: ## The idea
MID(text, position, length) extracts a substring. MID() is a synonym for SUBSTRING(). Positions start at 1; negative positions count backward from the end.

## Examples
~~~sql
SELECT MID('database', 2, 3) AS piece; -- ata
SELECT MID('database', -4, 3) AS piece; -- bas
~~~

Extract part of a code:
~~~sql
SELECT MID('SKU-2026-041', 5, 4) AS year_part; -- 2026
~~~

If length is omitted in the compatible two-argument form, the remainder from position is returned:
~~~sql
SELECT MID('database', 5) AS ending; -- base
~~~

## Questions with answers
1. What does the second argument mean? Starting position, beginning at 1.
2. What is MID's relation to SUBSTRING? They are synonyms.
3. Can a negative position count from the end? Yes.

## Exercises with solutions
1. Extract 'SQL' from 'MySQL' starting at position 3.
~~~sql
SELECT MID('MySQL', 3, 3); -- SQL
~~~
2. Extract the final two characters of a code.
~~~sql
SELECT MID('ABCD', -2, 2); -- CD
~~~

## Coding challenge: parse a fixed-width code
From a value formatted as 3 letters, a dash, then 4 digits, return the digit portion.
~~~sql
SELECT MID('SKU-2048', 5, 4) AS numeric_part;
~~~
Use the same start position only when the code format is consistently fixed-width.](./085-search-with-position.md) |

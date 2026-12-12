# Chapter 084 - Extract a Middle Substring with MID

| [Previous: Trim Leading Spaces with LTRIM](./083-trim-left-spaces-with-ltrim.md) | [Next: Search with POSITION](./085-search-with-position.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 083
**Core idea:** Extract a Middle Substring with MID with practical query examples and solved practice.

## The idea
MID(text, position, length) extracts part of a string. MID() is a synonym for SUBSTRING(). Positions begin at 1; a negative position counts backward from the end.

## Examples
~~~sql
SELECT MID('database', 2, 3); -- ata
SELECT MID('database', -4, 3); -- bas
SELECT MID('database', 5); -- base
~~~
Extract a fixed section from a consistently formatted code:
~~~sql
SELECT MID('SKU-2026-041', 5, 4) AS year_part;
~~~

## Questions with answers
1. What does position mean? The starting character, beginning at 1.
2. What does a negative position do? Counts from the end.
3. Is MID different from SUBSTRING? No.

## Exercises with solutions
1. Extract 'SQL' from 'MySQL' starting at position 3.
~~~sql
SELECT MID('MySQL', 3, 3); -- SQL
~~~
2. Return the final two characters.
~~~sql
SELECT MID('ABCD', -2, 2); -- CD
~~~

## Coding challenge: parse a fixed-width code
~~~sql
SELECT MID('SKU-2048', 5, 4) AS numeric_part;
~~~
This position is correct for codes with a consistent format.

| [Previous: Trim Leading Spaces with LTRIM](./083-trim-left-spaces-with-ltrim.md) | [Next: Search with POSITION](./085-search-with-position.md) |
## References

- [MID() function](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html#function_mid)

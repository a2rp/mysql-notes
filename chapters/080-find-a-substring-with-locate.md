# Chapter 080 - Find a Substring with LOCATE

| [Previous: Count Bytes with LENGTH](./079-count-bytes-with-length.md) | [Next: Convert Text to Lowercase with LOWER](./081-convert-text-with-lower.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 079
**Core idea:** Find a Substring with LOCATE with practical query examples and solved practice.

## The idea
LOCATE(needle, text) returns the 1-based position of needle inside text, or 0 if absent. An optional third argument specifies where to begin searching.

## Examples
~~~sql
SELECT LOCATE('SQL', 'Learn SQL now'); -- 7
SELECT LOCATE('a', 'banana', 3); -- 4
SELECT LOCATE('xyz', 'banana'); -- 0
~~~
The argument order differs from INSTR:
~~~sql
SELECT LOCATE('base', 'database');
SELECT INSTR('database', 'base');
~~~

## Questions with answers
1. What does 0 mean? No match.
2. What is the first position? 1.
3. What does the optional third argument do? Sets a starting position.

## Exercises with solutions
1. Find 'SQL' in 'MySQL guide'.
~~~sql
SELECT LOCATE('SQL', 'MySQL guide'); -- 3
~~~
2. Find the dash in 'AB-109'.
~~~sql
SELECT LOCATE('-', 'AB-109'); -- 3
~~~

## Coding challenge: find a separator after a prefix
~~~sql
SELECT code, LOCATE(':', code, 2) AS colon_position
FROM inventory_codes
WHERE LOCATE(':', code, 2) > 0;
~~~
Search begins at character 2, and rows without a colon are excluded.

| [Previous: Count Bytes with LENGTH](./079-count-bytes-with-length.md) | [Next: Convert Text to Lowercase with LOWER](./081-convert-text-with-lower.md) |
## References

- [LOCATE() function](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html#function_locate)

# Chapter 075 - Replace Part of a String with INSERT

| [Previous: Format Numbers for Display with FORMAT](./074-format-numbers-for-display.md) | [Next: Find Substrings with INSTR](./076-find-substrings-with-instr.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 074
**Core idea:** Replace Part of a String with INSERT with practical query examples and solved practice.

## The idea
The string function INSERT(original, position, length, replacement) replaces length characters starting at the 1-based position. It returns a string; it does not insert a table row.

## Examples
~~~sql
SELECT INSERT('abcdef', 3, 2, 'XY') AS result; -- abXYef
SELECT INSERT('MySQL', 1, 2, 'Post') AS result; -- PostSQL
SELECT INSERT('SKU-998', 1, 3, 'NEW') AS code;
~~~
A position beyond the end leaves the original string unchanged. The replacement can have a different length from the removed segment.

Do not confuse this function with the INSERT INTO statement:
~~~sql
SELECT INSERT('ABCDE', 2, 2, 'xy'); -- AxyDE
~~~

## Questions with answers
1. Does the position start at zero? No, it starts at 1.
2. What does the length argument mean? The number of original characters to replace.
3. Does SELECT INSERT update the source column? No.

## Exercises with solutions
1. Replace characters 2 and 3 in 'ABCDE' with 'xy'.
~~~sql
SELECT INSERT('ABCDE', 2, 2, 'xy'); -- AxyDE
~~~
2. Replace the first three characters of a code.
~~~sql
SELECT INSERT('SKU-998', 1, 3, 'NEW') AS updated_code;
~~~

## Coding challenge: mask a visible identifier
~~~sql
SELECT INSERT('reader@example.test', 1, 5, '*****') AS masked_text;
~~~
This changes query output only; sensitive information should still be protected at the application and access-control layers.

| [Previous: Format Numbers for Display with FORMAT](./074-format-numbers-for-display.md) | [Next: Find Substrings with INSTR](./076-find-substrings-with-instr.md) |
## References

- [INSERT() string function](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html#function_insert)

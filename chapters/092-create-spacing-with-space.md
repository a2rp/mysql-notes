# Chapter 092 - Create Spacing with SPACE

| [Previous: Trim Trailing Spaces with RTRIM](./091-trim-trailing-spaces-with-rtrim.md) | [Next: Compare Strings with STRCMP](./093-compare-strings-with-strcmp.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 091
**Core idea:** Create Spacing with SPACE with practical query examples and solved practice.

## The idea
SPACE(count) returns count space characters. A count of zero or less returns an empty string.

## Examples
~~~sql
SELECT CONCAT('left', SPACE(3), 'right') AS spaced_text;
SELECT CHAR_LENGTH(SPACE(5)) AS number_of_spaces; -- 5
~~~
Build a plain-text line:
~~~sql
SELECT CONCAT(product_name, SPACE(2), category) AS inventory_line
FROM products;
~~~

## Questions with answers
1. What does SPACE(4) return? Four space characters.
2. What does SPACE(0) return? Empty text.
3. Does it save spaces into a column? No.

## Exercises with solutions
1. Put two spaces between A and B.
~~~sql
SELECT CONCAT('A', SPACE(2), 'B');
~~~
2. Count six spaces.
~~~sql
SELECT CHAR_LENGTH(SPACE(6)); -- 6
~~~

## Coding challenge: inventory text line
~~~sql
SELECT CONCAT(product_name, SPACE(3), stock) AS inventory_line
FROM products;
~~~
The added spacing exists only in the query output.

| [Previous: Trim Trailing Spaces with RTRIM](./091-trim-trailing-spaces-with-rtrim.md) | [Next: Compare Strings with STRCMP](./093-compare-strings-with-strcmp.md) |
## References

- [SPACE() function](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html#function_space)

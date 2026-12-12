# Chapter 069 - Use CHARACTER_LENGTH as a Clear Alias

| [Previous: Count Characters with CHAR_LENGTH](./068-count-characters-with-char-length.md) | [Next: Join Text with CONCAT](./070-join-text-with-concat.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 068
**Core idea:** Use CHARACTER_LENGTH as a Clear Alias with practical query examples and solved practice.

## The idea
CHARACTER_LENGTH(text) is a synonym for CHAR_LENGTH(text). Both count characters rather than bytes.

## Examples
~~~sql
SELECT CHARACTER_LENGTH('database') AS letters; -- 8
SELECT CHARACTER_LENGTH('SQL 101') AS characters; -- 7, including the space
SELECT CHAR_LENGTH('MySQL') AS short_name,
       CHARACTER_LENGTH('MySQL') AS descriptive_name;
~~~
Compare character and byte measurements:
~~~sql
SELECT CHARACTER_LENGTH('café') AS characters,
       LENGTH('café') AS bytes;
~~~

Choose CHAR_LENGTH for a compact name or CHARACTER_LENGTH when a more explicit expression reads better.

## Questions with answers
1. Do the two function names calculate differently? No.
2. Which function counts bytes? LENGTH().
3. Does a space count as one character? Yes.

## Exercises with solutions
1. Count characters in 'data model'.
~~~sql
SELECT CHARACTER_LENGTH('data model') AS character_count;
~~~
2. Select product names no longer than 15 characters.
~~~sql
SELECT product_name
FROM products
WHERE CHARACTER_LENGTH(product_name) <= 15;
~~~

## Coding challenge: short product names
~~~sql
SELECT product_name,
       CHARACTER_LENGTH(product_name) AS name_characters
FROM products
WHERE CHARACTER_LENGTH(product_name) <= 14
ORDER BY name_characters, product_name;
~~~

| [Previous: Count Characters with CHAR_LENGTH](./068-count-characters-with-char-length.md) | [Next: Join Text with CONCAT](./070-join-text-with-concat.md) |
## References

- [LENGTH() and CHAR_LENGTH()](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html)

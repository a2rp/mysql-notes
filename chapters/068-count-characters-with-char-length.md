# Chapter 068 - Count Characters with CHAR_LENGTH

| [Previous: Read a Character Code with ASCII](./067-read-a-character-code-with-ascii.md) | [Next: Use CHARACTER_LENGTH as a Clear Alias](./069-use-character-length-alias.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 067
**Core idea:** Count Characters with CHAR_LENGTH with practical query examples and solved practice.

## The idea
CHAR_LENGTH(text) counts characters, not bytes. A character can require multiple bytes in a multibyte character set.

## Examples
~~~sql
SELECT CHAR_LENGTH('MySQL') AS character_count; -- 5
SELECT CHAR_LENGTH('hello world') AS character_count; -- 11
SELECT CHAR_LENGTH('café') AS characters;
SELECT LENGTH('café') AS bytes;
~~~
The byte count of accented text depends on its character encoding.
~~~sql
SELECT product_name, CHAR_LENGTH(product_name) AS name_length
FROM products
ORDER BY name_length DESC;
~~~

## Questions with answers
1. What does CHAR_LENGTH count? Characters.
2. What does LENGTH count? Bytes.
3. Do spaces count? Yes.

## Exercises with solutions
1. Count characters in 'SQL notes'.
~~~sql
SELECT CHAR_LENGTH('SQL notes') AS character_count;
~~~
2. Find names longer than 12 characters.
~~~sql
SELECT product_name
FROM products
WHERE CHAR_LENGTH(product_name) > 12;
~~~

## Coding challenge: short category labels
~~~sql
SELECT DISTINCT category,
       CHAR_LENGTH(category) AS category_length
FROM products
WHERE CHAR_LENGTH(category) BETWEEN 3 AND 20
ORDER BY category;
~~~
The condition uses character count, useful for visible text limits.

| [Previous: Read a Character Code with ASCII](./067-read-a-character-code-with-ascii.md) | [Next: Use CHARACTER_LENGTH as a Clear Alias](./069-use-character-length-alias.md) |
## References

- [CHAR_LENGTH() function](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html#function_char-length)

# Chapter 068 - Count Characters with CHAR_LENGTH

| [Previous: Read a Character Code with ASCII](./067-read-a-character-code-with-ascii.md) | [Next: ## The idea
CHAR_LENGTH(text) counts characters, not bytes. A character may take more than one byte in a multibyte character set.

## Examples
~~~sql
SELECT CHAR_LENGTH('MySQL') AS character_count;       -- 5
SELECT CHAR_LENGTH('hello world') AS character_count; -- 11
~~~
Compare with LENGTH(), which counts bytes:
~~~sql
SELECT CHAR_LENGTH('café') AS characters,
       LENGTH('café') AS bytes;
~~~
The byte count for accented text depends on its character set and encoding.

## Use it to inspect data
~~~sql
SELECT product_name, CHAR_LENGTH(product_name) AS name_length
FROM products
ORDER BY name_length DESC;
~~~

## Questions with answers
1. Does CHAR_LENGTH count storage bytes? No, it counts characters.
2. Why can LENGTH return a larger number? Some characters require multiple bytes.
3. Does the empty string have length zero? Yes.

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

## Coding challenge: validate a short label
Return category names whose character count is between 3 and 20.
~~~sql
SELECT DISTINCT category,
       CHAR_LENGTH(category) AS category_length
FROM products
WHERE CHAR_LENGTH(category) BETWEEN 3 AND 20
ORDER BY category;
~~~
The filter measures characters, making it appropriate for a visible text-length rule.](./069-use-character-length-alias.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 067
**Core idea:** Count Characters with CHAR_LENGTH with practical query examples and solved practice.

undefined

| [Previous: Read a Character Code with ASCII](./067-read-a-character-code-with-ascii.md) | [Next: ## The idea
CHAR_LENGTH(text) counts characters, not bytes. A character may take more than one byte in a multibyte character set.

## Examples
~~~sql
SELECT CHAR_LENGTH('MySQL') AS character_count;       -- 5
SELECT CHAR_LENGTH('hello world') AS character_count; -- 11
~~~
Compare with LENGTH(), which counts bytes:
~~~sql
SELECT CHAR_LENGTH('café') AS characters,
       LENGTH('café') AS bytes;
~~~
The byte count for accented text depends on its character set and encoding.

## Use it to inspect data
~~~sql
SELECT product_name, CHAR_LENGTH(product_name) AS name_length
FROM products
ORDER BY name_length DESC;
~~~

## Questions with answers
1. Does CHAR_LENGTH count storage bytes? No, it counts characters.
2. Why can LENGTH return a larger number? Some characters require multiple bytes.
3. Does the empty string have length zero? Yes.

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

## Coding challenge: validate a short label
Return category names whose character count is between 3 and 20.
~~~sql
SELECT DISTINCT category,
       CHAR_LENGTH(category) AS category_length
FROM products
WHERE CHAR_LENGTH(category) BETWEEN 3 AND 20
ORDER BY category;
~~~
The filter measures characters, making it appropriate for a visible text-length rule.](./069-use-character-length-alias.md) |

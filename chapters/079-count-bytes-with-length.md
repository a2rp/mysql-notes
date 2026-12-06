# Chapter 079 - Count Bytes with LENGTH

| [Previous: Take Text from the Left with LEFT](./078-take-text-from-the-left-with-left.md) | [Next: ## The idea
LENGTH(text) returns the number of bytes in a string. It is different from CHAR_LENGTH(), which counts characters. The difference matters with multibyte character sets.

## Examples
~~~sql
SELECT LENGTH('SQL') AS byte_count; -- 3
SELECT LENGTH('café') AS byte_count;
SELECT CHAR_LENGTH('café') AS character_count;
~~~
The exact byte count for accented text depends on how the text is encoded.

Inspect stored names:
~~~sql
SELECT product_name,
       LENGTH(product_name) AS bytes_used,
       CHAR_LENGTH(product_name) AS characters
FROM products;
~~~

## When to use it
Use LENGTH when byte size matters, such as estimating encoded text payload size. For visible character limits use CHAR_LENGTH or CHARACTER_LENGTH.

## Questions with answers
1. What does LENGTH count? Bytes.
2. What counts visible characters? CHAR_LENGTH().
3. Why might bytes exceed characters? A character can use multiple bytes.

## Exercises with solutions
1. Count bytes in 'cat'.
~~~sql
SELECT LENGTH('cat') AS byte_count; -- 3
~~~
2. Compare byte and character lengths for a name.
~~~sql
SELECT LENGTH(customer_name), CHAR_LENGTH(customer_name)
FROM customers;
~~~

## Coding challenge: audit long stored text
Find product names using more than 20 bytes, and show both measurements.
~~~sql
SELECT product_name,
       LENGTH(product_name) AS byte_count,
       CHAR_LENGTH(product_name) AS character_count
FROM products
WHERE LENGTH(product_name) > 20;
~~~
This challenges storage-byte length rather than visual-character length.](./080-find-a-substring-with-locate.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 078
**Core idea:** Count Bytes with LENGTH with practical query examples and solved practice.

undefined

| [Previous: Take Text from the Left with LEFT](./078-take-text-from-the-left-with-left.md) | [Next: ## The idea
LENGTH(text) returns the number of bytes in a string. It is different from CHAR_LENGTH(), which counts characters. The difference matters with multibyte character sets.

## Examples
~~~sql
SELECT LENGTH('SQL') AS byte_count; -- 3
SELECT LENGTH('café') AS byte_count;
SELECT CHAR_LENGTH('café') AS character_count;
~~~
The exact byte count for accented text depends on how the text is encoded.

Inspect stored names:
~~~sql
SELECT product_name,
       LENGTH(product_name) AS bytes_used,
       CHAR_LENGTH(product_name) AS characters
FROM products;
~~~

## When to use it
Use LENGTH when byte size matters, such as estimating encoded text payload size. For visible character limits use CHAR_LENGTH or CHARACTER_LENGTH.

## Questions with answers
1. What does LENGTH count? Bytes.
2. What counts visible characters? CHAR_LENGTH().
3. Why might bytes exceed characters? A character can use multiple bytes.

## Exercises with solutions
1. Count bytes in 'cat'.
~~~sql
SELECT LENGTH('cat') AS byte_count; -- 3
~~~
2. Compare byte and character lengths for a name.
~~~sql
SELECT LENGTH(customer_name), CHAR_LENGTH(customer_name)
FROM customers;
~~~

## Coding challenge: audit long stored text
Find product names using more than 20 bytes, and show both measurements.
~~~sql
SELECT product_name,
       LENGTH(product_name) AS byte_count,
       CHAR_LENGTH(product_name) AS character_count
FROM products
WHERE LENGTH(product_name) > 20;
~~~
This challenges storage-byte length rather than visual-character length.](./080-find-a-substring-with-locate.md) |

# Chapter 079 - Count Bytes with LENGTH

| [Previous: Take Text from the Left with LEFT](./078-take-text-from-the-left-with-left.md) | [Next: Find a Substring with LOCATE](./080-find-a-substring-with-locate.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 078
**Core idea:** Count Bytes with LENGTH with practical query examples and solved practice.

## The idea
LENGTH(text) counts bytes, not characters. CHAR_LENGTH() counts characters. The difference appears with multibyte character sets.

## Examples
~~~sql
SELECT LENGTH('SQL') AS byte_count; -- 3
SELECT LENGTH('café') AS byte_count;
SELECT CHAR_LENGTH('café') AS character_count;
~~~
The byte count depends on how accented text is encoded.
~~~sql
SELECT product_name,
       LENGTH(product_name) AS bytes_used,
       CHAR_LENGTH(product_name) AS characters
FROM products;
~~~

Use LENGTH when byte size matters. Use CHAR_LENGTH for visible text length. Avoid assuming one character always occupies one byte.

## Questions with answers
1. What does LENGTH count? Bytes.
2. Which function counts characters? CHAR_LENGTH().
3. Why can byte count be larger? Some characters use multiple bytes.

## Exercises with solutions
1. Count bytes in 'cat'.
~~~sql
SELECT LENGTH('cat') AS byte_count; -- 3
~~~
2. Compare bytes and characters in customer names.
~~~sql
SELECT customer_name, LENGTH(customer_name), CHAR_LENGTH(customer_name)
FROM customers;
~~~

## Coding challenge: inspect long text values
~~~sql
SELECT product_name,
       LENGTH(product_name) AS byte_count,
       CHAR_LENGTH(product_name) AS character_count
FROM products
WHERE LENGTH(product_name) > 20;
~~~
The filter is explicitly based on bytes.

| [Previous: Take Text from the Left with LEFT](./078-take-text-from-the-left-with-left.md) | [Next: Find a Substring with LOCATE](./080-find-a-substring-with-locate.md) |
## References

- [LENGTH() function](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html#function_length)

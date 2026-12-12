# Chapter 067 - Read a Character Code with ASCII

| [Previous: Use MySQL Functions](./066-use-mysql-functions.md) | [Next: Count Characters with CHAR_LENGTH](./068-count-characters-with-char-length.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 066
**Core idea:** Read a Character Code with ASCII with practical query examples and solved practice.

## The idea
ASCII(text) returns the numeric code of the leftmost character. For ordinary English letters and digits it is handy for simple character inspection. It is not a general Unicode code-point function.

## Examples
~~~sql
SELECT ASCII('A') AS code_for_a;      -- 65
SELECT ASCII('7') AS code_for_digit; -- 55
SELECT ASCII('') AS empty_result;    -- 0
~~~
The character '7' is text, so its code differs from the number 7.
~~~sql
SELECT product_name, ASCII(product_name) AS first_character_code
FROM products;
~~~

## Questions with answers
1. What does ASCII('A') return? 65.
2. What is inspected? The leftmost character.
3. Is ASCII appropriate for every Unicode character? No, it is intended for ASCII-style inspection.

## Exercises with solutions
1. Return the code of lowercase a.
~~~sql
SELECT ASCII('a') AS code_for_a;
~~~
2. Show the first character code in each customer name.
~~~sql
SELECT customer_name, ASCII(customer_name) AS first_code
FROM customers;
~~~

## Coding challenge: inspect product prefixes
~~~sql
SELECT product_name, ASCII(product_name) AS prefix_code
FROM products
ORDER BY product_name;
~~~
The result pairs each name with its first-character code.

| [Previous: Use MySQL Functions](./066-use-mysql-functions.md) | [Next: Count Characters with CHAR_LENGTH](./068-count-characters-with-char-length.md) |
## References

- [ASCII() function](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html#function_ascii)

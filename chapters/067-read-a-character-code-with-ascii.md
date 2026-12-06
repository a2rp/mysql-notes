# Chapter 067 - Read a Character Code with ASCII

| [Previous: Use MySQL Functions](./066-use-mysql-functions.md) | [Next: ## The idea
ASCII(text) returns the numeric code of the leftmost character in a string. For ordinary English letters and digits this is useful for simple character inspection. It is not a general Unicode code-point tool for every language.

## Examples
~~~sql
SELECT ASCII('A') AS code_for_a;       -- 65
SELECT ASCII('7') AS code_for_seven;  -- 55
SELECT ASCII('') AS empty_result;
~~~
The digit character '7' has a different code from the number 7.

Use it with a column:
~~~sql
SELECT product_name, ASCII(product_name) AS first_character_code
FROM products;
~~~

## Questions with answers
1. What does ASCII('A') return? The numeric code 65.
2. Is ASCII('7') the integer seven? No, it returns the code for the text character.
3. Which character is inspected? The leftmost character.

## Exercises with solutions
1. Return the code of lowercase a.
~~~sql
SELECT ASCII('a') AS code_for_lowercase_a;
~~~
2. Inspect the first character of each customer name.
~~~sql
SELECT customer_name, ASCII(customer_name) AS first_code
FROM customers;
~~~

## Coding challenge: identify a product prefix
Show every product name and the numeric code of its first character.
~~~sql
SELECT product_name, ASCII(product_name) AS prefix_code
FROM products
ORDER BY product_name;
~~~
The alias explains what the calculated number represents.](./068-count-characters-with-char-length.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 066
**Core idea:** Read a Character Code with ASCII with practical query examples and solved practice.

undefined

| [Previous: Use MySQL Functions](./066-use-mysql-functions.md) | [Next: ## The idea
ASCII(text) returns the numeric code of the leftmost character in a string. For ordinary English letters and digits this is useful for simple character inspection. It is not a general Unicode code-point tool for every language.

## Examples
~~~sql
SELECT ASCII('A') AS code_for_a;       -- 65
SELECT ASCII('7') AS code_for_seven;  -- 55
SELECT ASCII('') AS empty_result;
~~~
The digit character '7' has a different code from the number 7.

Use it with a column:
~~~sql
SELECT product_name, ASCII(product_name) AS first_character_code
FROM products;
~~~

## Questions with answers
1. What does ASCII('A') return? The numeric code 65.
2. Is ASCII('7') the integer seven? No, it returns the code for the text character.
3. Which character is inspected? The leftmost character.

## Exercises with solutions
1. Return the code of lowercase a.
~~~sql
SELECT ASCII('a') AS code_for_lowercase_a;
~~~
2. Inspect the first character of each customer name.
~~~sql
SELECT customer_name, ASCII(customer_name) AS first_code
FROM customers;
~~~

## Coding challenge: identify a product prefix
Show every product name and the numeric code of its first character.
~~~sql
SELECT product_name, ASCII(product_name) AS prefix_code
FROM products
ORDER BY product_name;
~~~
The alias explains what the calculated number represents.](./068-count-characters-with-char-length.md) |

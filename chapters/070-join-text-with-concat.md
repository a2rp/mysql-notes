# Chapter 070 - Join Text with CONCAT

| [Previous: Use CHARACTER_LENGTH as a Clear Alias](./069-use-character-length-alias.md) | [Next: ## The idea
CONCAT(value1, value2, ...) joins values in order into one string. In MySQL, if an argument is NULL, CONCAT returns NULL.

## Join literal text and columns
~~~sql
SELECT CONCAT('Hello, ', 'learner!') AS greeting;
SELECT CONCAT(product_name, ' costs ', price) AS product_line
FROM products;
~~~
Numbers are converted to text for the result.

## Combine name fields
~~~sql
SELECT CONCAT(first_name, ' ', last_name) AS full_name
FROM customers;
~~~
If either name is NULL, the result is NULL. Use IFNULL or COALESCE when a fallback is appropriate:
~~~sql
SELECT CONCAT(COALESCE(first_name, ''), ' ', COALESCE(last_name, '')) AS full_name
FROM customers;
~~~

## Questions with answers
1. What does CONCAT do? Joins its arguments into a string.
2. What happens if one argument is NULL? The result is NULL.
3. Does CONCAT insert separators automatically? No.

## Exercises with solutions
1. Join 'Good' and ' morning' into one greeting.
~~~sql
SELECT CONCAT('Good', ' morning') AS greeting;
~~~
2. Show a product name followed by its category in parentheses.
~~~sql
SELECT CONCAT(product_name, ' (', category, ')') AS item_label
FROM products;
~~~

## Coding challenge: readable price labels
Create labels such as 'Field Journal - $240.00'.
~~~sql
SELECT CONCAT(product_name, ' - $', FORMAT(price, 2)) AS price_label
FROM products
ORDER BY product_name;
~~~
CONCAT joins the fields and punctuation; FORMAT makes the numeric part readable.](./071-join-text-with-concat-ws.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 069
**Core idea:** Join Text with CONCAT with practical query examples and solved practice.

undefined

| [Previous: Use CHARACTER_LENGTH as a Clear Alias](./069-use-character-length-alias.md) | [Next: ## The idea
CONCAT(value1, value2, ...) joins values in order into one string. In MySQL, if an argument is NULL, CONCAT returns NULL.

## Join literal text and columns
~~~sql
SELECT CONCAT('Hello, ', 'learner!') AS greeting;
SELECT CONCAT(product_name, ' costs ', price) AS product_line
FROM products;
~~~
Numbers are converted to text for the result.

## Combine name fields
~~~sql
SELECT CONCAT(first_name, ' ', last_name) AS full_name
FROM customers;
~~~
If either name is NULL, the result is NULL. Use IFNULL or COALESCE when a fallback is appropriate:
~~~sql
SELECT CONCAT(COALESCE(first_name, ''), ' ', COALESCE(last_name, '')) AS full_name
FROM customers;
~~~

## Questions with answers
1. What does CONCAT do? Joins its arguments into a string.
2. What happens if one argument is NULL? The result is NULL.
3. Does CONCAT insert separators automatically? No.

## Exercises with solutions
1. Join 'Good' and ' morning' into one greeting.
~~~sql
SELECT CONCAT('Good', ' morning') AS greeting;
~~~
2. Show a product name followed by its category in parentheses.
~~~sql
SELECT CONCAT(product_name, ' (', category, ')') AS item_label
FROM products;
~~~

## Coding challenge: readable price labels
Create labels such as 'Field Journal - $240.00'.
~~~sql
SELECT CONCAT(product_name, ' - $', FORMAT(price, 2)) AS price_label
FROM products
ORDER BY product_name;
~~~
CONCAT joins the fields and punctuation; FORMAT makes the numeric part readable.](./071-join-text-with-concat-ws.md) |

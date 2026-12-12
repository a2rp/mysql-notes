# Chapter 070 - Join Text with CONCAT

| [Previous: Use CHARACTER_LENGTH as a Clear Alias](./069-use-character-length-alias.md) | [Next: Join Text with CONCAT_WS](./071-join-text-with-concat-ws.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 069
**Core idea:** Join Text with CONCAT with practical query examples and solved practice.

## The idea
CONCAT(value1, value2, ...) joins its arguments in order. If any argument is NULL, the result is NULL.

## Examples
~~~sql
SELECT CONCAT('Hello, ', 'learner!') AS greeting;
SELECT CONCAT('My', 'SQL') AS name;
SELECT CONCAT(product_name, ' costs ', price) AS product_line
FROM products;
~~~
Numbers are converted to text in the result.
~~~sql
SELECT CONCAT(first_name, ' ', last_name) AS full_name
FROM customers;
~~~
If one name part is NULL, use a fallback:
~~~sql
SELECT CONCAT(COALESCE(first_name, ''), ' ',
              COALESCE(last_name, '')) AS full_name
FROM customers;
~~~

## Questions with answers
1. What does CONCAT do? Joins values into a string.
2. What if any argument is NULL? The result is NULL.
3. Does CONCAT add separators by itself? No.

## Exercises with solutions
1. Join 'Good' and ' morning'.
~~~sql
SELECT CONCAT('Good', ' morning') AS greeting;
~~~
2. Show product and category in parentheses.
~~~sql
SELECT CONCAT(product_name, ' (', category, ')') AS item_label
FROM products;
~~~

## Coding challenge: price labels
~~~sql
SELECT CONCAT(product_name, ' - $', FORMAT(price, 2)) AS price_label
FROM products
ORDER BY product_name;
~~~

| [Previous: Use CHARACTER_LENGTH as a Clear Alias](./069-use-character-length-alias.md) | [Next: Join Text with CONCAT_WS](./071-join-text-with-concat-ws.md) |
## References

- [CONCAT() function](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html#function_concat)

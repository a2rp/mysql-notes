# Chapter 090 - Pad Text on the Right with RPAD

| [Previous: Take Text from the Right with RIGHT](./089-take-text-from-the-right-with-right.md) | [Next: Trim Trailing Spaces with RTRIM](./091-trim-trailing-spaces-with-rtrim.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 089
**Core idea:** Pad Text on the Right with RPAD with practical query examples and solved practice.

## The idea
RPAD(text, target_length, pad_text) repeats padding on the right until the result reaches target_length. Longer input is truncated.

## Examples
~~~sql
SELECT RPAD('42', 5, '0'); -- 42000
SELECT RPAD('SQL', 8, '.'); -- SQL.....
SELECT RPAD('12345', 3, '0'); -- 123
~~~
Make a text report:
~~~sql
SELECT RPAD(category, 16, ' ') AS category_column,
       product_name
FROM products;
~~~

## Questions with answers
1. Which side receives padding? Right.
2. What happens when the input is too long? It is truncated.
3. Does padding change the saved value? No.

## Exercises with solutions
1. Pad 'SQL' to length 6 with hyphens.
~~~sql
SELECT RPAD('SQL', 6, '-'); -- SQL---
~~~
2. Pad 'Report' to ten characters with dots.
~~~sql
SELECT RPAD('Report', 10, '.');
~~~

## Coding challenge: aligned category list
~~~sql
SELECT RPAD(category, 16, ' ') AS category_column,
       product_name
FROM products
ORDER BY category, product_name;
~~~

| [Previous: Take Text from the Right with RIGHT](./089-take-text-from-the-right-with-right.md) | [Next: Trim Trailing Spaces with RTRIM](./091-trim-trailing-spaces-with-rtrim.md) |
## References

- [RPAD() function](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html#function_rpad)

# Chapter 099 - Convert Text to Uppercase with UPPER

| [Previous: Convert Text to Uppercase with UCASE](./098-convert-text-with-ucase.md) | [All chapters](./) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 098
**Core idea:** Convert Text to Uppercase with UPPER with practical query examples and solved practice.

## The idea

UPPER(text) converts letters in a string to uppercase. UCASE() is a synonym.

## Examples

~~~sql
SELECT UPPER('mysql') AS uppercase_text; -- MYSQL
SELECT UPPER('hello, world!') AS shouty_text;
~~~

Use it in a query:

~~~sql
SELECT product_name,
       UPPER(product_name) AS uppercase_name
FROM products;
~~~

The function returns a transformed value. It does not change the stored column. Digits, spaces, and punctuation remain unchanged.

## Questions with answers

1. Which function is equivalent to UPPER? UCASE().
2. Does UPPER change a saved value in a SELECT query? No.
3. What happens to digits and punctuation? They remain unchanged.

## Exercises with solutions

1. Convert 'MySQL 101!' to uppercase.

~~~sql
SELECT UPPER('MySQL 101!'); -- MYSQL 101!
~~~

2. Return uppercase product names while ordering by the original name.

~~~sql
SELECT UPPER(product_name) AS uppercase_name
FROM products
ORDER BY product_name;
~~~

## Coding challenge: uppercase product report

Show uppercase product and category labels along with price.

~~~sql
SELECT UPPER(product_name) AS product_label,
       UPPER(category) AS category_label,
       price
FROM products
ORDER BY category, product_name;
~~~

The original columns determine sorting; uppercase values are used for display.

| [Previous: Convert Text to Uppercase with UCASE](./098-convert-text-with-ucase.md) | [All chapters](./) |
## References

- [UPPER() function](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html#function_upper)

# Chapter 071 - Join Text with CONCAT_WS

| [Previous: Join Text with CONCAT](./070-join-text-with-concat.md) | [Next: Find a Value Position with FIELD](./072-find-a-value-position-with-field.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 070
**Core idea:** Join Text with CONCAT_WS with practical query examples and solved practice.

## The idea
CONCAT_WS(separator, value1, value2, ...) joins values with a separator. It skips NULL values after the separator, but keeps empty strings. A NULL separator makes the result NULL.

## Examples
~~~sql
SELECT CONCAT_WS(' ', 'Asha', 'Rao') AS full_name;
SELECT CONCAT_WS(' / ', 'Home', 'Books', 'Fiction') AS path_label;
SELECT CONCAT_WS(', ', street, city, postal_code) AS address
FROM customers;
~~~
Optional NULL address fields are skipped.
~~~sql
SELECT CONCAT_WS('-', 'A', NULL, 'B') AS joined_value; -- A-B
~~~

## Questions with answers
1. What does WS mean? With separator.
2. Are NULL values skipped? Yes, except a NULL separator makes the result NULL.
3. Are empty strings skipped? No.

## Exercises with solutions
1. Join colors with comma-space.
~~~sql
SELECT CONCAT_WS(', ', 'red', 'green', 'blue') AS colors;
~~~
2. Combine city and region when either may be NULL.
~~~sql
SELECT CONCAT_WS(', ', city, region) AS location
FROM customers;
~~~

## Coding challenge: contact line
~~~sql
SELECT CONCAT_WS(' | ', customer_name, email, phone) AS contact_line
FROM customers
ORDER BY customer_name;
~~~
The separator appears only between supplied values.

| [Previous: Join Text with CONCAT](./070-join-text-with-concat.md) | [Next: Find a Value Position with FIELD](./072-find-a-value-position-with-field.md) |
## References

- [CONCAT_WS() function](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html#function_concat-ws)

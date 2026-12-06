# Chapter 071 - Join Text with CONCAT_WS

| [Previous: Join Text with CONCAT](./070-join-text-with-concat.md) | [Next: ## The idea
CONCAT_WS(separator, value1, value2, ...) means concatenate with separator. It skips NULL values after the separator, but it does not skip empty strings. If the separator itself is NULL, the result is NULL.

## Examples
~~~sql
SELECT CONCAT_WS(' ', 'Asha', 'Rao') AS full_name;
SELECT CONCAT_WS(' / ', 'Home', 'Books', 'Fiction') AS path_label;
~~~

Use it for optional parts:
~~~sql
SELECT CONCAT_WS(', ', street, city, postal_code) AS address
FROM customers;
~~~
NULL address parts are skipped, avoiding repeated separators.

Compare with CONCAT:
~~~sql
SELECT CONCAT_WS('-', 'A', NULL, 'B') AS joined_value;
-- A-B
~~~

## Questions with answers
1. What does WS refer to? With separator.
2. Are NULL values skipped? Yes, except a NULL separator makes the full result NULL.
3. Are empty strings skipped? No.

## Exercises with solutions
1. Join three words with a comma and space.
~~~sql
SELECT CONCAT_WS(', ', 'red', 'green', 'blue') AS colors;
~~~
2. Display city and region, skipping whichever is NULL.
~~~sql
SELECT CONCAT_WS(', ', city, region) AS location
FROM customers;
~~~

## Coding challenge: optional contact line
Create a contact label from name, email, and phone, omitting NULL parts.
~~~sql
SELECT CONCAT_WS(' | ', customer_name, email, phone) AS contact_line
FROM customers
ORDER BY customer_name;
~~~
The separator appears only between supplied values.](./072-find-a-value-position-with-field.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 070
**Core idea:** Join Text with CONCAT_WS with practical query examples and solved practice.

undefined

| [Previous: Join Text with CONCAT](./070-join-text-with-concat.md) | [Next: ## The idea
CONCAT_WS(separator, value1, value2, ...) means concatenate with separator. It skips NULL values after the separator, but it does not skip empty strings. If the separator itself is NULL, the result is NULL.

## Examples
~~~sql
SELECT CONCAT_WS(' ', 'Asha', 'Rao') AS full_name;
SELECT CONCAT_WS(' / ', 'Home', 'Books', 'Fiction') AS path_label;
~~~

Use it for optional parts:
~~~sql
SELECT CONCAT_WS(', ', street, city, postal_code) AS address
FROM customers;
~~~
NULL address parts are skipped, avoiding repeated separators.

Compare with CONCAT:
~~~sql
SELECT CONCAT_WS('-', 'A', NULL, 'B') AS joined_value;
-- A-B
~~~

## Questions with answers
1. What does WS refer to? With separator.
2. Are NULL values skipped? Yes, except a NULL separator makes the full result NULL.
3. Are empty strings skipped? No.

## Exercises with solutions
1. Join three words with a comma and space.
~~~sql
SELECT CONCAT_WS(', ', 'red', 'green', 'blue') AS colors;
~~~
2. Display city and region, skipping whichever is NULL.
~~~sql
SELECT CONCAT_WS(', ', city, region) AS location
FROM customers;
~~~

## Coding challenge: optional contact line
Create a contact label from name, email, and phone, omitting NULL parts.
~~~sql
SELECT CONCAT_WS(' | ', customer_name, email, phone) AS contact_line
FROM customers
ORDER BY customer_name;
~~~
The separator appears only between supplied values.](./072-find-a-value-position-with-field.md) |

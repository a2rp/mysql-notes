# Chapter 082 - Pad Text on the Left with LPAD

| [Previous: Search a Comma-Separated List with FIND_IN_SET](./081-search-a-comma-list-with-find-in-set.md) | [Next: Replace Part of a String with INSERT](./083-replace-text-with-insert.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 081
**Core idea:** Pad Text on the Left with LPAD with practical query examples and solved practice.

## The idea
LPAD(text, target_length, pad_text) repeats pad_text on the left until the result reaches target_length characters. If text is already longer, it is truncated.

## Examples
~~~sql
SELECT LPAD('42', 5, '0'); -- 00042
SELECT LPAD('SQL', 8, '*'); -- *****SQL
SELECT LPAD('12345', 3, '0'); -- 123
~~~

Format an identifier for display:
~~~sql
SELECT LPAD(CAST(product_id AS CHAR), 6, '0') AS display_id
FROM products;
~~~
This does not change the numeric ID stored in the database.

## Questions with answers
1. Which side receives padding? Left.
2. What if the input is longer than target_length? It is truncated.
3. Is the result stored automatically? No.

## Exercises with solutions
1. Display 9 in four characters with zeros.
~~~sql
SELECT LPAD('9', 4, '0'); -- 0009
~~~
2. Pad 'SQL' to width 7 with periods.
~~~sql
SELECT LPAD('SQL', 7, '.');
~~~

## Coding challenge: fixed-width receipt IDs
~~~sql
SELECT product_id,
       LPAD(CAST(product_id AS CHAR), 8, '0') AS receipt_code
FROM products;
~~~
CAST turns the numeric ID into text before padding.

| [Previous: Search a Comma-Separated List with FIND_IN_SET](./081-search-a-comma-list-with-find-in-set.md) | [Next: Replace Part of a String with INSERT](./083-replace-text-with-insert.md) |
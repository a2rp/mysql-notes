# Chapter 082 - Pad Text on the Left with LPAD

| [Previous: Convert Text to Lowercase with LOWER](./081-convert-text-with-lower.md) | [Next: ## The idea
LPAD(text, target_length, pad_text) adds repeated pad_text to the left until the result reaches target_length characters. If the original value is already longer, it is truncated to the target length.

## Examples
~~~sql
SELECT LPAD('42', 5, '0') AS padded; -- 00042
SELECT LPAD('SQL', 8, '*') AS padded; -- *****SQL
SELECT LPAD('12345', 3, '0') AS shortened; -- 123
~~~

Use it to display a numeric code:
~~~sql
SELECT LPAD(CAST(product_id AS CHAR), 6, '0') AS display_id
FROM products;
~~~
Padding is for presentation. It does not alter the numeric identifier stored in the table.

## Questions with answers
1. Which side is padded? The left side.
2. What happens if input exceeds target length? It is truncated.
3. What determines repeated padding? pad_text is repeated as needed.

## Exercises with solutions
1. Display 9 in a width of four using zeros.
~~~sql
SELECT LPAD('9', 4, '0'); -- 0009
~~~
2. Pad a label to 10 characters with periods.
~~~sql
SELECT LPAD('SQL', 10, '.');
~~~

## Coding challenge: fixed-width receipt IDs
Show product IDs padded to 8 characters with zeros.
~~~sql
SELECT product_id,
       LPAD(CAST(product_id AS CHAR), 8, '0') AS receipt_code
FROM products;
~~~
The cast makes the integer text suitable for string padding.](./083-trim-left-spaces-with-ltrim.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 081
**Core idea:** Pad Text on the Left with LPAD with practical query examples and solved practice.

undefined

| [Previous: Convert Text to Lowercase with LOWER](./081-convert-text-with-lower.md) | [Next: ## The idea
LPAD(text, target_length, pad_text) adds repeated pad_text to the left until the result reaches target_length characters. If the original value is already longer, it is truncated to the target length.

## Examples
~~~sql
SELECT LPAD('42', 5, '0') AS padded; -- 00042
SELECT LPAD('SQL', 8, '*') AS padded; -- *****SQL
SELECT LPAD('12345', 3, '0') AS shortened; -- 123
~~~

Use it to display a numeric code:
~~~sql
SELECT LPAD(CAST(product_id AS CHAR), 6, '0') AS display_id
FROM products;
~~~
Padding is for presentation. It does not alter the numeric identifier stored in the table.

## Questions with answers
1. Which side is padded? The left side.
2. What happens if input exceeds target length? It is truncated.
3. What determines repeated padding? pad_text is repeated as needed.

## Exercises with solutions
1. Display 9 in a width of four using zeros.
~~~sql
SELECT LPAD('9', 4, '0'); -- 0009
~~~
2. Pad a label to 10 characters with periods.
~~~sql
SELECT LPAD('SQL', 10, '.');
~~~

## Coding challenge: fixed-width receipt IDs
Show product IDs padded to 8 characters with zeros.
~~~sql
SELECT product_id,
       LPAD(CAST(product_id AS CHAR), 8, '0') AS receipt_code
FROM products;
~~~
The cast makes the integer text suitable for string padding.](./083-trim-left-spaces-with-ltrim.md) |

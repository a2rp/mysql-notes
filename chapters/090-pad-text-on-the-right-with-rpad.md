# Chapter 090 - Pad Text on the Right with RPAD

| [Previous: Take Text from the Right with RIGHT](./089-take-text-from-the-right-with-right.md) | [Next: ## The idea
RPAD(text, target_length, pad_text) adds repeated padding to the right until the result reaches the target character length. If text is longer than target_length, it is truncated.

## Examples
~~~sql
SELECT RPAD('42', 5, '0') AS padded; -- 42000
SELECT RPAD('SQL', 8, '.') AS padded; -- SQL.....
SELECT RPAD('12345', 3, '0') AS shortened; -- 123
~~~

Create a simple fixed-width display:
~~~sql
SELECT RPAD(product_name, 20, '.') AS label_column
FROM products;
~~~
Padding is for presentation and does not change stored values.

## Questions with answers
1. Which side does RPAD extend? The right side.
2. What happens when input is longer than the requested width? It is truncated.
3. What is the pad argument? The text repeated to fill available characters.

## Exercises with solutions
1. Pad 'SQL' to width 6 with hyphens.
~~~sql
SELECT RPAD('SQL', 6, '-'); -- SQL---
~~~
2. Make a 10-character dot-filled heading.
~~~sql
SELECT RPAD('Report', 10, '.');
~~~

## Coding challenge: aligned category labels
Display each category in a 16-character field padded with spaces on the right.
~~~sql
SELECT RPAD(category, 16, ' ') AS category_column,
       product_name
FROM products
ORDER BY category, product_name;
~~~
The fixed-width text can make a plain text report easier to scan.](./091-trim-trailing-spaces-with-rtrim.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 089
**Core idea:** Pad Text on the Right with RPAD with practical query examples and solved practice.

undefined

| [Previous: Take Text from the Right with RIGHT](./089-take-text-from-the-right-with-right.md) | [Next: ## The idea
RPAD(text, target_length, pad_text) adds repeated padding to the right until the result reaches the target character length. If text is longer than target_length, it is truncated.

## Examples
~~~sql
SELECT RPAD('42', 5, '0') AS padded; -- 42000
SELECT RPAD('SQL', 8, '.') AS padded; -- SQL.....
SELECT RPAD('12345', 3, '0') AS shortened; -- 123
~~~

Create a simple fixed-width display:
~~~sql
SELECT RPAD(product_name, 20, '.') AS label_column
FROM products;
~~~
Padding is for presentation and does not change stored values.

## Questions with answers
1. Which side does RPAD extend? The right side.
2. What happens when input is longer than the requested width? It is truncated.
3. What is the pad argument? The text repeated to fill available characters.

## Exercises with solutions
1. Pad 'SQL' to width 6 with hyphens.
~~~sql
SELECT RPAD('SQL', 6, '-'); -- SQL---
~~~
2. Make a 10-character dot-filled heading.
~~~sql
SELECT RPAD('Report', 10, '.');
~~~

## Coding challenge: aligned category labels
Display each category in a 16-character field padded with spaces on the right.
~~~sql
SELECT RPAD(category, 16, ' ') AS category_column,
       product_name
FROM products
ORDER BY category, product_name;
~~~
The fixed-width text can make a plain text report easier to scan.](./091-trim-trailing-spaces-with-rtrim.md) |

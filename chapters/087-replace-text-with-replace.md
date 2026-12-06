# Chapter 087 - Replace Text with REPLACE

| [Previous: Repeat Text with REPEAT](./086-repeat-text-with-repeat.md) | [Next: ## The idea
REPLACE(text, find_text, replacement) returns a string with every matching occurrence replaced. The match is case-sensitive in MySQL.

## Examples
~~~sql
SELECT REPLACE('red,blue,red', 'red', 'green') AS result;
-- green,blue,green
SELECT REPLACE('MySQL', 'SQL', 'DB') AS result;
-- MyDB
~~~

Transform a display value:
~~~sql
SELECT REPLACE(product_name, ' ', '-') AS URL_friendly_label
FROM products;
~~~
This simple expression is not a complete URL-encoding method.

## Update stored data carefully
REPLACE alone only returns text. An UPDATE changes stored values:
~~~sql
UPDATE products
SET product_name = REPLACE(product_name, 'Old', 'New')
WHERE product_name LIKE 'Old%';
~~~
Preview the WHERE matches first and run updates within a safe workflow.

## Questions with answers
1. Does REPLACE change every occurrence? Yes.
2. Is the matching case-sensitive? Yes.
3. Does SELECT REPLACE save the result to a column? No.

## Exercises with solutions
1. Replace every dash in 'A-B-C' with a slash.
~~~sql
SELECT REPLACE('A-B-C', '-', '/'); -- A/B/C
~~~
2. Replace spaces with underscores in product labels.
~~~sql
SELECT REPLACE(product_name, ' ', '_') AS label
FROM products;
~~~

## Coding challenge: normalize display codes
Show inventory codes with spaces replaced by dashes, without changing stored values.
~~~sql
SELECT item_code,
       REPLACE(item_code, ' ', '-') AS display_code
FROM inventory_items;
~~~
The query generates a normalized display expression only.](./088-reverse-text-with-reverse.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 086
**Core idea:** Replace Text with REPLACE with practical query examples and solved practice.

undefined

| [Previous: Repeat Text with REPEAT](./086-repeat-text-with-repeat.md) | [Next: ## The idea
REPLACE(text, find_text, replacement) returns a string with every matching occurrence replaced. The match is case-sensitive in MySQL.

## Examples
~~~sql
SELECT REPLACE('red,blue,red', 'red', 'green') AS result;
-- green,blue,green
SELECT REPLACE('MySQL', 'SQL', 'DB') AS result;
-- MyDB
~~~

Transform a display value:
~~~sql
SELECT REPLACE(product_name, ' ', '-') AS URL_friendly_label
FROM products;
~~~
This simple expression is not a complete URL-encoding method.

## Update stored data carefully
REPLACE alone only returns text. An UPDATE changes stored values:
~~~sql
UPDATE products
SET product_name = REPLACE(product_name, 'Old', 'New')
WHERE product_name LIKE 'Old%';
~~~
Preview the WHERE matches first and run updates within a safe workflow.

## Questions with answers
1. Does REPLACE change every occurrence? Yes.
2. Is the matching case-sensitive? Yes.
3. Does SELECT REPLACE save the result to a column? No.

## Exercises with solutions
1. Replace every dash in 'A-B-C' with a slash.
~~~sql
SELECT REPLACE('A-B-C', '-', '/'); -- A/B/C
~~~
2. Replace spaces with underscores in product labels.
~~~sql
SELECT REPLACE(product_name, ' ', '_') AS label
FROM products;
~~~

## Coding challenge: normalize display codes
Show inventory codes with spaces replaced by dashes, without changing stored values.
~~~sql
SELECT item_code,
       REPLACE(item_code, ' ', '-') AS display_code
FROM inventory_items;
~~~
The query generates a normalized display expression only.](./088-reverse-text-with-reverse.md) |

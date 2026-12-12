# Chapter 087 - Replace Text with REPLACE

| [Previous: Repeat Text with REPEAT](./086-repeat-text-with-repeat.md) | [Next: Reverse Text with REVERSE](./088-reverse-text-with-reverse.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 086
**Core idea:** Replace Text with REPLACE with practical query examples and solved practice.

## The idea
REPLACE(text, find_text, replacement) returns a string where every occurrence of find_text is replaced. Matching is case-sensitive.

## Examples
~~~sql
SELECT REPLACE('red,blue,red', 'red', 'green');
-- green,blue,green
SELECT REPLACE('MySQL', 'SQL', 'DB'); -- MyDB
~~~
Create a display label:
~~~sql
SELECT REPLACE(product_name, ' ', '-') AS label
FROM products;
~~~
This simple change is not a complete URL-encoding method.

## Function versus update
REPLACE() returns text. UPDATE saves a changed value:
~~~sql
UPDATE products
SET product_name = REPLACE(product_name, 'Old', 'New')
WHERE product_name LIKE 'Old%';
~~~
Preview matching rows before changing stored data.

## Questions with answers
1. Does REPLACE change all matching occurrences? Yes.
2. Is matching case-sensitive? Yes.
3. Does SELECT REPLACE save the result? No.

## Exercises with solutions
1. Replace every dash with a slash.
~~~sql
SELECT REPLACE('A-B-C', '-', '/'); -- A/B/C
~~~
2. Replace spaces with underscores in product names.
~~~sql
SELECT REPLACE(product_name, ' ', '_') AS label
FROM products;
~~~

## Coding challenge: normalized display codes
~~~sql
SELECT item_code,
       REPLACE(item_code, ' ', '-') AS display_code
FROM inventory_items;
~~~
The result is a display expression; stored codes are untouched.

| [Previous: Repeat Text with REPEAT](./086-repeat-text-with-repeat.md) | [Next: Reverse Text with REVERSE](./088-reverse-text-with-reverse.md) |
## References

- [REPLACE() function](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html#function_replace)

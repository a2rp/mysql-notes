# Chapter 098 - Convert Text to Uppercase with UCASE

| [Previous: Trim Text with TRIM](./097-trim-text-with-trim.md) | [Next: ## The idea
UCASE(text) converts letters to uppercase. It is a synonym for UPPER(text).

## Examples
~~~sql
SELECT UCASE('mysql notes') AS uppercase_text; -- MYSQL NOTES
SELECT UCASE(category) AS category_label
FROM products;
~~~

The function returns a transformed value. It does not change the stored text.
~~~sql
SELECT UCASE('Asha Rao') AS display_name;
~~~

## Questions with answers
1. What does UCASE do? Converts letters to uppercase.
2. Is UCASE different from UPPER? No, they are synonyms.
3. Does it change a stored column in a SELECT? No.

## Exercises with solutions
1. Convert 'database' to uppercase.
~~~sql
SELECT UCASE('database'); -- DATABASE
~~~
2. Display product names in uppercase.
~~~sql
SELECT UCASE(product_name) AS product_name_upper
FROM products;
~~~

## Coding challenge: uppercase category summary
List distinct category names in uppercase.
~~~sql
SELECT DISTINCT UCASE(category) AS category_label
FROM products
ORDER BY category_label;
~~~
The display labels are uppercase while the stored category values remain unchanged.](./099-convert-text-to-uppercase-with-upper.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 097
**Core idea:** Convert Text to Uppercase with UCASE with practical query examples and solved practice.

undefined

| [Previous: Trim Text with TRIM](./097-trim-text-with-trim.md) | [Next: ## The idea
UCASE(text) converts letters to uppercase. It is a synonym for UPPER(text).

## Examples
~~~sql
SELECT UCASE('mysql notes') AS uppercase_text; -- MYSQL NOTES
SELECT UCASE(category) AS category_label
FROM products;
~~~

The function returns a transformed value. It does not change the stored text.
~~~sql
SELECT UCASE('Asha Rao') AS display_name;
~~~

## Questions with answers
1. What does UCASE do? Converts letters to uppercase.
2. Is UCASE different from UPPER? No, they are synonyms.
3. Does it change a stored column in a SELECT? No.

## Exercises with solutions
1. Convert 'database' to uppercase.
~~~sql
SELECT UCASE('database'); -- DATABASE
~~~
2. Display product names in uppercase.
~~~sql
SELECT UCASE(product_name) AS product_name_upper
FROM products;
~~~

## Coding challenge: uppercase category summary
List distinct category names in uppercase.
~~~sql
SELECT DISTINCT UCASE(category) AS category_label
FROM products
ORDER BY category_label;
~~~
The display labels are uppercase while the stored category values remain unchanged.](./099-convert-text-to-uppercase-with-upper.md) |

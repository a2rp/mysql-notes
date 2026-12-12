# Chapter 098 - Convert Text to Uppercase with UCASE

| [Previous: Trim Text with TRIM](./097-trim-text-with-trim.md) | [Next: Convert Text to Uppercase with UPPER](./099-convert-text-to-uppercase-with-upper.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 097
**Core idea:** Convert Text to Uppercase with UCASE with practical query examples and solved practice.

## The idea
UCASE(text) converts letters to uppercase. It is a synonym for UPPER(text).

## Examples
~~~sql
SELECT UCASE('mysql notes') AS uppercase_text; -- MYSQL NOTES
SELECT UCASE(category) AS category_label
FROM products;
SELECT UCASE('Asha Rao') AS display_name;
~~~
The query returns transformed text but does not alter the saved value.

## Questions with answers
1. What does UCASE do? Converts letters to uppercase.
2. Is it different from UPPER? No, they are synonyms.
3. Are digits and punctuation changed? No.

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
~~~sql
SELECT DISTINCT UCASE(category) AS category_label
FROM products
ORDER BY category_label;
~~~
The output is uppercase while the table's stored category values remain as they were.

| [Previous: Trim Text with TRIM](./097-trim-text-with-trim.md) | [Next: Convert Text to Uppercase with UPPER](./099-convert-text-to-uppercase-with-upper.md) |
## References

- [UCASE() function](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html#function_ucase)

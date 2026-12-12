# Chapter 097 - Trim Text with TRIM

| [Previous: Split Text with SUBSTRING_INDEX](./096-split-text-with-substring-index.md) | [Next: Convert Text to Uppercase with UCASE](./098-convert-text-with-ucase.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 096
**Core idea:** Trim Text with TRIM with practical query examples and solved practice.

## The idea
TRIM() removes ordinary spaces from both ends by default. You can also remove a chosen repeated string from the leading side, trailing side, or both sides.

## Examples
~~~sql
SELECT TRIM('   clean text   ') AS result; -- clean text
SELECT TRIM(BOTH '-' FROM '---code---') AS result; -- code
SELECT TRIM(LEADING '0' FROM '00042') AS result; -- 42
SELECT TRIM(TRAILING '.' FROM 'report...') AS result; -- report
~~~
TRIM removes repeated edge strings, not arbitrary characters anywhere within the value. It does not automatically remove tabs or line breaks.

Use it on query output:
~~~sql
SELECT TRIM(customer_name) AS clean_name
FROM customers;
~~~

## Questions with answers
1. What does plain TRIM remove? Spaces at the beginning and end.
2. How do you remove only leading zeros? TRIM(LEADING '0' FROM value).
3. Does SELECT TRIM update storage? No.

## Exercises with solutions
1. Remove hyphens from both ends.
~~~sql
SELECT TRIM(BOTH '-' FROM '--SQL--'); -- SQL
~~~
2. Display product names without edge spaces.
~~~sql
SELECT TRIM(product_name) AS clean_name
FROM products;
~~~

## Coding challenge: review padded names
~~~sql
SELECT customer_id, customer_name,
       TRIM(customer_name) AS cleaned_name
FROM customers
WHERE customer_name <> TRIM(customer_name);
~~~
This creates a review list without editing table data.

| [Previous: Split Text with SUBSTRING_INDEX](./096-split-text-with-substring-index.md) | [Next: Convert Text to Uppercase with UCASE](./098-convert-text-with-ucase.md) |
## References

- [TRIM() function](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html#function_trim)

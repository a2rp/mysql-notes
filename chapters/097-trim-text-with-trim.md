# Chapter 097 - Trim Text with TRIM

| [Previous: Split Text with SUBSTRING_INDEX](./096-split-text-with-substring-index.md) | [Next: ## The idea
TRIM() removes spaces from both ends of text by default. It can remove a specific repeated string from the leading side, trailing side, or both sides.

## Remove ordinary spaces
~~~sql
SELECT TRIM('   clean text   ') AS result; -- clean text
~~~

## Remove a chosen edge character sequence
~~~sql
SELECT TRIM(BOTH '-' FROM '---code---') AS result; -- code
SELECT TRIM(LEADING '0' FROM '00042') AS result; -- 42
SELECT TRIM(TRAILING '.' FROM 'report...') AS result; -- report
~~~
The remove value is a repeated substring, not a set of unrelated characters. TRIM does not automatically remove tabs and line breaks.

## Use with a column
~~~sql
SELECT TRIM(customer_name) AS cleaned_name
FROM customers;
~~~
This transforms the output only. Use UPDATE to store a cleaned value, after previewing affected rows and backing up important data.

## Questions with answers
1. What does TRIM do without options? Removes leading and trailing spaces.
2. How do you remove only leading zeros? TRIM(LEADING '0' FROM value).
3. Does TRIM update the source column? No.

## Exercises with solutions
1. Remove hyphens from both ends.
~~~sql
SELECT TRIM(BOTH '-' FROM '--SQL--'); -- SQL
~~~
2. Remove spaces from the edges of product names.
~~~sql
SELECT TRIM(product_name) AS clean_name
FROM products;
~~~

## Coding challenge: review padded names
Find customer names that contain leading or trailing spaces and display a cleaned version.
~~~sql
SELECT customer_id, customer_name,
       TRIM(customer_name) AS cleaned_name
FROM customers
WHERE customer_name <> TRIM(customer_name);
~~~
This identifies rows for review without changing data.](./098-convert-text-with-ucase.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 096
**Core idea:** Trim Text with TRIM with practical query examples and solved practice.

undefined

| [Previous: Split Text with SUBSTRING_INDEX](./096-split-text-with-substring-index.md) | [Next: ## The idea
TRIM() removes spaces from both ends of text by default. It can remove a specific repeated string from the leading side, trailing side, or both sides.

## Remove ordinary spaces
~~~sql
SELECT TRIM('   clean text   ') AS result; -- clean text
~~~

## Remove a chosen edge character sequence
~~~sql
SELECT TRIM(BOTH '-' FROM '---code---') AS result; -- code
SELECT TRIM(LEADING '0' FROM '00042') AS result; -- 42
SELECT TRIM(TRAILING '.' FROM 'report...') AS result; -- report
~~~
The remove value is a repeated substring, not a set of unrelated characters. TRIM does not automatically remove tabs and line breaks.

## Use with a column
~~~sql
SELECT TRIM(customer_name) AS cleaned_name
FROM customers;
~~~
This transforms the output only. Use UPDATE to store a cleaned value, after previewing affected rows and backing up important data.

## Questions with answers
1. What does TRIM do without options? Removes leading and trailing spaces.
2. How do you remove only leading zeros? TRIM(LEADING '0' FROM value).
3. Does TRIM update the source column? No.

## Exercises with solutions
1. Remove hyphens from both ends.
~~~sql
SELECT TRIM(BOTH '-' FROM '--SQL--'); -- SQL
~~~
2. Remove spaces from the edges of product names.
~~~sql
SELECT TRIM(product_name) AS clean_name
FROM products;
~~~

## Coding challenge: review padded names
Find customer names that contain leading or trailing spaces and display a cleaned version.
~~~sql
SELECT customer_id, customer_name,
       TRIM(customer_name) AS cleaned_name
FROM customers
WHERE customer_name <> TRIM(customer_name);
~~~
This identifies rows for review without changing data.](./098-convert-text-with-ucase.md) |

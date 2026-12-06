# Chapter 083 - Trim Leading Spaces with LTRIM

| [Previous: Pad Text on the Left with LPAD](./082-pad-text-on-the-left-with-lpad.md) | [Next: ## The idea
LTRIM(text) removes ordinary space characters from the beginning of a string. It does not remove spaces at the end, and it is not a general remove-all-whitespace function.

## Examples
~~~sql
SELECT LTRIM('   hello') AS cleaned; -- hello
SELECT LTRIM('  spaced text  ') AS cleaned;
~~~
The second result still has trailing spaces.

Clean a column in output:
~~~sql
SELECT LTRIM(customer_name) AS name_without_leading_spaces
FROM customers;
~~~

To remove leading and trailing spaces, use TRIM(). To remove tabs or line breaks, handle those characters explicitly.

## Questions with answers
1. Which side does LTRIM clean? The left/leading side.
2. Does it remove trailing spaces? No.
3. What removes spaces on both ends? TRIM().

## Exercises with solutions
1. Remove leading spaces from a literal.
~~~sql
SELECT LTRIM('   MySQL');
~~~
2. Display customer names without leading spaces.
~~~sql
SELECT LTRIM(customer_name) AS clean_name
FROM customers;
~~~

## Coding challenge: find inconsistent names
Show records whose name differs from its leading-space-trimmed form.
~~~sql
SELECT customer_id, customer_name,
       LTRIM(customer_name) AS cleaned_name
FROM customers
WHERE customer_name <> LTRIM(customer_name);
~~~
The comparison identifies rows with ordinary leading spaces for review.](./084-extract-a-middle-substring-with-mid.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 082
**Core idea:** Trim Leading Spaces with LTRIM with practical query examples and solved practice.

undefined

| [Previous: Pad Text on the Left with LPAD](./082-pad-text-on-the-left-with-lpad.md) | [Next: ## The idea
LTRIM(text) removes ordinary space characters from the beginning of a string. It does not remove spaces at the end, and it is not a general remove-all-whitespace function.

## Examples
~~~sql
SELECT LTRIM('   hello') AS cleaned; -- hello
SELECT LTRIM('  spaced text  ') AS cleaned;
~~~
The second result still has trailing spaces.

Clean a column in output:
~~~sql
SELECT LTRIM(customer_name) AS name_without_leading_spaces
FROM customers;
~~~

To remove leading and trailing spaces, use TRIM(). To remove tabs or line breaks, handle those characters explicitly.

## Questions with answers
1. Which side does LTRIM clean? The left/leading side.
2. Does it remove trailing spaces? No.
3. What removes spaces on both ends? TRIM().

## Exercises with solutions
1. Remove leading spaces from a literal.
~~~sql
SELECT LTRIM('   MySQL');
~~~
2. Display customer names without leading spaces.
~~~sql
SELECT LTRIM(customer_name) AS clean_name
FROM customers;
~~~

## Coding challenge: find inconsistent names
Show records whose name differs from its leading-space-trimmed form.
~~~sql
SELECT customer_id, customer_name,
       LTRIM(customer_name) AS cleaned_name
FROM customers
WHERE customer_name <> LTRIM(customer_name);
~~~
The comparison identifies rows with ordinary leading spaces for review.](./084-extract-a-middle-substring-with-mid.md) |

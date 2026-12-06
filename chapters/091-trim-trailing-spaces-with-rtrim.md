# Chapter 091 - Trim Trailing Spaces with RTRIM

| [Previous: Pad Text on the Right with RPAD](./090-pad-text-on-the-right-with-rpad.md) | [Next: ## The idea
RTRIM(text) removes ordinary space characters from the end of a string. It does not remove leading spaces.

## Examples
~~~sql
SELECT RTRIM('hello   ') AS cleaned; -- hello
SELECT RTRIM('  hello  ') AS cleaned; --   hello
~~~

Inspect likely trailing-space values:
~~~sql
SELECT customer_id, customer_name, RTRIM(customer_name) AS cleaned_name
FROM customers
WHERE customer_name <> RTRIM(customer_name);
~~~

RTRIM removes spaces, not every possible whitespace character. Use a specific cleanup plan for tabs or line breaks.

## Questions with answers
1. Which side does RTRIM clean? The right/trailing side.
2. Does it remove leading spaces? No.
3. Which function trims both ends? TRIM().

## Exercises with solutions
1. Remove trailing spaces from a literal.
~~~sql
SELECT RTRIM('SQL notes   ') AS clean_text;
~~~
2. Show customer names without trailing spaces.
~~~sql
SELECT RTRIM(customer_name) AS clean_name
FROM customers;
~~~

## Coding challenge: identify trailing-space records
List names where RTRIM would change the value.
~~~sql
SELECT customer_id, customer_name
FROM customers
WHERE customer_name <> RTRIM(customer_name);
~~~
This produces a review list without changing the stored records.](./092-create-spacing-with-space.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 090
**Core idea:** Trim Trailing Spaces with RTRIM with practical query examples and solved practice.

undefined

| [Previous: Pad Text on the Right with RPAD](./090-pad-text-on-the-right-with-rpad.md) | [Next: ## The idea
RTRIM(text) removes ordinary space characters from the end of a string. It does not remove leading spaces.

## Examples
~~~sql
SELECT RTRIM('hello   ') AS cleaned; -- hello
SELECT RTRIM('  hello  ') AS cleaned; --   hello
~~~

Inspect likely trailing-space values:
~~~sql
SELECT customer_id, customer_name, RTRIM(customer_name) AS cleaned_name
FROM customers
WHERE customer_name <> RTRIM(customer_name);
~~~

RTRIM removes spaces, not every possible whitespace character. Use a specific cleanup plan for tabs or line breaks.

## Questions with answers
1. Which side does RTRIM clean? The right/trailing side.
2. Does it remove leading spaces? No.
3. Which function trims both ends? TRIM().

## Exercises with solutions
1. Remove trailing spaces from a literal.
~~~sql
SELECT RTRIM('SQL notes   ') AS clean_text;
~~~
2. Show customer names without trailing spaces.
~~~sql
SELECT RTRIM(customer_name) AS clean_name
FROM customers;
~~~

## Coding challenge: identify trailing-space records
List names where RTRIM would change the value.
~~~sql
SELECT customer_id, customer_name
FROM customers
WHERE customer_name <> RTRIM(customer_name);
~~~
This produces a review list without changing the stored records.](./092-create-spacing-with-space.md) |

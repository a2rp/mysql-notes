# Chapter 081 - Convert Text to Lowercase with LOWER

| [Previous: Find a Substring with LOCATE](./080-find-a-substring-with-locate.md) | [Next: ## The idea
LOWER(text) converts letters to lowercase. LCASE() is a synonym.

## Examples
~~~sql
SELECT LOWER('MYSQL FUNCTIONS') AS normalized; -- mysql functions
SELECT LOWER(email) AS email_for_display
FROM customers;
~~~

Transforming a value in a query does not change the stored column. For storing normalized data, use an intentional UPDATE and understand its consequences.

~~~sql
SELECT LOWER('Résumé') AS lowercase_text;
~~~
Letter conversion depends on the character set and collation support for the characters.

## Questions with answers
1. What does LOWER do? Converts letters in a string to lowercase.
2. What is its alias? LCASE().
3. Does SELECT LOWER update a column? No.

## Exercises with solutions
1. Convert 'DATA BASE' to lowercase.
~~~sql
SELECT LOWER('DATA BASE') AS result;
~~~
2. Display names in lowercase.
~~~sql
SELECT LOWER(customer_name) AS normalized_name
FROM customers;
~~~

## Coding challenge: compare email display
Return each email in lowercase while retaining its original value as a separate result column.
~~~sql
SELECT email AS original_email,
       LOWER(email) AS lowercase_email
FROM customers;
~~~
Both columns are query output; neither alters stored data.](./082-pad-text-on-the-left-with-lpad.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 080
**Core idea:** Convert Text to Lowercase with LOWER with practical query examples and solved practice.

undefined

| [Previous: Find a Substring with LOCATE](./080-find-a-substring-with-locate.md) | [Next: ## The idea
LOWER(text) converts letters to lowercase. LCASE() is a synonym.

## Examples
~~~sql
SELECT LOWER('MYSQL FUNCTIONS') AS normalized; -- mysql functions
SELECT LOWER(email) AS email_for_display
FROM customers;
~~~

Transforming a value in a query does not change the stored column. For storing normalized data, use an intentional UPDATE and understand its consequences.

~~~sql
SELECT LOWER('Résumé') AS lowercase_text;
~~~
Letter conversion depends on the character set and collation support for the characters.

## Questions with answers
1. What does LOWER do? Converts letters in a string to lowercase.
2. What is its alias? LCASE().
3. Does SELECT LOWER update a column? No.

## Exercises with solutions
1. Convert 'DATA BASE' to lowercase.
~~~sql
SELECT LOWER('DATA BASE') AS result;
~~~
2. Display names in lowercase.
~~~sql
SELECT LOWER(customer_name) AS normalized_name
FROM customers;
~~~

## Coding challenge: compare email display
Return each email in lowercase while retaining its original value as a separate result column.
~~~sql
SELECT email AS original_email,
       LOWER(email) AS lowercase_email
FROM customers;
~~~
Both columns are query output; neither alters stored data.](./082-pad-text-on-the-left-with-lpad.md) |

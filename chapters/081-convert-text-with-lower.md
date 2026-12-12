# Chapter 081 - Convert Text to Lowercase with LOWER

| [Previous: Find a Substring with LOCATE](./080-find-a-substring-with-locate.md) | [Next: Pad Text on the Left with LPAD](./082-pad-text-on-the-left-with-lpad.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 080
**Core idea:** Convert Text to Lowercase with LOWER with practical query examples and solved practice.

## The idea
LOWER(text) converts letters to lowercase. LCASE() is its synonym.

## Examples
~~~sql
SELECT LOWER('MYSQL FUNCTIONS') AS normalized; -- mysql functions
SELECT LOWER(email) AS email_for_display
FROM customers;
SELECT LOWER('Résumé') AS lowercase_text;
~~~
A SELECT expression transforms the returned value; it does not update the stored column. Character conversion depends on the character set.
~~~sql
SELECT customer_name, LOWER(customer_name) AS lowercase_name
FROM customers;
~~~

## Questions with answers
1. What does LOWER do? Converts letters in a string to lowercase.
2. What is its alias? LCASE().
3. Does SELECT LOWER change stored values? No.

## Exercises with solutions
1. Convert 'DATA BASE' to lowercase.
~~~sql
SELECT LOWER('DATA BASE') AS result;
~~~
2. Display each customer email in lowercase.
~~~sql
SELECT LOWER(email) AS email_lowercase
FROM customers;
~~~

## Coding challenge: normalized display list
~~~sql
SELECT DISTINCT LOWER(category) AS category_label
FROM products
ORDER BY category_label;
~~~
The underlying category field remains unchanged.

| [Previous: Find a Substring with LOCATE](./080-find-a-substring-with-locate.md) | [Next: Pad Text on the Left with LPAD](./082-pad-text-on-the-left-with-lpad.md) |
## References

- [LOWER() function](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html#function_lower)

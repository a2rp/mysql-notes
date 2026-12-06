# Chapter 077 - Convert Text to Lowercase with LCASE

| [Previous: Find Substrings with INSTR](./076-find-substrings-with-instr.md) | [Next: ## The idea
LCASE(text) converts letters to lowercase. It is a synonym for LOWER(text). It does not change the stored column unless used in an UPDATE.

## Examples
~~~sql
SELECT LCASE('MySQL Notes') AS lowercase_text; -- mysql notes
SELECT LCASE(email) AS normalized_display
FROM customers;
~~~

A case-converted value can be compared or displayed:
~~~sql
SELECT customer_name
FROM customers
WHERE LCASE(customer_name) = 'asha rao';
~~~
For efficient case-insensitive searching, choose suitable collations and indexes rather than applying a function to every indexed value in a large table.

## Questions with answers
1. What does LCASE do? Converts letters in text to lowercase.
2. Is LCASE different from LOWER? No, they are synonyms.
3. Does it update table data? No, it returns a transformed value.

## Exercises with solutions
1. Convert 'HELLO MYSQL' to lowercase.
~~~sql
SELECT LCASE('HELLO MYSQL') AS result;
~~~
2. Display customer emails in lowercase.
~~~sql
SELECT LCASE(email) AS email_lowercase
FROM customers;
~~~

## Coding challenge: normalized category display
Show distinct categories as lowercase labels in alphabetical order.
~~~sql
SELECT DISTINCT LCASE(category) AS category_label
FROM products
ORDER BY category_label;
~~~
The function changes the displayed label, not the original category values.](./078-take-text-from-the-left-with-left.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 076
**Core idea:** Convert Text to Lowercase with LCASE with practical query examples and solved practice.

undefined

| [Previous: Find Substrings with INSTR](./076-find-substrings-with-instr.md) | [Next: ## The idea
LCASE(text) converts letters to lowercase. It is a synonym for LOWER(text). It does not change the stored column unless used in an UPDATE.

## Examples
~~~sql
SELECT LCASE('MySQL Notes') AS lowercase_text; -- mysql notes
SELECT LCASE(email) AS normalized_display
FROM customers;
~~~

A case-converted value can be compared or displayed:
~~~sql
SELECT customer_name
FROM customers
WHERE LCASE(customer_name) = 'asha rao';
~~~
For efficient case-insensitive searching, choose suitable collations and indexes rather than applying a function to every indexed value in a large table.

## Questions with answers
1. What does LCASE do? Converts letters in text to lowercase.
2. Is LCASE different from LOWER? No, they are synonyms.
3. Does it update table data? No, it returns a transformed value.

## Exercises with solutions
1. Convert 'HELLO MYSQL' to lowercase.
~~~sql
SELECT LCASE('HELLO MYSQL') AS result;
~~~
2. Display customer emails in lowercase.
~~~sql
SELECT LCASE(email) AS email_lowercase
FROM customers;
~~~

## Coding challenge: normalized category display
Show distinct categories as lowercase labels in alphabetical order.
~~~sql
SELECT DISTINCT LCASE(category) AS category_label
FROM products
ORDER BY category_label;
~~~
The function changes the displayed label, not the original category values.](./078-take-text-from-the-left-with-left.md) |

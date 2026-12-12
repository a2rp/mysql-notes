# Chapter 077 - Convert Text to Lowercase with LCASE

| [Previous: Find Substrings with INSTR](./076-find-substrings-with-instr.md) | [Next: Take Text from the Left with LEFT](./078-take-text-from-the-left-with-left.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 076
**Core idea:** Convert Text to Lowercase with LCASE with practical query examples and solved practice.

## The idea
LCASE(text) converts letters to lowercase. It is a synonym for LOWER(text), and returns a transformed value without changing stored data.

## Examples
~~~sql
SELECT LCASE('MySQL Notes') AS lowercase_text; -- mysql notes
SELECT LCASE(email) AS normalized_display
FROM customers;
~~~
Comparison may use a case-insensitive collation already. For large indexed searches, prefer an appropriate collation rather than applying LCASE to every stored value:
~~~sql
SELECT customer_name
FROM customers
WHERE LCASE(customer_name) = 'asha rao';
~~~

## Questions with answers
1. What does LCASE do? Converts letters to lowercase.
2. What is its synonym? LOWER().
3. Does a SELECT expression save the lowercase result? No.

## Exercises with solutions
1. Convert 'HELLO MYSQL' to lowercase.
~~~sql
SELECT LCASE('HELLO MYSQL') AS result;
~~~
2. Display emails in lowercase.
~~~sql
SELECT LCASE(email) AS email_lowercase
FROM customers;
~~~

## Coding challenge: normalized category display
~~~sql
SELECT DISTINCT LCASE(category) AS category_label
FROM products
ORDER BY category_label;
~~~
This changes display values only.

| [Previous: Find Substrings with INSTR](./076-find-substrings-with-instr.md) | [Next: Take Text from the Left with LEFT](./078-take-text-from-the-left-with-left.md) |
## References

- [LCASE() function](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html#function_lcase)

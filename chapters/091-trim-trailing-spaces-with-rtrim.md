# Chapter 091 - Trim Trailing Spaces with RTRIM

| [Previous: Pad Text on the Right with RPAD](./090-pad-text-on-the-right-with-rpad.md) | [Next: Create Spacing with SPACE](./092-create-spacing-with-space.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 090
**Core idea:** Trim Trailing Spaces with RTRIM with practical query examples and solved practice.

## The idea
RTRIM(text) removes ordinary spaces from the end of a string. It does not remove leading spaces.

## Examples
~~~sql
SELECT RTRIM('hello   '); -- hello
SELECT RTRIM('  hello  '); --   hello
~~~
Find records with trailing spaces:
~~~sql
SELECT customer_id, customer_name,
       RTRIM(customer_name) AS cleaned_name
FROM customers
WHERE customer_name <> RTRIM(customer_name);
~~~
RTRIM handles spaces, not every possible whitespace character.

## Questions with answers
1. Which side is trimmed? The trailing/right side.
2. Does it remove leading spaces? No.
3. What function removes spaces at both ends? TRIM().

## Exercises with solutions
1. Remove trailing spaces from a literal.
~~~sql
SELECT RTRIM('SQL notes   ') AS clean_text;
~~~
2. Display customer names without trailing spaces.
~~~sql
SELECT RTRIM(customer_name) AS clean_name
FROM customers;
~~~

## Coding challenge: list values needing review
~~~sql
SELECT customer_id, customer_name
FROM customers
WHERE customer_name <> RTRIM(customer_name);
~~~
It detects rows without changing stored text.

| [Previous: Pad Text on the Right with RPAD](./090-pad-text-on-the-right-with-rpad.md) | [Next: Create Spacing with SPACE](./092-create-spacing-with-space.md) |
## References

- [RTRIM() function](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html#function_rtrim)

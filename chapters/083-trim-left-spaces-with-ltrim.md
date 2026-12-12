# Chapter 083 - Trim Leading Spaces with LTRIM

| [Previous: Pad Text on the Left with LPAD](./082-pad-text-on-the-left-with-lpad.md) | [Next: Extract a Middle Substring with MID](./084-extract-a-middle-substring-with-mid.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 082
**Core idea:** Trim Leading Spaces with LTRIM with practical query examples and solved practice.

## The idea
LTRIM(text) removes ordinary spaces from the beginning of a string. It does not remove trailing spaces or every possible whitespace character.

## Examples
~~~sql
SELECT LTRIM('   hello') AS cleaned; -- hello
SELECT LTRIM('  spaced text  ') AS cleaned;
~~~
The second result still has trailing spaces.
~~~sql
SELECT LTRIM(customer_name) AS name_without_leading_spaces
FROM customers;
~~~
Use TRIM() to remove spaces from both ends.

## Questions with answers
1. Which side does LTRIM clean? The leading side.
2. Does it remove trailing spaces? No.
3. Does it remove all tabs and line breaks? No.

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

## Coding challenge: find leading-space names
~~~sql
SELECT customer_id, customer_name,
       LTRIM(customer_name) AS cleaned_name
FROM customers
WHERE customer_name <> LTRIM(customer_name);
~~~
This identifies rows for review without updating them.

| [Previous: Pad Text on the Left with LPAD](./082-pad-text-on-the-left-with-lpad.md) | [Next: Extract a Middle Substring with MID](./084-extract-a-middle-substring-with-mid.md) |
## References

- [LTRIM() function](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html#function_ltrim)

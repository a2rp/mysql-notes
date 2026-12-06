# Chapter 085 - Search with POSITION

| [Previous: Extract a Middle Substring with MID](./084-extract-a-middle-substring-with-mid.md) | [Next: ## The idea
POSITION(needle IN text) returns the 1-based location of needle in text, or 0 if it is not found. It is a readable SQL-form synonym of LOCATE(needle, text).

## Examples
~~~sql
SELECT POSITION('SQL' IN 'Learn SQL today') AS location; -- 7
SELECT POSITION('@' IN 'member@example.test') AS at_sign; -- 7
SELECT POSITION('xyz' IN 'database') AS location; -- 0
~~~

Use in a filter:
~~~sql
SELECT email
FROM customers
WHERE POSITION('@' IN email) > 0;
~~~

## Questions with answers
1. What is the order of arguments? POSITION(needle IN text).
2. What does a result of 0 mean? The needle was not found.
3. Does its position start at 0? No, first character is 1.

## Exercises with solutions
1. Find 'data' in 'database notes'.
~~~sql
SELECT POSITION('data' IN 'database notes'); -- 1
~~~
2. Select codes that contain a dash.
~~~sql
SELECT code
FROM inventory_codes
WHERE POSITION('-' IN code) > 0;
~~~

## Coding challenge: inspect contact emails
Return customer emails that contain an @ character and its position.
~~~sql
SELECT email, POSITION('@' IN email) AS at_position
FROM customers
WHERE POSITION('@' IN email) > 0
ORDER BY email;
~~~
The expression both checks for and reports the separator position.](./086-repeat-text-with-repeat.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 084
**Core idea:** Search with POSITION with practical query examples and solved practice.

undefined

| [Previous: Extract a Middle Substring with MID](./084-extract-a-middle-substring-with-mid.md) | [Next: ## The idea
POSITION(needle IN text) returns the 1-based location of needle in text, or 0 if it is not found. It is a readable SQL-form synonym of LOCATE(needle, text).

## Examples
~~~sql
SELECT POSITION('SQL' IN 'Learn SQL today') AS location; -- 7
SELECT POSITION('@' IN 'member@example.test') AS at_sign; -- 7
SELECT POSITION('xyz' IN 'database') AS location; -- 0
~~~

Use in a filter:
~~~sql
SELECT email
FROM customers
WHERE POSITION('@' IN email) > 0;
~~~

## Questions with answers
1. What is the order of arguments? POSITION(needle IN text).
2. What does a result of 0 mean? The needle was not found.
3. Does its position start at 0? No, first character is 1.

## Exercises with solutions
1. Find 'data' in 'database notes'.
~~~sql
SELECT POSITION('data' IN 'database notes'); -- 1
~~~
2. Select codes that contain a dash.
~~~sql
SELECT code
FROM inventory_codes
WHERE POSITION('-' IN code) > 0;
~~~

## Coding challenge: inspect contact emails
Return customer emails that contain an @ character and its position.
~~~sql
SELECT email, POSITION('@' IN email) AS at_position
FROM customers
WHERE POSITION('@' IN email) > 0
ORDER BY email;
~~~
The expression both checks for and reports the separator position.](./086-repeat-text-with-repeat.md) |

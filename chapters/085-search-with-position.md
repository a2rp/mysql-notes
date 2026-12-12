# Chapter 085 - Search with POSITION

| [Previous: Extract a Middle Substring with MID](./084-extract-a-middle-substring-with-mid.md) | [Next: Repeat Text with REPEAT](./086-repeat-text-with-repeat.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 084
**Core idea:** Search with POSITION with practical query examples and solved practice.

## The idea
POSITION(needle IN text) returns the 1-based position of needle in text, or 0 when absent. It is a readable synonym of LOCATE(needle, text).

## Examples
~~~sql
SELECT POSITION('SQL' IN 'Learn SQL today'); -- 7
SELECT POSITION('@' IN 'member@example.test'); -- 7
SELECT POSITION('xyz' IN 'database'); -- 0
~~~
Filter for rows containing a marker:
~~~sql
SELECT code FROM inventory_codes
WHERE POSITION('-' IN code) > 0;
~~~

## Questions with answers
1. What is the argument form? POSITION(needle IN text).
2. What does 0 mean? No match.
3. Is the first position 0? No, it is 1.

## Exercises with solutions
1. Find 'data' in 'database notes'.
~~~sql
SELECT POSITION('data' IN 'database notes'); -- 1
~~~
2. Select emails containing @.
~~~sql
SELECT email FROM customers
WHERE POSITION('@' IN email) > 0;
~~~

## Coding challenge: inspect email markers
~~~sql
SELECT email, POSITION('@' IN email) AS at_position
FROM customers
WHERE POSITION('@' IN email) > 0
ORDER BY email;
~~~

| [Previous: Extract a Middle Substring with MID](./084-extract-a-middle-substring-with-mid.md) | [Next: Repeat Text with REPEAT](./086-repeat-text-with-repeat.md) |
## References

- [POSITION() function](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html#function_position)

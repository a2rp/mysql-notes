# Chapter 024 - Use Wildcards to Match Text

| [Previous: Search Text with LIKE](./023-search-text-with-like.md) | [Next: Choose Values with IN](./025-choose-values-with-in.md) |
| --- | ---: |

**Course section:** MySQL queries and filtering
**Prerequisites:** Chapter 023
**Core idea:** Learn to use wildcards to match text with clear, reusable queries.

## The idea

A wildcard is a special character in a text pattern. With LIKE, MySQL uses % for any sequence of characters and _ for one character. Wildcards are useful for searching when you know only part of a value.

## The percent wildcard

~~~sql
-- Begins with Canvas
SELECT product_name FROM products
WHERE product_name LIKE 'Canvas%';

-- Ends with Bottle
SELECT product_name FROM products
WHERE product_name LIKE '%Bottle';

-- Contains the word Desk
SELECT product_name FROM products
WHERE product_name LIKE '%Desk%';
~~~

## The underscore wildcard

~~~sql
-- Exactly four characters, first is T
SELECT product_name FROM products
WHERE product_name LIKE 'T___';

-- A value with any one character between A and C
SELECT code FROM inventory
WHERE code LIKE 'A_C';
~~~

Underscore matches one character, not one word.

## Use both wildcards

~~~sql
-- Starts with G, has at least one following character
SELECT product_name FROM products
WHERE product_name LIKE 'G_%';
~~~

## Case and literal wildcard characters

Whether letters match regardless of case depends on collation. To match a literal wildcard character, escape it:

~~~sql
SELECT note_text
FROM notes
WHERE note_text LIKE '%!%%' ESCAPE '!';
~~~

The pattern searches for a literal percent sign anywhere in the value.

## Questions with answers

1. What does 'A%' match? Any string beginning with A, including just A.
2. What does 'A_' match? A two-character string beginning with A.
3. Can wildcards be used without LIKE? These pattern wildcards are used with pattern matching such as LIKE.

## Exercises with solutions

1. Find products whose names end in 'Tote'.

~~~sql
SELECT product_name FROM products
WHERE product_name LIKE '%Tote';
~~~

2. Find product names beginning with 'D' and at least one more character.

~~~sql
SELECT product_name FROM products
WHERE product_name LIKE 'D_%';
~~~

## Coding challenge: name pattern report

Return products whose names contain at least one space and sort alphabetically.

~~~sql
SELECT product_name
FROM products
WHERE product_name LIKE '% %'
ORDER BY product_name;
~~~

The pattern requires a space somewhere in the name; the surrounding percent signs allow any text before and after it.

| [Previous: Search Text with LIKE](./023-search-text-with-like.md) | [Next: Choose Values with IN](./025-choose-values-with-in.md) |
| --- | ---: |
## References

- [LIKE pattern matching](https://dev.mysql.com/doc/refman/8.4/en/pattern-matching.html)

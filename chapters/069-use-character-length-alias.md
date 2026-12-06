# Chapter 069 - Use CHARACTER_LENGTH as a Clear Alias

| [Previous: Count Characters with CHAR_LENGTH](./068-count-characters-with-char-length.md) | [Next: ## The idea
CHARACTER_LENGTH(text) is a synonym for CHAR_LENGTH(text). Both count characters instead of bytes.

## Examples
~~~sql
SELECT CHARACTER_LENGTH('database') AS letters; -- 8
SELECT CHARACTER_LENGTH('SQL 101') AS characters; -- 7, including space
~~~
Check that both names return the same result:
~~~sql
SELECT CHAR_LENGTH('MySQL') AS short_name,
       CHARACTER_LENGTH('MySQL') AS descriptive_name;
~~~

For a multibyte string, character count and byte count can differ:
~~~sql
SELECT CHARACTER_LENGTH('café') AS characters,
       LENGTH('café') AS bytes;
~~~

## When to use it
Choose CHAR_LENGTH when you want a compact familiar name. Choose CHARACTER_LENGTH when you want the SQL to read more explicitly. Do not confuse either with LENGTH().

## Questions with answers
1. Are CHAR_LENGTH and CHARACTER_LENGTH different calculations? No, they are synonyms.
2. Which function counts bytes? LENGTH().
3. Do spaces count as characters? Yes.

## Exercises with solutions
1. Count characters in 'data model'.
~~~sql
SELECT CHARACTER_LENGTH('data model') AS character_count;
~~~
2. Select product names whose visible text is at most 15 characters.
~~~sql
SELECT product_name
FROM products
WHERE CHARACTER_LENGTH(product_name) <= 15;
~~~

## Coding challenge: short product names
List product names and their character counts, keeping names of at most 14 characters.
~~~sql
SELECT product_name,
       CHARACTER_LENGTH(product_name) AS name_characters
FROM products
WHERE CHARACTER_LENGTH(product_name) <= 14
ORDER BY name_characters, product_name;
~~~
The expression is used both in the output and in the filter.](./070-join-text-with-concat.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 068
**Core idea:** Use CHARACTER_LENGTH as a Clear Alias with practical query examples and solved practice.

undefined

| [Previous: Count Characters with CHAR_LENGTH](./068-count-characters-with-char-length.md) | [Next: ## The idea
CHARACTER_LENGTH(text) is a synonym for CHAR_LENGTH(text). Both count characters instead of bytes.

## Examples
~~~sql
SELECT CHARACTER_LENGTH('database') AS letters; -- 8
SELECT CHARACTER_LENGTH('SQL 101') AS characters; -- 7, including space
~~~
Check that both names return the same result:
~~~sql
SELECT CHAR_LENGTH('MySQL') AS short_name,
       CHARACTER_LENGTH('MySQL') AS descriptive_name;
~~~

For a multibyte string, character count and byte count can differ:
~~~sql
SELECT CHARACTER_LENGTH('café') AS characters,
       LENGTH('café') AS bytes;
~~~

## When to use it
Choose CHAR_LENGTH when you want a compact familiar name. Choose CHARACTER_LENGTH when you want the SQL to read more explicitly. Do not confuse either with LENGTH().

## Questions with answers
1. Are CHAR_LENGTH and CHARACTER_LENGTH different calculations? No, they are synonyms.
2. Which function counts bytes? LENGTH().
3. Do spaces count as characters? Yes.

## Exercises with solutions
1. Count characters in 'data model'.
~~~sql
SELECT CHARACTER_LENGTH('data model') AS character_count;
~~~
2. Select product names whose visible text is at most 15 characters.
~~~sql
SELECT product_name
FROM products
WHERE CHARACTER_LENGTH(product_name) <= 15;
~~~

## Coding challenge: short product names
List product names and their character counts, keeping names of at most 14 characters.
~~~sql
SELECT product_name,
       CHARACTER_LENGTH(product_name) AS name_characters
FROM products
WHERE CHARACTER_LENGTH(product_name) <= 14
ORDER BY name_characters, product_name;
~~~
The expression is used both in the output and in the filter.](./070-join-text-with-concat.md) |

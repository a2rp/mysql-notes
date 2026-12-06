# Chapter 075 - Replace Part of a String with INSERT

| [Previous: Format Numbers for Display with FORMAT](./074-format-numbers-for-display.md) | [Next: ## The idea
The string function INSERT(original, position, length, replacement) replaces length characters of original starting at the 1-based position. It does not modify a table unless used in an UPDATE statement.

## Examples
~~~sql
SELECT INSERT('abcdef', 3, 2, 'XY') AS result; -- abXYef
SELECT INSERT('MySQL', 1, 2, 'Post') AS result; -- PostSQL
~~~
If position is beyond the string length, the original is returned. If the replacement is shorter than the removed portion, the result also becomes shorter.

Compare with the SQL statement INSERT INTO: the function INSERT() edits a string expression, while the statement adds table rows.

~~~sql
SELECT INSERT(product_name, 1, 4, 'New ')
FROM products;
~~~

## Questions with answers
1. Is position zero-based? No, positions start at 1.
2. Does this function change the stored value? No, not by itself.
3. What does length specify? How many original characters to replace.

## Exercises with solutions
1. Replace characters 2 and 3 in 'ABCDE' with 'xy'.
~~~sql
SELECT INSERT('ABCDE', 2, 2, 'xy') AS result; -- AxyDE
~~~
2. Replace the first three characters of a code.
~~~sql
SELECT INSERT('SKU-998', 1, 3, 'NEW') AS updated_code;
~~~

## Coding challenge: mask an identifier
Show an email-like value with its first five characters replaced by asterisks.
~~~sql
SELECT INSERT('reader@example.test', 1, 5, '*****') AS masked_text;
~~~
The expression changes only the returned text; it does not update a user record.](./076-find-substrings-with-instr.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 074
**Core idea:** Replace Part of a String with INSERT with practical query examples and solved practice.

undefined

| [Previous: Format Numbers for Display with FORMAT](./074-format-numbers-for-display.md) | [Next: ## The idea
The string function INSERT(original, position, length, replacement) replaces length characters of original starting at the 1-based position. It does not modify a table unless used in an UPDATE statement.

## Examples
~~~sql
SELECT INSERT('abcdef', 3, 2, 'XY') AS result; -- abXYef
SELECT INSERT('MySQL', 1, 2, 'Post') AS result; -- PostSQL
~~~
If position is beyond the string length, the original is returned. If the replacement is shorter than the removed portion, the result also becomes shorter.

Compare with the SQL statement INSERT INTO: the function INSERT() edits a string expression, while the statement adds table rows.

~~~sql
SELECT INSERT(product_name, 1, 4, 'New ')
FROM products;
~~~

## Questions with answers
1. Is position zero-based? No, positions start at 1.
2. Does this function change the stored value? No, not by itself.
3. What does length specify? How many original characters to replace.

## Exercises with solutions
1. Replace characters 2 and 3 in 'ABCDE' with 'xy'.
~~~sql
SELECT INSERT('ABCDE', 2, 2, 'xy') AS result; -- AxyDE
~~~
2. Replace the first three characters of a code.
~~~sql
SELECT INSERT('SKU-998', 1, 3, 'NEW') AS updated_code;
~~~

## Coding challenge: mask an identifier
Show an email-like value with its first five characters replaced by asterisks.
~~~sql
SELECT INSERT('reader@example.test', 1, 5, '*****') AS masked_text;
~~~
The expression changes only the returned text; it does not update a user record.](./076-find-substrings-with-instr.md) |

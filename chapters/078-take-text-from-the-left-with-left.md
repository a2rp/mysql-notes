# Chapter 078 - Take Text from the Left with LEFT

| [Previous: Use CHARACTER_LENGTH as a Clear Alias](./077-use-character-length-alias.md) | [Next: Join Text with CONCAT_WS](./079-join-text-with-concat-ws.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 077
**Core idea:** Take Text from the Left with LEFT with practical query examples and solved practice.

## The idea
LEFT(text, count) returns the first count characters from the beginning of the text.

## Examples
~~~sql
SELECT LEFT('database', 4) AS prefix; -- data
SELECT LEFT('MySQL', 1) AS first_character; -- M
~~~
Use with a column:
~~~sql
SELECT product_name, LEFT(product_name, 5) AS short_label
FROM products;
~~~
A count of zero or less returns an empty string; a count longer than the text returns the whole text.

## Questions with answers
1. Which side does LEFT read from? The start of the string.
2. What does LEFT('hello', 2) return? 'he'.
3. Does it modify stored text? No.

## Exercises with solutions
1. Return the first three characters of 'Compass'.
~~~sql
SELECT LEFT('Compass', 3); -- Com
~~~
2. Show the first four characters of each product name.
~~~sql
SELECT product_name, LEFT(product_name, 4) AS prefix
FROM products;
~~~

## Coding challenge: category prefixes
~~~sql
SELECT product_name, LEFT(category, 2) AS category_prefix
FROM products;
~~~
The expression extracts two leading characters from each category.

| [Previous: Use CHARACTER_LENGTH as a Clear Alias](./077-use-character-length-alias.md) | [Next: Join Text with CONCAT_WS](./079-join-text-with-concat-ws.md) |
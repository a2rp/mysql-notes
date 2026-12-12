# Chapter 086 - Repeat Text with REPEAT

| [Previous: Search with POSITION](./085-search-with-position.md) | [Next: Replace Text with REPLACE](./087-replace-text-with-replace.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 085
**Core idea:** Repeat Text with REPEAT with practical query examples and solved practice.

## The idea
REPEAT(text, count) repeats text count times. A zero or negative count returns an empty string; a NULL argument returns NULL.

## Examples
~~~sql
SELECT REPEAT('ha', 3); -- hahaha
SELECT REPEAT('-', 8); -- --------
SELECT REPEAT('x', 0); -- empty string
~~~
Use a capped count to make a text bar:
~~~sql
SELECT product_name,
       REPEAT('*', LEAST(stock, 20)) AS stock_bar
FROM products;
~~~
LEAST prevents a very large quantity from producing an oversized display.

## Questions with answers
1. What does REPEAT('ab', 2) return? 'abab'.
2. What does count 0 return? Empty text.
3. Does it update a column? No.

## Exercises with solutions
1. Create a five-character equals divider.
~~~sql
SELECT REPEAT('=', 5);
~~~
2. Create three dots.
~~~sql
SELECT REPEAT('.', 3);
~~~

## Coding challenge: stock indicator
~~~sql
SELECT product_name,
       REPEAT('+', LEAST(stock, 10)) AS stock_indicator
FROM products
ORDER BY stock DESC;
~~~

| [Previous: Search with POSITION](./085-search-with-position.md) | [Next: Replace Text with REPLACE](./087-replace-text-with-replace.md) |
## References

- [REPEAT() function](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html#function_repeat)

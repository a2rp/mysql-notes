# Chapter 089 - Take Text from the Right with RIGHT

| [Previous: Reverse Text with REVERSE](./088-reverse-text-with-reverse.md) | [Next: Pad Text on the Right with RPAD](./090-pad-text-on-the-right-with-rpad.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 088
**Core idea:** Take Text from the Right with RIGHT with practical query examples and solved practice.

## The idea
RIGHT(text, count) returns the final count characters from the end of a string.

## Examples
~~~sql
SELECT RIGHT('database', 4); -- base
SELECT RIGHT('INV-0042', 4); -- 0042
~~~
Use it to display suffixes:
~~~sql
SELECT product_name, RIGHT(product_name, 3) AS suffix
FROM products;
~~~
A nonpositive count returns empty text; a count longer than the string returns the whole string.

## Questions with answers
1. Which end does RIGHT read from? The end/right side.
2. What does RIGHT('hello', 2) return? 'lo'.
3. Does it alter stored data? No.

## Exercises with solutions
1. Return the last four characters.
~~~sql
SELECT RIGHT('ABCD1234', 4); -- 1234
~~~
2. Return the last two characters of postal codes.
~~~sql
SELECT postal_code, RIGHT(postal_code, 2)
FROM addresses;
~~~

## Coding challenge: SKU suffix report
~~~sql
SELECT sku, RIGHT(sku, 3) AS sku_suffix
FROM inventory_items
ORDER BY sku;
~~~

| [Previous: Reverse Text with REVERSE](./088-reverse-text-with-reverse.md) | [Next: Pad Text on the Right with RPAD](./090-pad-text-on-the-right-with-rpad.md) |
## References

- [RIGHT() function](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html#function_right)

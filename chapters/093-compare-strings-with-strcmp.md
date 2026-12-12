# Chapter 093 - Compare Strings with STRCMP

| [Previous: Create Spacing with SPACE](./092-create-spacing-with-space.md) | [Next: Extract Text with SUBSTR](./094-extract-text-with-substr.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 092
**Core idea:** Compare Strings with STRCMP with practical query examples and solved practice.

## The idea
STRCMP(first, second) compares strings and returns -1 when the first sorts before the second, 0 when they compare equal, and 1 when it sorts after. Collation affects ordering.

## Examples
~~~sql
SELECT STRCMP('apple', 'banana'); -- -1
SELECT STRCMP('same', 'same'); -- 0
SELECT STRCMP('pear', 'apple'); -- 1
~~~
Compare in a query:
~~~sql
SELECT STRCMP('Asha', 'Asha') = 0 AS names_match;
~~~
For ordinary filters, direct equality is often clearer:
~~~sql
SELECT customer_name FROM customers
WHERE customer_name = 'Asha Rao';
~~~

## NULL behavior
If either argument is NULL, STRCMP returns NULL.

## Questions with answers
1. What does 0 mean? Values compare equal under the active collation.
2. What does -1 mean? The first value sorts before the second.
3. Does it always compare raw character codes? No, collation affects comparison.

## Exercises with solutions
1. Compare cat with dog.
~~~sql
SELECT STRCMP('cat', 'dog'); -- -1
~~~
2. Find codes equal to a target.
~~~sql
SELECT code FROM inventory_codes
WHERE STRCMP(code, 'AB-10') = 0;
~~~

## Coding challenge: classify names relative to a label
~~~sql
SELECT product_name,
       STRCMP(product_name, 'Desk Lamp') AS sort_relation
FROM products;
~~~

| [Previous: Create Spacing with SPACE](./092-create-spacing-with-space.md) | [Next: Extract Text with SUBSTR](./094-extract-text-with-substr.md) |
## References

- [STRCMP() function](https://dev.mysql.com/doc/refman/8.4/en/string-comparison-functions.html#function_strcmp)

# Chapter 093 - Compare Strings with STRCMP

| [Previous: Create Spacing with SPACE](./092-create-spacing-with-space.md) | [Next: ## The idea
STRCMP(first, second) compares two strings and returns -1 if the first sorts before the second, 0 if they compare equal, and 1 if the first sorts after the second. String comparison follows the applicable collation.

## Examples
~~~sql
SELECT STRCMP('apple', 'banana') AS comparison; -- -1
SELECT STRCMP('same', 'same') AS comparison; -- 0
SELECT STRCMP('pear', 'apple') AS comparison; -- 1
~~~

It can be used in a SELECT expression:
~~~sql
SELECT STRCMP('Asha', 'Asha') = 0 AS names_match;
~~~

For ordinary filtering, direct comparison is often easier to read:
~~~sql
SELECT customer_name
FROM customers
WHERE customer_name = 'Asha Rao';
~~~

## NULL behavior
If either argument is NULL, STRCMP returns NULL. Use explicit NULL checks when missing values are possible.

## Questions with answers
1. What does STRCMP return for equal strings? 0.
2. What does -1 mean? The first string sorts before the second under the comparison rules.
3. Does it compare raw character codes only? Not necessarily; collation affects string ordering.

## Exercises with solutions
1. Compare 'cat' and 'dog'.
~~~sql
SELECT STRCMP('cat', 'dog'); -- -1
~~~
2. Return rows whose code equals a target.
~~~sql
SELECT code
FROM inventory_codes
WHERE STRCMP(code, 'AB-10') = 0;
~~~

## Coding challenge: classify a label comparison
Compare each product name with the label 'Desk Lamp'.
~~~sql
SELECT product_name,
       STRCMP(product_name, 'Desk Lamp') AS sort_relation
FROM products;
~~~
The result indicates whether each value sorts before, equal to, or after the chosen label.](./094-extract-text-with-substr.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 092
**Core idea:** Compare Strings with STRCMP with practical query examples and solved practice.

undefined

| [Previous: Create Spacing with SPACE](./092-create-spacing-with-space.md) | [Next: ## The idea
STRCMP(first, second) compares two strings and returns -1 if the first sorts before the second, 0 if they compare equal, and 1 if the first sorts after the second. String comparison follows the applicable collation.

## Examples
~~~sql
SELECT STRCMP('apple', 'banana') AS comparison; -- -1
SELECT STRCMP('same', 'same') AS comparison; -- 0
SELECT STRCMP('pear', 'apple') AS comparison; -- 1
~~~

It can be used in a SELECT expression:
~~~sql
SELECT STRCMP('Asha', 'Asha') = 0 AS names_match;
~~~

For ordinary filtering, direct comparison is often easier to read:
~~~sql
SELECT customer_name
FROM customers
WHERE customer_name = 'Asha Rao';
~~~

## NULL behavior
If either argument is NULL, STRCMP returns NULL. Use explicit NULL checks when missing values are possible.

## Questions with answers
1. What does STRCMP return for equal strings? 0.
2. What does -1 mean? The first string sorts before the second under the comparison rules.
3. Does it compare raw character codes only? Not necessarily; collation affects string ordering.

## Exercises with solutions
1. Compare 'cat' and 'dog'.
~~~sql
SELECT STRCMP('cat', 'dog'); -- -1
~~~
2. Return rows whose code equals a target.
~~~sql
SELECT code
FROM inventory_codes
WHERE STRCMP(code, 'AB-10') = 0;
~~~

## Coding challenge: classify a label comparison
Compare each product name with the label 'Desk Lamp'.
~~~sql
SELECT product_name,
       STRCMP(product_name, 'Desk Lamp') AS sort_relation
FROM products;
~~~
The result indicates whether each value sorts before, equal to, or after the chosen label.](./094-extract-text-with-substr.md) |

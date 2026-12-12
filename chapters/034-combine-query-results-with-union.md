# Chapter 034 - Combine Query Results with UNION

| [Previous: Compare Rows with a Self Join](./033-compare-rows-with-a-self-join.md) | [Next: Keep Duplicate Results with UNION ALL](./035-keep-duplicate-results-with-union-all.md) |
| --- | ---: |

**Course section:** MySQL queries and relationships
**Prerequisites:** Chapter 033
**Core idea:** Combine Query Results with UNION with clear queries and practical examples.

## The idea

UNION combines the result rows from two or more SELECT statements and removes duplicate rows. Each SELECT must return the same number of columns, in compatible types, and in the same order.

## Combine compatible result sets

~~~sql
SELECT city AS location FROM customers
UNION
SELECT city AS location FROM suppliers;
~~~

If a city appears in both results, UNION returns it once.

## Combine labeled rows

~~~sql
SELECT customer_name AS person, 'Customer' AS source
FROM customers
UNION
SELECT supplier_name AS person, 'Supplier' AS source
FROM suppliers;
~~~

The output columns use names from the first SELECT.

## Sort the combined result

Put one ORDER BY at the end:

~~~sql
SELECT city AS location FROM customers
UNION
SELECT city AS location FROM suppliers
ORDER BY location;
~~~

## Questions with answers

1. How many columns must each SELECT return? The same number.
2. Does UNION keep duplicates? No, it removes duplicate result rows.
3. Where does ORDER BY go? At the end of the entire UNION query.

## Exercises with solutions

1. Combine customer and supplier names into one deduplicated column.

~~~sql
SELECT customer_name AS name FROM customers
UNION
SELECT supplier_name AS name FROM suppliers;
~~~

2. Combine two numeric lists and sort them.

~~~sql
SELECT score FROM quiz_a
UNION
SELECT score FROM quiz_b
ORDER BY score DESC;
~~~

## Coding challenge: people directory

Create one list of customer and supplier names, labeling their source, then sort by name.

~~~sql
SELECT customer_name AS person_name, 'Customer' AS person_type
FROM customers
UNION
SELECT supplier_name AS person_name, 'Supplier' AS person_type
FROM suppliers
ORDER BY person_name;
~~~

Rows with the same name but different labels are distinct complete result rows.

| [Previous: Compare Rows with a Self Join](./033-compare-rows-with-a-self-join.md) | [Next: Keep Duplicate Results with UNION ALL](./035-keep-duplicate-results-with-union-all.md) |
| --- | ---: |
## References

- [UNION clause](https://dev.mysql.com/doc/refman/8.4/en/union.html)

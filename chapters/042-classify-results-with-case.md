# Chapter 042 - Classify Results with CASE

| [Previous: Copy Query Results with INSERT INTO SELECT](./041-copy-query-results-with-insert-into-select.md) | [Next: Fill Missing Results with IFNULL](./043-fill-missing-results-with-ifnull.md) |
| --- | ---: |

**Course section:** MySQL queries and relationships
**Prerequisites:** Chapter 041
**Core idea:** Classify Results with CASE with clear queries and practical examples.

## The idea

CASE evaluates conditions and returns a value for the first matching branch. It is SQL's conditional expression and can be used in SELECT, ORDER BY, and other expressions.

## Searched CASE

~~~sql
SELECT product_name, price,
       CASE
         WHEN price >= 1000 THEN 'Premium'
         WHEN price >= 300 THEN 'Standard'
         ELSE 'Budget'
       END AS price_band
FROM products;
~~~

Conditions are checked from top to bottom. The first true branch wins.

## Simple CASE

~~~sql
SELECT product_name, category,
       CASE category
         WHEN 'Stationery' THEN 'Paper goods'
         WHEN 'Outdoor' THEN 'Adventure gear'
         ELSE 'Other'
       END AS category_group
FROM products;
~~~

## Use CASE in ordering

~~~sql
SELECT product_name, stock
FROM products
ORDER BY CASE WHEN stock = 0 THEN 1 ELSE 0 END,
         product_name;
~~~

This places available products first.

## Questions with answers

1. Which branch is returned? The first matching WHEN branch.
2. What does ELSE do? Supplies the result when no WHEN condition matches; without ELSE, unmatched rows return NULL.
3. Can CASE produce a label? Yes, each branch can return a text value.

## Exercises with solutions

1. Label products as Available or Out of stock.

~~~sql
SELECT product_name,
       CASE WHEN stock > 0 THEN 'Available'
            ELSE 'Out of stock'
       END AS availability
FROM products;
~~~

2. Return a shipping class based on weight.

~~~sql
SELECT item_name,
       CASE WHEN weight_kg < 1 THEN 'Light'
            WHEN weight_kg < 5 THEN 'Medium'
            ELSE 'Heavy'
       END AS shipping_class
FROM items;
~~~

## Coding challenge: inventory action list

Show product name, stock, and a useful action label for each product.

~~~sql
SELECT product_name, stock,
       CASE
         WHEN stock = 0 THEN 'Restock now'
         WHEN stock < 10 THEN 'Restock soon'
         ELSE 'Stock is healthy'
       END AS inventory_action
FROM products
ORDER BY stock, product_name;
~~~

The CASE expression turns numeric stock levels into readable guidance.

| [Previous: Copy Query Results with INSERT INTO SELECT](./041-copy-query-results-with-insert-into-select.md) | [Next: Fill Missing Results with IFNULL](./043-fill-missing-results-with-ifnull.md) |
| --- | ---: |
## References

- [CASE operator](https://dev.mysql.com/doc/refman/8.4/en/flow-control-functions.html#operator_case)

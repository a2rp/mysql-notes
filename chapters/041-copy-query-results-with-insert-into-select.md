# Chapter 041 - Copy Query Results with INSERT INTO SELECT

| [Previous: Require Every Comparison with ALL](./040-require-every-comparison-with-all.md) | [Next: Classify Results with CASE](./042-classify-results-with-case.md) |
| --- | ---: |

**Course section:** MySQL queries and relationships
**Prerequisites:** Chapter 040
**Core idea:** Copy Query Results with INSERT INTO SELECT with clear queries and practical examples.

## The idea

INSERT INTO SELECT copies rows returned by a query into an existing table. The target table must already exist, and the selected columns must match the target columns in number, order, and compatible types.

## Copy selected columns

~~~sql
INSERT INTO archived_products (product_id, product_name, price)
SELECT product_id, product_name, price
FROM products
WHERE stock = 0;
~~~

The destination table might be defined like this:

~~~sql
CREATE TABLE archived_products (
  product_id INT,
  product_name VARCHAR(100),
  price DECIMAL(10, 2)
);
~~~

## Copy rows while transforming data

~~~sql
INSERT INTO affordable_products (product_name, price)
SELECT product_name, price
FROM products
WHERE price < 500;
~~~

You can also insert calculated or constant values:

~~~sql
INSERT INTO product_labels (product_name, label)
SELECT product_name, 'In stock'
FROM products
WHERE stock > 0;
~~~

## Prevent accidental duplicate copies

Choose a suitable uniqueness rule and filter or use a duplicate-handling strategy appropriate to the table. Always inspect the SELECT result before running the INSERT.

~~~sql
SELECT product_id, product_name, price
FROM products
WHERE stock = 0;
~~~

## Questions with answers

1. Must the destination table exist? Yes.
2. What should match between source and target? The number, order, and compatible types of selected columns.
3. Why run the SELECT first? To preview exactly which rows would be inserted.

## Exercises with solutions

1. Copy names and prices for products above 500.

~~~sql
INSERT INTO premium_products (product_name, price)
SELECT product_name, price
FROM products
WHERE price > 500;
~~~

2. Copy all category names into a category snapshot table.

~~~sql
INSERT INTO category_snapshot (category_name)
SELECT DISTINCT category
FROM products;
~~~

## Coding challenge: snapshot out-of-stock products

Preview and then copy out-of-stock products into an archive table.

~~~sql
SELECT product_id, product_name, price
FROM products
WHERE stock = 0;

INSERT INTO archived_products (product_id, product_name, price)
SELECT product_id, product_name, price
FROM products
WHERE stock = 0;
~~~

The preview helps confirm the filter before data is changed.

| [Previous: Require Every Comparison with ALL](./040-require-every-comparison-with-all.md) | [Next: Classify Results with CASE](./042-classify-results-with-case.md) |
| --- | ---: |
## References

- [INSERT ... SELECT](https://dev.mysql.com/doc/refman/8.4/en/insert-select.html)

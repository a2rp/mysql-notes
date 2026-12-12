# Chapter 027 - Rename Result Columns with Aliases

| [Previous: Filter Ranges with BETWEEN](./026-filter-ranges-with-between.md) | [Next: Combine Related Rows with JOIN](./028-combine-related-rows-with-join.md) |
| --- | ---: |

**Course section:** MySQL queries and relationships
**Prerequisites:** Chapter 026
**Core idea:** Rename Result Columns with Aliases with clear queries and practical examples.

## The idea

An alias gives a temporary name to a column or table within one query. It improves report headings and can make longer queries easier to read. An alias does not rename the stored database column.

## Alias a result column

~~~sql
SELECT product_name AS item, price AS unit_price
FROM products;
~~~

AS is optional in MySQL, but using it makes the alias easier to spot.

## Alias a calculated expression

~~~sql
SELECT product_name,
       price * stock AS inventory_value
FROM products;
~~~

An alias can be used for ordering:

~~~sql
SELECT category, AVG(price) AS average_price
FROM products
GROUP BY category
ORDER BY average_price DESC;
~~~

## Alias a table

~~~sql
SELECT p.product_name, p.price
FROM products AS p
WHERE p.stock > 0;
~~~

Table aliases are especially useful when a query uses multiple tables.

## Spaces and reserved words

For a heading with spaces, use backticks:

~~~sql
SELECT price * stock AS `Stock Value`
FROM products;
~~~

Prefer simple aliases without spaces in reusable SQL.

## Questions with answers

1. Does an alias change the table definition? No, it only labels a value in this query result.
2. Why use table aliases? They shorten qualified column names and clarify which table a column comes from.
3. Is AS required in MySQL? No, but it improves readability.

## Exercises with solutions

1. Show product_name under the heading item_name.

~~~sql
SELECT product_name AS item_name FROM products;
~~~

2. Show each product's total stock value.

~~~sql
SELECT product_name, price * stock AS stock_value
FROM products;
~~~

## Coding challenge: category summary labels

Show each category and its average product price with friendly column names.

~~~sql
SELECT category AS product_category,
       ROUND(AVG(price), 2) AS average_price
FROM products
GROUP BY category
ORDER BY average_price DESC;
~~~

The aliases make both the category and calculated result clear to report readers.

| [Previous: Filter Ranges with BETWEEN](./026-filter-ranges-with-between.md) | [Next: Combine Related Rows with JOIN](./028-combine-related-rows-with-join.md) |
| --- | ---: |
## References

- [SELECT column aliases](https://dev.mysql.com/doc/refman/8.4/en/select.html)

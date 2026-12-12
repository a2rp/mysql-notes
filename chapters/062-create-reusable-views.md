# Chapter 062 - Create Reusable Views

| [Previous: Work with MySQL Dates](./061-work-with-mysql-dates.md) | [Next: Understand SQL Injection](./063-understand-sql-injection.md) |
| --- | ---: |

**Course section:** Databases, tables, and integrity
**Prerequisites:** Chapter 061
**Core idea:** Create Reusable Views with clear rules, examples, and practical SQL.

## The idea

A view is a named query that behaves like a virtual table. A normal view stores its definition, not a separate copy of the query's result rows.

## Create a view

~~~sql
CREATE VIEW available_products AS
SELECT product_id, product_name, category, price
FROM products
WHERE stock > 0;
~~~

Query it like a table:

~~~sql
SELECT product_name, price
FROM available_products
WHERE category = 'Stationery'
ORDER BY price;
~~~

## Replace or remove a view

~~~sql
CREATE OR REPLACE VIEW available_products AS
SELECT product_id, product_name, category, price
FROM products
WHERE stock > 0 AND price < 2000;
~~~

~~~sql
DROP VIEW IF EXISTS available_products;
~~~

## Why use views?

Views can simplify repeated queries and expose only selected columns to users with appropriate database privileges. A view is not automatically a security boundary; manage permissions carefully.

## Questions with answers

1. Does a regular view store a separate copy of all result rows? No, it stores a query definition.
2. How do you query a view? Use SELECT as you would with a table.
3. Can a view limit which columns are exposed? Yes, its SELECT can include only chosen columns.

## Exercises with solutions

1. Create a view showing only active employees.

~~~sql
CREATE VIEW active_employees AS
SELECT employee_id, employee_name, department_id
FROM employees
WHERE is_active = 1;
~~~

2. Query an existing view.

~~~sql
SELECT * FROM active_employees;
~~~

## Coding challenge: public catalog view

Create a view that exposes product name, category, and price while hiding internal stock and supplier fields.

~~~sql
CREATE VIEW public_product_catalog AS
SELECT product_name, category, price
FROM products;
~~~

A user with permission to this view can read these selected columns without needing direct access to every products column.

| [Previous: Work with MySQL Dates](./061-work-with-mysql-dates.md) | [Next: Understand SQL Injection](./063-understand-sql-injection.md) |
## References

- [CREATE VIEW](https://dev.mysql.com/doc/refman/8.4/en/create-view.html)

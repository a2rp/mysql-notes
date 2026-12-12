# Chapter 028 - Combine Related Rows with JOIN

| [Previous: Rename Result Columns with Aliases](./027-rename-result-columns-with-aliases.md) | [Next: Match Rows with INNER JOIN](./029-match-rows-with-inner-join.md) |
| --- | ---: |

**Course section:** MySQL queries and relationships
**Prerequisites:** Chapter 027
**Core idea:** Combine Related Rows with JOIN with clear queries and practical examples.

## The idea

A JOIN combines rows from tables using a relationship between columns. A typical relationship connects a primary key in one table to a foreign key in another.

Imagine these tables:

~~~sql
CREATE TABLE categories (
  category_id INT PRIMARY KEY,
  category_name VARCHAR(60) NOT NULL
);

CREATE TABLE items (
  item_id INT PRIMARY KEY,
  item_name VARCHAR(100) NOT NULL,
  category_id INT,
  FOREIGN KEY (category_id) REFERENCES categories(category_id)
);
~~~

## Join matching records

~~~sql
SELECT i.item_name, c.category_name
FROM items AS i
JOIN categories AS c
  ON i.category_id = c.category_id;
~~~

JOIN without a type means INNER JOIN in MySQL: only matching pairs are returned.

## Use qualified column names

If both tables have a column named id, qualify it with a table name or alias:

~~~sql
SELECT i.item_id, i.item_name, c.category_name
FROM items AS i
JOIN categories AS c
  ON i.category_id = c.category_id;
~~~

## Join more than two tables

~~~sql
SELECT o.order_id, c.customer_name, p.product_name
FROM orders AS o
JOIN customers AS c ON c.customer_id = o.customer_id
JOIN products AS p ON p.product_id = o.product_id;
~~~

## Questions with answers

1. What does the ON clause specify? The condition that relates rows from the joined tables.
2. Why qualify a column? To identify its table and avoid ambiguous names.
3. What does plain JOIN mean in MySQL? INNER JOIN.

## Exercises with solutions

1. Join employees to departments by department_id.

~~~sql
SELECT e.employee_name, d.department_name
FROM employees AS e
JOIN departments AS d
  ON e.department_id = d.department_id;
~~~

2. List order identifiers with matching customer names.

~~~sql
SELECT o.order_id, c.customer_name
FROM orders AS o
JOIN customers AS c
  ON o.customer_id = c.customer_id;
~~~

## Coding challenge: item and category catalog

Use the categories and items tables above to show each item's name, its category name, and sort by category then item.

~~~sql
SELECT c.category_name, i.item_name
FROM categories AS c
JOIN items AS i
  ON i.category_id = c.category_id
ORDER BY c.category_name, i.item_name;
~~~

This result is limited to items that have a matching category record.

| [Previous: Rename Result Columns with Aliases](./027-rename-result-columns-with-aliases.md) | [Next: Match Rows with INNER JOIN](./029-match-rows-with-inner-join.md) |
| --- | ---: |
## References

- [JOIN clause](https://dev.mysql.com/doc/refman/8.4/en/join.html)

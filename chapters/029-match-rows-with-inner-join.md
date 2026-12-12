# Chapter 029 - Match Rows with INNER JOIN

| [Previous: Combine Related Rows with JOIN](./028-combine-related-rows-with-join.md) | [Next: Keep Left-Side Rows with LEFT JOIN](./030-keep-left-side-rows-with-left-join.md) |
| --- | ---: |

**Course section:** MySQL queries and relationships
**Prerequisites:** Chapter 028
**Core idea:** Match Rows with INNER JOIN with clear queries and practical examples.

## The idea

INNER JOIN returns only row pairs for which the join condition matches in both tables. Unmatched rows on either side are excluded.

## Basic syntax

~~~sql
SELECT columns
FROM first_table AS a
INNER JOIN second_table AS b
  ON a.key_column = b.key_column;
~~~

## Practical example

Using categories(category_id, category_name) and items(item_id, item_name, category_id):

~~~sql
SELECT i.item_name, c.category_name
FROM items AS i
INNER JOIN categories AS c
  ON i.category_id = c.category_id;
~~~

If an item has no matching category, it does not appear. If a category has no items, it does not appear either.

## Add filters and ordering

~~~sql
SELECT i.item_name, c.category_name
FROM items AS i
INNER JOIN categories AS c
  ON i.category_id = c.category_id
WHERE c.category_name = 'Outdoor'
ORDER BY i.item_name;
~~~

## Questions with answers

1. What happens to unmatched rows in an INNER JOIN? They are not included.
2. Can INNER JOIN use a condition besides equality? Yes, although equality on related keys is common.
3. Is JOIN equivalent to INNER JOIN in MySQL? Yes.

## Exercises with solutions

1. Show matching students and class names.

~~~sql
SELECT s.student_name, c.class_name
FROM students AS s
INNER JOIN classes AS c
  ON s.class_id = c.class_id;
~~~

2. Show products only when their supplier exists.

~~~sql
SELECT p.product_name, s.supplier_name
FROM products AS p
INNER JOIN suppliers AS s
  ON p.supplier_id = s.supplier_id;
~~~

## Coding challenge: active category catalog

Return matching items and categories for a chosen category name, ordered by item name.

~~~sql
SELECT i.item_name, c.category_name
FROM items AS i
INNER JOIN categories AS c
  ON i.category_id = c.category_id
WHERE c.category_name = 'Stationery'
ORDER BY i.item_name;
~~~

INNER JOIN ensures every result has a related category.

| [Previous: Combine Related Rows with JOIN](./028-combine-related-rows-with-join.md) | [Next: Keep Left-Side Rows with LEFT JOIN](./030-keep-left-side-rows-with-left-join.md) |
| --- | ---: |
## References

- [INNER JOIN](https://dev.mysql.com/doc/refman/8.4/en/join.html)

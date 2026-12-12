# Chapter 031 - Keep Right-Side Rows with RIGHT JOIN

| [Previous: Keep Left-Side Rows with LEFT JOIN](./030-keep-left-side-rows-with-left-join.md) | [Next: Generate Combinations with CROSS JOIN](./032-generate-combinations-with-cross-join.md) |
| --- | ---: |

**Course section:** MySQL queries and relationships
**Prerequisites:** Chapter 030
**Core idea:** Keep Right-Side Rows with RIGHT JOIN with clear queries and practical examples.

## The idea

RIGHT JOIN preserves every row from the table on the right and includes matching rows from the left. Left-side columns become NULL when no match exists.

## Example

~~~sql
SELECT i.item_name, c.category_name
FROM items AS i
RIGHT JOIN categories AS c
  ON i.category_id = c.category_id
ORDER BY c.category_name, i.item_name;
~~~

Every category is returned, including categories with no item. This is equivalent in intent to reversing the tables and using LEFT JOIN:

~~~sql
SELECT c.category_name, i.item_name
FROM categories AS c
LEFT JOIN items AS i
  ON i.category_id = c.category_id;
~~~

Many teams prefer LEFT JOIN because the preserved table stays on the left and the query is often easier to read.

## Find right-side rows without a match

~~~sql
SELECT c.category_name
FROM items AS i
RIGHT JOIN categories AS c
  ON i.category_id = c.category_id
WHERE i.item_id IS NULL;
~~~

## Questions with answers

1. Which table is preserved by RIGHT JOIN? The table written on its right.
2. What happens to missing left matches? The left-side columns are NULL.
3. Can RIGHT JOIN be rewritten as LEFT JOIN? Yes, swap the table order and reverse the join direction.

## Exercises with solutions

1. Show all courses and any enrolled students.

~~~sql
SELECT s.student_name, c.course_name
FROM students AS s
RIGHT JOIN courses AS c
  ON s.course_id = c.course_id;
~~~

2. Find courses with no students.

~~~sql
SELECT c.course_name
FROM students AS s
RIGHT JOIN courses AS c
  ON s.course_id = c.course_id
WHERE s.student_id IS NULL;
~~~

## Coding challenge: all suppliers and their products

List every supplier, with product names where a match exists.

~~~sql
SELECT s.supplier_name, p.product_name
FROM products AS p
RIGHT JOIN suppliers AS s
  ON p.supplier_id = s.supplier_id
ORDER BY s.supplier_name, p.product_name;
~~~

The supplier side is preserved even if a supplier has not supplied any product.

| [Previous: Keep Left-Side Rows with LEFT JOIN](./030-keep-left-side-rows-with-left-join.md) | [Next: Generate Combinations with CROSS JOIN](./032-generate-combinations-with-cross-join.md) |
| --- | ---: |
## References

- [RIGHT JOIN](https://dev.mysql.com/doc/refman/8.4/en/join.html)

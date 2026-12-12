# Chapter 030 - Keep Left-Side Rows with LEFT JOIN

| [Previous: Match Rows with INNER JOIN](./029-match-rows-with-inner-join.md) | [Next: Keep Right-Side Rows with RIGHT JOIN](./031-keep-right-side-rows-with-right-join.md) |
| --- | ---: |

**Course section:** MySQL queries and relationships
**Prerequisites:** Chapter 029
**Core idea:** Keep Left-Side Rows with LEFT JOIN with clear queries and practical examples.

## The idea

LEFT JOIN returns every row from the left table and matching rows from the right table. If there is no match, the right-side columns contain NULL.

## Example

Use categories(category_id, category_name) and items(item_id, item_name, category_id):

~~~sql
SELECT c.category_name, i.item_name
FROM categories AS c
LEFT JOIN items AS i
  ON i.category_id = c.category_id
ORDER BY c.category_name, i.item_name;
~~~

A category with no items still appears, with NULL for item_name.

## Find unmatched left-side rows

~~~sql
SELECT c.category_name
FROM categories AS c
LEFT JOIN items AS i
  ON i.category_id = c.category_id
WHERE i.item_id IS NULL;
~~~

This finds categories that currently have no items.

## Important filter placement

A right-table filter in WHERE can remove NULL-extended rows and make the result behave like an inner join:

~~~sql
-- Keeps all categories, but matches only active items
SELECT c.category_name, i.item_name
FROM categories AS c
LEFT JOIN items AS i
  ON i.category_id = c.category_id
 AND i.is_active = 1;
~~~

## Questions with answers

1. Which side is preserved? Every row from the table before LEFT JOIN.
2. What appears for missing right-side matches? NULL in right-side columns.
3. How can you find left rows without a match? Filter a non-NULL right key with IS NULL.

## Exercises with solutions

1. List all departments and any matching employees.

~~~sql
SELECT d.department_name, e.employee_name
FROM departments AS d
LEFT JOIN employees AS e
  ON e.department_id = d.department_id;
~~~

2. Find departments with no employees.

~~~sql
SELECT d.department_name
FROM departments AS d
LEFT JOIN employees AS e
  ON e.department_id = d.department_id
WHERE e.employee_id IS NULL;
~~~

## Coding challenge: complete category catalog

Show every category, including empty categories, and count how many items belong to each.

~~~sql
SELECT c.category_name, COUNT(i.item_id) AS item_count
FROM categories AS c
LEFT JOIN items AS i
  ON i.category_id = c.category_id
GROUP BY c.category_id, c.category_name
ORDER BY c.category_name;
~~~

COUNT(right_table_key) ignores NULL, so empty categories correctly receive zero.

| [Previous: Match Rows with INNER JOIN](./029-match-rows-with-inner-join.md) | [Next: Keep Right-Side Rows with RIGHT JOIN](./031-keep-right-side-rows-with-right-join.md) |
| --- | ---: |
## References

- [LEFT JOIN](https://dev.mysql.com/doc/refman/8.4/en/join.html)

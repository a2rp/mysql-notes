# Chapter 072 - Find a Value Position with FIELD

| [Previous: Join Text with CONCAT_WS](./071-join-text-with-concat-ws.md) | [Next: ## The idea
FIELD(search_value, value1, value2, ...) returns the 1-based position of the first matching list value. It returns 0 when there is no match. It is useful for imposing a custom order.

## Examples
~~~sql
SELECT FIELD('green', 'red', 'green', 'blue') AS list_position; -- 2
SELECT FIELD('purple', 'red', 'green', 'blue') AS list_position; -- 0
~~~

Custom sort order:
~~~sql
SELECT product_name, category
FROM products
ORDER BY FIELD(category, 'Outdoor', 'Stationery', 'Home'), product_name;
~~~
Values absent from the list get position 0, so handle them deliberately if they should come last:
~~~sql
ORDER BY FIELD(category, 'Outdoor', 'Stationery', 'Home') = 0,
         FIELD(category, 'Outdoor', 'Stationery', 'Home');
~~~

## Questions with answers
1. Is the position returned zero-based? No, first match returns 1.
2. What means a return value of 0? No listed value matched.
3. Can FIELD define a custom sort order? Yes.

## Exercises with solutions
1. Find the position of 'large' in a list.
~~~sql
SELECT FIELD('large', 'small', 'medium', 'large') AS position; -- 3
~~~
2. Sort priorities as urgent, normal, then low.
~~~sql
SELECT task_name, priority
FROM tasks
ORDER BY FIELD(priority, 'urgent', 'normal', 'low');
~~~

## Coding challenge: preferred category order
Show products with Outdoor first, Stationery second, and all other categories afterward.
~~~sql
SELECT product_name, category
FROM products
ORDER BY FIELD(category, 'Outdoor', 'Stationery') = 0,
         FIELD(category, 'Outdoor', 'Stationery'),
         product_name;
~~~
The first sort expression pushes unlisted categories after the chosen ones.](./073-search-a-comma-list-with-find-in-set.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 071
**Core idea:** Find a Value Position with FIELD with practical query examples and solved practice.

undefined

| [Previous: Join Text with CONCAT_WS](./071-join-text-with-concat-ws.md) | [Next: ## The idea
FIELD(search_value, value1, value2, ...) returns the 1-based position of the first matching list value. It returns 0 when there is no match. It is useful for imposing a custom order.

## Examples
~~~sql
SELECT FIELD('green', 'red', 'green', 'blue') AS list_position; -- 2
SELECT FIELD('purple', 'red', 'green', 'blue') AS list_position; -- 0
~~~

Custom sort order:
~~~sql
SELECT product_name, category
FROM products
ORDER BY FIELD(category, 'Outdoor', 'Stationery', 'Home'), product_name;
~~~
Values absent from the list get position 0, so handle them deliberately if they should come last:
~~~sql
ORDER BY FIELD(category, 'Outdoor', 'Stationery', 'Home') = 0,
         FIELD(category, 'Outdoor', 'Stationery', 'Home');
~~~

## Questions with answers
1. Is the position returned zero-based? No, first match returns 1.
2. What means a return value of 0? No listed value matched.
3. Can FIELD define a custom sort order? Yes.

## Exercises with solutions
1. Find the position of 'large' in a list.
~~~sql
SELECT FIELD('large', 'small', 'medium', 'large') AS position; -- 3
~~~
2. Sort priorities as urgent, normal, then low.
~~~sql
SELECT task_name, priority
FROM tasks
ORDER BY FIELD(priority, 'urgent', 'normal', 'low');
~~~

## Coding challenge: preferred category order
Show products with Outdoor first, Stationery second, and all other categories afterward.
~~~sql
SELECT product_name, category
FROM products
ORDER BY FIELD(category, 'Outdoor', 'Stationery') = 0,
         FIELD(category, 'Outdoor', 'Stationery'),
         product_name;
~~~
The first sort expression pushes unlisted categories after the chosen ones.](./073-search-a-comma-list-with-find-in-set.md) |

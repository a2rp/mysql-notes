# Chapter 072 - Find a Value Position with FIELD

| [Previous: Join Text with CONCAT_WS](./071-join-text-with-concat-ws.md) | [Next: Search a Comma-Separated List with FIND_IN_SET](./073-search-a-comma-list-with-find-in-set.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 071
**Core idea:** Find a Value Position with FIELD with practical query examples and solved practice.

## The idea
FIELD(search_value, value1, value2, ...) returns the 1-based position of the first match. It returns 0 when no value matches.

## Examples
~~~sql
SELECT FIELD('green', 'red', 'green', 'blue') AS position; -- 2
SELECT FIELD('purple', 'red', 'green', 'blue') AS position; -- 0
~~~
Use FIELD to set a custom order:
~~~sql
SELECT product_name, category
FROM products
ORDER BY FIELD(category, 'Outdoor', 'Stationery', 'Home'),
         product_name;
~~~
Unlisted values receive position 0, so push them after listed values when needed:
~~~sql
ORDER BY FIELD(category, 'Outdoor', 'Stationery') = 0,
         FIELD(category, 'Outdoor', 'Stationery');
~~~

## Questions with answers
1. Is the first position 0? No, it is 1.
2. What does 0 indicate? No match.
3. Can FIELD create a custom result order? Yes.

## Exercises with solutions
1. Find 'large' in a list.
~~~sql
SELECT FIELD('large', 'small', 'medium', 'large'); -- 3
~~~
2. Sort tasks urgent, normal, low.
~~~sql
SELECT task_name, priority
FROM tasks
ORDER BY FIELD(priority, 'urgent', 'normal', 'low');
~~~

## Coding challenge: preferred categories
~~~sql
SELECT product_name, category
FROM products
ORDER BY FIELD(category, 'Outdoor', 'Stationery') = 0,
         FIELD(category, 'Outdoor', 'Stationery'),
         product_name;
~~~

| [Previous: Join Text with CONCAT_WS](./071-join-text-with-concat-ws.md) | [Next: Search a Comma-Separated List with FIND_IN_SET](./073-search-a-comma-list-with-find-in-set.md) |
## References

- [FIELD() function](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html#function_field)

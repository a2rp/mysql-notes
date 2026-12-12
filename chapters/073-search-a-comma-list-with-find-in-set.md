# Chapter 073 - Search a Comma-Separated List with FIND_IN_SET

| [Previous: Find a Value Position with FIELD](./072-find-a-value-position-with-field.md) | [Next: Format Numbers for Display with FORMAT](./074-format-numbers-for-display.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 072
**Core idea:** Search a Comma-Separated List with FIND_IN_SET with practical query examples and solved practice.

## The idea
FIND_IN_SET(value, comma_list) searches for an exact comma-delimited item and returns its 1-based position. It returns 0 when absent or when the list is empty, and NULL if either argument is NULL.

## Examples
~~~sql
SELECT FIND_IN_SET('green', 'red,green,blue') AS position; -- 2
SELECT FIND_IN_SET('reed', 'red,green,blue') AS position; -- 0
~~~
It looks for a complete item, not an arbitrary substring:
~~~sql
SELECT member_name
FROM members
WHERE FIND_IN_SET('music', interests) > 0;
~~~

A comma-separated list can be hard to validate, index, and join. For many-to-many data, a separate relationship table is often easier to maintain.

## Questions with answers
1. What does position 2 mean? The item is second in the list.
2. What means 0? No exact item match.
3. Is it a general CSV parser? No.

## Exercises with solutions
1. Find 'sql' in a list.
~~~sql
SELECT FIND_IN_SET('sql', 'html,css,sql'); -- 3
~~~
2. Find rows whose tags contain 'featured'.
~~~sql
SELECT item_name
FROM catalog
WHERE FIND_IN_SET('featured', tags) > 0;
~~~

## Coding challenge: selected labels
~~~sql
SELECT contact_name, labels
FROM contacts
WHERE FIND_IN_SET('priority', labels) > 0
ORDER BY contact_name;
~~~

| [Previous: Find a Value Position with FIELD](./072-find-a-value-position-with-field.md) | [Next: Format Numbers for Display with FORMAT](./074-format-numbers-for-display.md) |
## References

- [FIND_IN_SET() function](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html#function_find-in-set)

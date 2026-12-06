# Chapter 073 - Search a Comma-Separated List with FIND_IN_SET

| [Previous: Find a Value Position with FIELD](./072-find-a-value-position-with-field.md) | [Next: ## The idea
FIND_IN_SET(value, comma_list) searches for an exact item in a comma-separated string and returns its 1-based position. It returns 0 when not found or when the list is empty, and NULL if either argument is NULL.

## Examples
~~~sql
SELECT FIND_IN_SET('green', 'red,green,blue') AS position; -- 2
SELECT FIND_IN_SET('reed', 'red,green,blue') AS position;   -- 0
~~~
The search is for a complete comma-delimited item, not an arbitrary substring.

Use with a legacy comma-list column:
~~~sql
SELECT member_name
FROM members
WHERE FIND_IN_SET('music', interests) > 0;
~~~

## A design caution
A comma-separated list is difficult to validate, index, and join. For many-to-many data, a separate relationship table is usually easier to maintain. FIND_IN_SET is best for a compact value list or for working with an existing schema.

## Questions with answers
1. What does result 2 mean? The value was found as the second item.
2. What is returned when there is no match? 0.
3. Does it search any substring? No, it matches a delimited list item.

## Exercises with solutions
1. Find the position of 'sql' in a list.
~~~sql
SELECT FIND_IN_SET('sql', 'html,css,sql') AS position; -- 3
~~~
2. Find records whose tags contain 'featured'.
~~~sql
SELECT item_name
FROM catalog
WHERE FIND_IN_SET('featured', tags) > 0;
~~~

## Coding challenge: find a selected label
Return contacts whose comma-separated labels contain 'priority'.
~~~sql
SELECT contact_name, labels
FROM contacts
WHERE FIND_IN_SET('priority', labels) > 0
ORDER BY contact_name;
~~~
The comparison to zero converts the position result into a clear match condition.](./074-format-numbers-for-display.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 072
**Core idea:** Search a Comma-Separated List with FIND_IN_SET with practical query examples and solved practice.

undefined

| [Previous: Find a Value Position with FIELD](./072-find-a-value-position-with-field.md) | [Next: ## The idea
FIND_IN_SET(value, comma_list) searches for an exact item in a comma-separated string and returns its 1-based position. It returns 0 when not found or when the list is empty, and NULL if either argument is NULL.

## Examples
~~~sql
SELECT FIND_IN_SET('green', 'red,green,blue') AS position; -- 2
SELECT FIND_IN_SET('reed', 'red,green,blue') AS position;   -- 0
~~~
The search is for a complete comma-delimited item, not an arbitrary substring.

Use with a legacy comma-list column:
~~~sql
SELECT member_name
FROM members
WHERE FIND_IN_SET('music', interests) > 0;
~~~

## A design caution
A comma-separated list is difficult to validate, index, and join. For many-to-many data, a separate relationship table is usually easier to maintain. FIND_IN_SET is best for a compact value list or for working with an existing schema.

## Questions with answers
1. What does result 2 mean? The value was found as the second item.
2. What is returned when there is no match? 0.
3. Does it search any substring? No, it matches a delimited list item.

## Exercises with solutions
1. Find the position of 'sql' in a list.
~~~sql
SELECT FIND_IN_SET('sql', 'html,css,sql') AS position; -- 3
~~~
2. Find records whose tags contain 'featured'.
~~~sql
SELECT item_name
FROM catalog
WHERE FIND_IN_SET('featured', tags) > 0;
~~~

## Coding challenge: find a selected label
Return contacts whose comma-separated labels contain 'priority'.
~~~sql
SELECT contact_name, labels
FROM contacts
WHERE FIND_IN_SET('priority', labels) > 0
ORDER BY contact_name;
~~~
The comparison to zero converts the position result into a clear match condition.](./074-format-numbers-for-display.md) |

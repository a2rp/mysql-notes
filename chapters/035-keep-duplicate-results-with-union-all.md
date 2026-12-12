# Chapter 035 - Keep Duplicate Results with UNION ALL

| [Previous: Combine Query Results with UNION](./034-combine-query-results-with-union.md) | [Next: Group Rows for Summary Results](./036-group-rows-for-summary-results.md) |
| --- | ---: |

**Course section:** MySQL queries and relationships
**Prerequisites:** Chapter 034
**Core idea:** Keep Duplicate Results with UNION ALL with clear queries and practical examples.

## The idea

UNION ALL appends result rows from compatible SELECT statements and keeps duplicates. Like UNION, each SELECT must return the same number of columns with compatible types in the same order.

## Combine lists without removing repeats

~~~sql
SELECT city AS location FROM customers
UNION ALL
SELECT city AS location FROM suppliers;
~~~

If several customers or suppliers share a city, each source row remains in the result.

## Add a source label

~~~sql
SELECT customer_name AS person_name, 'Customer' AS source
FROM customers
UNION ALL
SELECT supplier_name AS person_name, 'Supplier' AS source
FROM suppliers
ORDER BY person_name;
~~~

## UNION or UNION ALL?

Use UNION when duplicate result rows should be removed. Use UNION ALL when duplicates are meaningful or should be retained. UNION ALL usually does less work because it does not deduplicate.

## Questions with answers

1. Does UNION ALL remove duplicate rows? No.
2. What must be compatible across SELECT statements? Column count, order, and data types.
3. How do you sort the final combined result? Add ORDER BY after the final SELECT.

## Exercises with solutions

1. Combine two event tables while retaining repeated event names.

~~~sql
SELECT event_name FROM events_2025
UNION ALL
SELECT event_name FROM events_2026;
~~~

2. Count all names from two lists including repetitions.

~~~sql
SELECT COUNT(*) AS total_rows
FROM (
  SELECT customer_name AS person_name FROM customers
  UNION ALL
  SELECT supplier_name AS person_name FROM suppliers
) AS all_people;
~~~

## Coding challenge: source-aware directory

Combine customer and supplier names, retain every row, label each source, and sort by source then name.

~~~sql
SELECT customer_name AS name, 'Customer' AS source
FROM customers
UNION ALL
SELECT supplier_name AS name, 'Supplier' AS source
FROM suppliers
ORDER BY source, name;
~~~

The source label ensures each row remains understandable even when names repeat.

| [Previous: Combine Query Results with UNION](./034-combine-query-results-with-union.md) | [Next: Group Rows for Summary Results](./036-group-rows-for-summary-results.md) |
| --- | ---: |
## References

- [UNION ALL](https://dev.mysql.com/doc/refman/8.4/en/union.html)

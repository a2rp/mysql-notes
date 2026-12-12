# Chapter 059 - Speed Up Lookups with Indexes

| [Previous: Supply Values with DEFAULT](./058-supply-values-with-default.md) | [Next: Generate IDs with AUTO_INCREMENT](./060-generate-ids-with-auto-increment.md) |
| --- | ---: |

**Course section:** Databases, tables, and integrity
**Prerequisites:** Chapter 058
**Core idea:** Speed Up Lookups with Indexes with clear rules, examples, and practical SQL.

## The idea

An index is an additional data structure MySQL can use to locate rows more efficiently. Indexes can speed up searches and joins, but they consume storage and can make INSERT, UPDATE, and DELETE work harder.

## Create an index

~~~sql
CREATE INDEX idx_books_author
ON books (author);
~~~

A query filtering by author may benefit:

~~~sql
SELECT title
FROM books
WHERE author = 'Mira Sen';
~~~

## Composite index

~~~sql
CREATE INDEX idx_orders_customer_date
ON orders (customer_id, order_date);
~~~

A composite index is ordered by its first column, then the next. It can help filters beginning with customer_id and searches using both columns; it may not help a filter on only order_date as much.

## Unique index

~~~sql
CREATE UNIQUE INDEX uq_members_email
ON members (email);
~~~

A unique index enforces uniqueness as well as supporting lookups.

## Remove an index

~~~sql
DROP INDEX idx_books_author ON books;
~~~

Primary keys and UNIQUE constraints create indexes automatically. Avoid adding duplicate indexes without checking the schema and query patterns.

## Questions with answers

1. What can an index improve? Finding and joining rows for suitable queries.
2. What is a cost of indexes? Extra storage and slower writes.
3. In a composite index on (a, b), which prefix is most directly supported? Searches starting with a, such as a or a with b.

## Exercises with solutions

1. Create an index on a customer email.

~~~sql
CREATE INDEX idx_customers_email ON customers (email);
~~~

2. Create a composite index for customer and order date.

~~~sql
CREATE INDEX idx_orders_customer_date
ON orders (customer_id, order_date);
~~~

## Coding challenge: index an event schedule

Create an index that helps queries filtering events by venue and then sorting by event date.

~~~sql
CREATE INDEX idx_events_venue_date
ON events (venue_id, event_date);
~~~

The column order reflects the common filter-first query pattern. Confirm performance with actual query plans and data sizes.

| [Previous: Supply Values with DEFAULT](./058-supply-values-with-default.md) | [Next: Generate IDs with AUTO_INCREMENT](./060-generate-ids-with-auto-increment.md) |
## References

- [MySQL indexes](https://dev.mysql.com/doc/refman/8.4/en/optimization-indexes.html)

# Chapter 227 - Design Indexes for Real Queries

| [Previous: Chapter 226 - Choose and Inspect MySQL Storage Engines](./226-choose-and-inspect-mysql-storage-engines.md) | [Next: Chapter 228 - Search Articles with Full-Text Indexes](./228-search-articles-with-full-text-indexes.md) |

**Course section:** Database design and operations
**Prerequisites:** Indexes, WHERE, ORDER BY, and EXPLAIN
**Core idea:** An index is a data structure that helps MySQL find or order rows. Good index design starts from real query patterns and balances read speed against storage and write costs.

## Begin with the query, not an index list

Suppose an application often runs:

~~~sql
SELECT order_id, created_at, total
FROM orders
WHERE customer_id = 42
  AND status = 'open'
ORDER BY created_at DESC;
~~~

Before adding indexes, inspect the query plan, table size, frequency, and data distribution. One index may support multiple parts of a query, but no index is guaranteed to be the best choice for every data set.

## Composite indexes and leftmost prefixes

A composite index contains more than one column. Column order matters:

~~~sql
CREATE INDEX idx_orders_customer_status_date
ON orders (customer_id, status, created_at);
~~~

The index can generally help lookups using the leftmost prefix:

- `customer_id`
- `customer_id, status`
- `customer_id, status, created_at`

It is not usually a direct lookup structure for `status` alone because `status` is not the leading column. Design the order from common equality filters, range filters, and sorting needs, then verify with EXPLAIN.

If queries often search only by `status`, that may call for a separate index; do not add it automatically. A low-selectivity column may not be worth indexing alone.

## Equality, range, and sort patterns

For a common pattern like:

~~~sql
SELECT order_id, created_at
FROM orders
WHERE customer_id = 42
  AND created_at >= '2026-01-01'
ORDER BY created_at;
~~~

an index beginning with `customer_id` and then `created_at` may be useful:

~~~sql
CREATE INDEX idx_orders_customer_date
ON orders (customer_id, created_at);
~~~

The optimizer considers the query as a whole. Predicates such as `LIKE '%text'`, expressions over indexed columns, mismatched data types, or functions can limit how an ordinary index is used.

## Covering indexes

An index is covering for a particular query when it contains all columns needed for that query, allowing MySQL to answer it from index entries without fetching the full table row in some plans.

~~~sql
CREATE INDEX idx_orders_customer_status_total
ON orders (customer_id, status, total);

EXPLAIN
SELECT status, total
FROM orders
WHERE customer_id = 42;
~~~

Do not add every selected column to every index. Large indexes need more storage, can reduce cache efficiency, and make writes more expensive.

## Prefix indexes for long text

For a long string column, an index prefix may reduce index size:

~~~sql
CREATE INDEX idx_documents_title_prefix
ON documents (title(40));
~~~

A prefix index compares only the first 40 characters for that key part, so it may not distinguish values that share a prefix. It cannot replace a full unique constraint when uniqueness must apply to the complete string.

## Index expressions with generated columns

When queries repeatedly filter on a derived value, a generated column can make the expression explicit and indexable:

~~~sql
CREATE TABLE contacts (
  contact_id INT PRIMARY KEY,
  email VARCHAR(254) NOT NULL,
  normalized_email VARCHAR(254)
    GENERATED ALWAYS AS (LOWER(email)) STORED,
  INDEX idx_contacts_normalized_email (normalized_email)
);

SELECT contact_id, email
FROM contacts
WHERE normalized_email = LOWER('Mira@example.test');
~~~

Generated-column and functional-index support has version and expression restrictions. Test the exact expression and query plan on the MySQL version you deploy.

## Index JSON properties selectively

A frequently filtered JSON scalar can be exposed as a generated column and indexed:

~~~sql
CREATE TABLE product_options (
  product_id INT PRIMARY KEY,
  details JSON NOT NULL,
  category VARCHAR(40)
    GENERATED ALWAYS AS (JSON_UNQUOTE(JSON_EXTRACT(details, '$.category'))) STORED,
  INDEX idx_product_category (category)
);

SELECT product_id
FROM product_options
WHERE category = 'accessories';
~~~

Use a regular column instead when the attribute is central to the data model. Avoid adding a generated column and index for a JSON property that is rarely queried.

## Invisible indexes for cautious testing

MySQL supports invisible indexes on supported versions. The optimizer ignores an invisible index by default, but the index still occupies space and is maintained as rows change.

~~~sql
ALTER TABLE orders
ALTER INDEX idx_orders_customer_status_date INVISIBLE;

-- After evaluating the effect, make it available again:
ALTER TABLE orders
ALTER INDEX idx_orders_customer_status_date VISIBLE;
~~~

This can help test whether query plans depend on an index before dropping it. It is not the same as deleting the index, and it does not remove the cost of maintaining it.

## Verify index usage

~~~sql
SHOW INDEX FROM orders;

EXPLAIN
SELECT order_id, created_at, total
FROM orders
WHERE customer_id = 42
  AND status = 'open'
ORDER BY created_at DESC;
~~~

Review `possible_keys`, `key`, access type, estimated rows, and extra plan details. Compare plans and measured performance with representative data.

## Costs and common mistakes

- An index uses disk and memory.
- INSERT, UPDATE, and DELETE may need to update affected indexes.
- Too many similar indexes make maintenance harder and can slow writes.
- A composite index's order determines which leftmost prefixes it can support.
- A table scan can be a sensible plan for a small table or a query returning much of the table.
- The optimizer may choose not to use an index when it estimates that another plan costs less.
- Indexing a column that changes constantly has more write cost than indexing a stable lookup key.

## Worked example: support queue

The frequent query selects open tickets for one team, newest first:

~~~sql
SELECT ticket_id, created_at, priority
FROM support_tickets
WHERE team_id = 7
  AND state = 'open'
ORDER BY created_at DESC;
~~~

A candidate index is:

~~~sql
CREATE INDEX idx_tickets_team_state_created
ON support_tickets (team_id, state, created_at);
~~~

Check its plan, test on realistic rows, and retain it only if the measured read improvement justifies its ongoing storage and write cost.

## Quick questions with answers

1. **Why does order matter in a composite index?**
   The optimizer can use the leading columns as leftmost prefixes; a later column alone may not provide the same lookup path.

2. **What is a covering index?**
   An index that contains all data needed by a particular query, potentially avoiding a full-row lookup.

3. **Does an invisible index disappear?**
   No. It remains stored and maintained, but is ignored by the optimizer unless configured otherwise.

4. **Should every WHERE column get an index?**
   No. Consider selectivity, table size, query frequency, and write cost.

5. **When can a generated column help?**
   When a repeated derived expression is frequently filtered or sorted and an index on that value is beneficial.

## Exercises with solutions

### Exercise 1: choose a composite index

A query filters by `account_id` and `created_at` range, then sorts by `created_at`. Suggest a candidate index.

**Solution:**

~~~sql
CREATE INDEX idx_activity_account_created
ON activity (account_id, created_at);
~~~

Verify it using EXPLAIN and representative data.

### Exercise 2: leftmost prefix

Given an index `(region_id, city_id, postal_code)`, can it directly support a lookup by `city_id` alone as a leftmost prefix?

**Solution:** No. `city_id` is the second key part, so it is not a leftmost prefix by itself.

### Exercise 3: understand index cost

Name one cost of adding an index to a table that receives frequent updates.

**Solution:** MySQL must maintain the index when indexed values change, increasing write work; the index also consumes storage.

## Coding challenge: tune a learner lookup

For a `lesson_views` table, a dashboard frequently filters by `learner_id`, then `viewed_at` range, sorts by `viewed_at`, and returns `lesson_id`. Propose an index and write the EXPLAIN query.

**Solved solution:**

~~~sql
CREATE INDEX idx_views_learner_date_lesson
ON lesson_views (learner_id, viewed_at, lesson_id);

EXPLAIN
SELECT lesson_id, viewed_at
FROM lesson_views
WHERE learner_id = 12
  AND viewed_at >= '2026-01-01'
  AND viewed_at < '2026-02-01'
ORDER BY viewed_at;
~~~

The index begins with the equality filter, then the date range and ordering column; `lesson_id` may help make the index covering for the selected columns. Check the plan and actual workload before keeping the extra key part.

## Key takeaways

- Begin with important real queries and inspect their plans.
- Composite indexes are ordered structures; design useful leftmost prefixes.
- Covering, prefix, generated-column, and invisible indexes solve different problems.
- Every index has storage and write costs, so measure before retaining it.

| [Previous: Chapter 226 - Choose and Inspect MySQL Storage Engines](./226-choose-and-inspect-mysql-storage-engines.md) | [Next: Chapter 228 - Search Articles with Full-Text Indexes](./228-search-articles-with-full-text-indexes.md) |
## References

- [Optimization and indexes](https://dev.mysql.com/doc/refman/8.4/en/optimization-indexes.html)

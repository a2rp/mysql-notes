# Chapter 220 - Read Query Plans with EXPLAIN

| [Previous: Chapter 219 - Work with JSON Data](./219-work-with-json-data.md) | [Next: Chapter 221 - Manage MySQL Users, Roles, and Permissions](./221-manage-mysql-users-roles-and-permissions.md) |

**Course section:** Advanced SQL topics
**Prerequisites:** SELECT, WHERE, JOIN, and indexes
**Core idea:** EXPLAIN shows the plan MySQL expects to use for a statement. EXPLAIN ANALYZE runs a SELECT and reports measured execution details.

## Why inspect a query plan?

A query can return correct results and still do unnecessary work. A plan helps answer questions such as:

- Which table will MySQL read first?
- Which index could it use, and which index did it choose?
- How many rows does it estimate it will examine?
- Does it expect to sort or create a temporary result?

The plan is evidence for investigation, not a promise that one plan is always fastest. Table size, value distribution, indexes, and server configuration all affect the result.

## Prepare a small test table

Use practice data, not production data, when experimenting with plans.

~~~sql
CREATE TABLE plan_orders (
  order_id INT PRIMARY KEY,
  customer_id INT NOT NULL,
  status VARCHAR(20) NOT NULL,
  total DECIMAL(9,2) NOT NULL,
  created_at DATE NOT NULL,
  INDEX idx_plan_orders_customer (customer_id),
  INDEX idx_plan_orders_status_date (status, created_at)
);
~~~

## Start with EXPLAIN

Place EXPLAIN before a SELECT to inspect its estimated execution plan without retrieving the query's result rows.

~~~sql
EXPLAIN
SELECT order_id, total
FROM plan_orders
WHERE customer_id = 42;
~~~

The classic table output contains useful columns:

| Column | Beginner meaning |
| --- | --- |
| `table` | Table being read at this step |
| `type` | Access approach chosen for this table |
| `possible_keys` | Indexes that may be useful |
| `key` | Index chosen, if any |
| `rows` | Estimated rows to examine; this is an estimate |
| `filtered` | Estimated percentage remaining after a condition |
| `Extra` | Additional notes about the plan |

## Understand common access types

The `type` column describes how rows are accessed. Its meaning depends on the query and the table; compare plans in context.

- `const` or `eq_ref` can indicate a narrowly identified row in suitable cases.
- `ref` often means an index lookup using a non-unique key.
- `range` means an index range is examined.
- `index` means an index is scanned.
- `ALL` means a full table scan.

A full scan is not automatically bad. Reading a tiny table end-to-end may be cheaper than using an index. On a large table, an unexpected scan can be worth investigating.

## Ask for JSON output

JSON output exposes plan details in a nested structure and is helpful for complex joins.

~~~sql
EXPLAIN FORMAT=JSON
SELECT order_id, total
FROM plan_orders
WHERE customer_id = 42;
~~~

The exact formatting can vary by server version, but look for access type, chosen key, estimated rows, and attached conditions.

## Inspect join order and indexes

~~~sql
EXPLAIN
SELECT o.order_id, c.customer_name
FROM plan_orders AS o
JOIN customers AS c ON c.customer_id = o.customer_id
WHERE o.status = 'shipped'
  AND o.created_at >= '2026-01-01';
~~~

Check whether the plan uses a sensible index for the filter and join. A composite index can help when its leading columns match useful conditions. An index is not guaranteed to be chosen: the optimizer may decide that another access path costs less.

To inspect the table's indexes:

~~~sql
SHOW INDEX FROM plan_orders;
~~~

## Notice sorting and temporary work

The `Extra` field can contain messages such as `Using filesort` or `Using temporary`. These names do not necessarily mean a query is broken. They indicate additional work that may deserve measurement when a query is slow or runs often.

For example:

~~~sql
EXPLAIN
SELECT order_id, created_at
FROM plan_orders
WHERE status = 'shipped'
ORDER BY created_at DESC;
~~~

The existing `(status, created_at)` index may be useful for this filter and ordering. Verify the chosen plan rather than assuming the index is used.

## Measure a SELECT with EXPLAIN ANALYZE

On supported MySQL versions, EXPLAIN ANALYZE executes the statement and reports actual timing and row counts alongside plan information.

~~~sql
EXPLAIN ANALYZE
SELECT order_id, total
FROM plan_orders
WHERE customer_id = 42;
~~~

Unlike plain EXPLAIN, EXPLAIN ANALYZE runs the query. Use it with read-only SELECT examples while learning. The reported time includes measurement overhead and describes that run on that server and data; it is not a universal benchmark.

## A practical tuning loop

1. Write the correct query first.
2. Run it with representative data and note whether it is actually slow.
3. Use EXPLAIN to locate large scans, surprising join order, missing or unused keys, and extra work.
4. Make one change at a time, such as rewriting a predicate or adding a carefully chosen index.
5. Compare result correctness and plans again.
6. Measure under representative conditions and keep an index only if it helps enough to justify its storage and write cost.

Do not add indexes blindly. Every index consumes storage and adds work to inserts, updates, and deletes.

## Worked example: plan before and after an index

First inspect a filter on `status`:

~~~sql
EXPLAIN
SELECT order_id, total
FROM plan_orders
WHERE status = 'shipped';
~~~

If there is no suitable index and the table is large, consider one that matches the query pattern:

~~~sql
CREATE INDEX idx_plan_orders_status ON plan_orders (status);

EXPLAIN
SELECT order_id, total
FROM plan_orders
WHERE status = 'shipped';
~~~

Check whether MySQL now chooses that key and how the estimate changes. The optimizer can still prefer another plan, especially for a small table or a value that matches many rows.

## Common mistakes

- Treating estimated `rows` as an exact count.
- Assuming every full scan is a performance bug.
- Assuming an index must be used just because it exists.
- Comparing plans using tiny sample data when real tables are much larger.
- Creating many indexes without considering their write and storage cost.
- Forgetting that EXPLAIN ANALYZE executes its statement.

## Quick questions with answers

1. **Does plain EXPLAIN normally return the SELECT result rows?**
   No. It reports the optimizer's plan information.

2. **What does `key` show?**
   The index selected by the optimizer for that table access, if one is used.

3. **Is `rows` an exact count?**
   No. It is an estimate.

4. **What is a full table scan?**
   Reading every row in the table for that plan step.

5. **What is the key difference with EXPLAIN ANALYZE?**
   It executes the statement and reports actual runtime information as well as the plan.

## Exercises with solutions

### Exercise 1: inspect a date range

Write a plan inspection query for orders created during 2026.

**Solution:**

~~~sql
EXPLAIN
SELECT order_id, customer_id
FROM plan_orders
WHERE created_at >= '2026-01-01'
  AND created_at < '2027-01-01';
~~~

### Exercise 2: find the chosen key

Which EXPLAIN output column tells you the index chosen by MySQL?

**Solution:** `key`.

### Exercise 3: decide whether to add an index

A test table contains only four rows and EXPLAIN reports `ALL`. Must you add an index immediately?

**Solution:** No. A full scan of four rows may be the simplest plan. Measure on representative data before changing the schema.

## Coding challenge: compare a filter plan

Create a table for support tickets with IDs, owners, priorities, and creation dates. Inspect a query that filters by owner and sorts newest first. Add an index matching that query, then inspect its plan again.

**Solved solution:**

~~~sql
CREATE TABLE support_tickets (
  ticket_id INT PRIMARY KEY,
  owner_id INT NOT NULL,
  priority VARCHAR(12) NOT NULL,
  created_at DATETIME NOT NULL
);

EXPLAIN
SELECT ticket_id, priority, created_at
FROM support_tickets
WHERE owner_id = 15
ORDER BY created_at DESC;

CREATE INDEX idx_tickets_owner_created
ON support_tickets (owner_id, created_at);

EXPLAIN
SELECT ticket_id, priority, created_at
FROM support_tickets
WHERE owner_id = 15
ORDER BY created_at DESC;
~~~

The index begins with the equality-filter column and continues with the ordering column. Check the actual plan and test with a realistic number of rows before concluding it improves performance.

## Key takeaways

- EXPLAIN is a way to inspect the optimizer's plan before changing a query.
- Review chosen keys, access type, estimated rows, join order, and extra work.
- EXPLAIN ANALYZE executes its query, so use care and prefer read-only SELECT statements while practicing.
- Tune from evidence and representative data; do not add indexes without considering their costs.

| [Previous: Chapter 219 - Work with JSON Data](./219-work-with-json-data.md) | [Next: Chapter 221 - Manage MySQL Users, Roles, and Permissions](./221-manage-mysql-users-roles-and-permissions.md) |
## References

- [EXPLAIN statement](https://dev.mysql.com/doc/refman/8.4/en/explain.html)

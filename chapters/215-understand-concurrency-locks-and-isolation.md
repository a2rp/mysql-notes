# Chapter 215 - Understand Concurrent Queries, Locks, and Isolation

| [Previous: Chapter 214 - Control Transactions with Commit, Rollback, and Savepoints](./214-control-transactions-with-savepoints.md) | [Next: Chapter 216 - Organize Queries with Common Table Expressions](./216-organize-queries-with-ctes.md) |

**Course section:** Transactions and safe data changes
**Prerequisites:** Chapters 213-214 and InnoDB tables
**Core idea:** Concurrency happens when multiple sessions use the same data at once. Isolation rules and row locks help prevent conflicting changes.

## Why concurrency matters

Imagine two customers try to buy the last item at the same time. If both read stock = 1 before either updates it, both might believe the item is available. Database transactions, constraints, and locks help coordinate those requests.

A session is one connection to the database. Two query windows connected separately are two sessions.

## Isolation level overview

An isolation level controls what one transaction can observe while other transactions are changing data.

| Level | Beginner summary |
| --- | --- |
| READ UNCOMMITTED | Can see changes that another transaction has not committed |
| READ COMMITTED | Reads only committed values; a later read in the same transaction may see newer committed data |
| REPEATABLE READ | Re-reading a row in one transaction normally sees a consistent snapshot |
| SERIALIZABLE | Strongest isolation; transactions may wait more because reads can require stronger protection |

Stronger isolation can reduce anomalies but may increase waiting. InnoDB's common default is REPEATABLE READ, but verify the server and session configuration.

## Example 1: Inspect the current isolation setting

~~~sql
SELECT @@transaction_isolation AS isolation_level;
~~~

**Result:** Returns the isolation level for the current session.

## Example 2: Set an isolation level for the next transaction

~~~sql
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
START TRANSACTION;

SELECT product_id, stock
FROM inventory
WHERE product_id = 10;

COMMIT;
~~~

**Result:** The transaction uses READ COMMITTED. The example assumes an inventory table with product_id and stock columns.

## Example 3: Lock a row before making a decision

Use SELECT ... FOR UPDATE inside a transaction when you need to read a row and then update it safely.

~~~sql
START TRANSACTION;

SELECT stock
FROM inventory
WHERE product_id = 10
FOR UPDATE;

UPDATE inventory
SET stock = stock - 1
WHERE product_id = 10
  AND stock > 0;

COMMIT;
~~~

**Result:** The matching row is locked for the transaction. Another transaction that needs a conflicting lock may wait until this transaction ends.

## Two-session walkthrough

Use two separate connections and an InnoDB table created for practice.

### Session A

~~~sql
START TRANSACTION;

SELECT stock
FROM inventory
WHERE product_id = 10
FOR UPDATE;
~~~

### Session B

~~~sql
UPDATE inventory
SET stock = stock - 1
WHERE product_id = 10;
~~~

**What happens:** Session B may wait because Session A holds a lock on the row. When Session A commits or rolls back, Session B can continue and must still re-check its stock condition.

## Example 4: Update with a condition and verify the affected row

~~~sql
UPDATE inventory
SET stock = stock - 1
WHERE product_id = 10
  AND stock > 0;

SELECT ROW_COUNT() AS rows_changed;
~~~

**Result:** rows_changed is 1 if a unit was reserved, or 0 if the item did not exist or no stock remained. The condition prevents the stock count from going below zero for this single statement.

## Example 5: Set a session isolation level

~~~sql
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;
SELECT @@transaction_isolation;
~~~

**Result:** The session reports READ-COMMITTED. Session-level settings affect that connection, not every connection on the server.

## Deadlocks

A deadlock occurs when two transactions each hold a lock the other needs. InnoDB detects many deadlocks and rolls back one transaction so the other can proceed.

Reduce deadlock risk by:

- Updating tables and rows in a consistent order.
- Keeping transactions short.
- Adding indexes that help find target rows efficiently.
- Retrying a transaction that the server rolled back, with a safe retry limit.
- Avoiding user interaction or long processing while holding locks.

## Questions and answers

**Q: What does SELECT ... FOR UPDATE do?**

**Answer:** It reads matching rows and requests locks so competing transactions cannot make conflicting changes before the current transaction ends.

**Q: Does a row lock last forever?**

**Answer:** No. The lock is generally released when the transaction commits or rolls back.

**Q: What should an application do after a deadlock rollback?**

**Answer:** Re-run the complete transaction when appropriate, not just the last statement, and limit retries.

## Exercises with solutions

### Exercise 1: Which level allows reading uncommitted changes?

**Solution:** READ UNCOMMITTED.

### Exercise 2: Add a row lock to this query

~~~sql
START TRANSACTION;
SELECT balance
FROM accounts
WHERE account_id = 4
FOR UPDATE;
~~~

**Solution:** The query already requests a lock for the matching row. Finish the transaction with COMMIT or ROLLBACK.

### Exercise 3: Why add stock > 0 to an inventory update?

~~~sql
UPDATE inventory
SET stock = stock - 1
WHERE product_id = 10
  AND stock > 0;
~~~

**Solution:** It prevents a successful update from subtracting a unit when stock is already zero.

## Coding challenge: Reserve one item safely

Reserve one unit for product 10 only when stock is available. Report whether the reservation succeeded.

~~~sql
START TRANSACTION;

UPDATE inventory
SET stock = stock - 1
WHERE product_id = 10
  AND stock > 0;

SELECT ROW_COUNT() AS reservation_succeeded;

COMMIT;
~~~

**Solved result:** reservation_succeeded = 1 means one unit was reserved; 0 means no row qualified. For an application with additional steps, keep the update and related work in one short transaction and roll back if another required step fails.

## Key takeaways

- Concurrent sessions can read and update overlapping rows.
- Isolation levels define visibility rules; row locks protect critical read-then-change flows.
- Keep transactions short and make updates conditional.
- Handle deadlocks by retrying the whole safe unit of work.

| [Previous: Chapter 214 - Control Transactions with Commit, Rollback, and Savepoints](./214-control-transactions-with-savepoints.md) | [Next: Chapter 216 - Organize Queries with Common Table Expressions](./216-organize-queries-with-ctes.md) |
## References

- [InnoDB transaction model](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-model.html)

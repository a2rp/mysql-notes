# Chapter 213 - Protect Related Changes with Transactions

| [Previous: Chapter 212 - Answer Data Questions with Subqueries](./212-answer-data-questions-with-subqueries.md) | [Next: Chapter 214 - Control Transactions with Commit, Rollback, and Savepoints](./214-control-transactions-with-savepoints.md) |

**Course section:** Transactions and safe data changes
**Prerequisites:** INSERT, UPDATE, DELETE, and database tables
**Core idea:** A transaction groups related data changes into one unit. ACID properties describe how a reliable transaction should behave.

## Why transactions matter

Suppose a wallet transfer subtracts money from one account and adds it to another. If only one update succeeds, the data becomes inconsistent. A transaction lets the application commit both changes together or cancel them together.

## The ACID properties

| Property | Beginner meaning | Example |
| --- | --- | --- |
| Atomicity | All transaction changes happen, or none do | Both sides of a transfer succeed or both are undone |
| Consistency | Rules remain true before and after the transaction | An account balance cannot become negative if the rule forbids it |
| Isolation | Concurrent transactions should not interfere incorrectly | Two purchases should not both spend the same last item |
| Durability | Committed changes survive a server restart, subject to the configured storage system | A confirmed payment remains recorded |

ACID is a way to reason about correctness. The exact behavior also depends on storage engine and configuration.

## Autocommit

MySQL commonly uses autocommit, where each statement outside an explicit transaction is committed automatically. Check the current session setting:

~~~sql
SELECT @@autocommit AS autocommit_enabled;
~~~

**Result:** 1 means statements are normally committed automatically when they finish; 0 means the session is managing transactions explicitly.

Do not change autocommit casually on a shared connection. A session with autocommit disabled should be ended deliberately with COMMIT or ROLLBACK.

## A safe practice transfer

Create a temporary transactional table before starting a transaction:

~~~sql
DROP TEMPORARY TABLE IF EXISTS practice_wallets;

CREATE TEMPORARY TABLE practice_wallets (
  wallet_id INT PRIMARY KEY,
  owner_name VARCHAR(40) NOT NULL,
  balance DECIMAL(10,2) NOT NULL
) ENGINE=InnoDB;

INSERT INTO practice_wallets VALUES
  (1, 'Asha', 100.00),
  (2, 'Ravi', 40.00);
~~~

### Example 1: Inspect the starting balances

~~~sql
SELECT owner_name, balance
FROM practice_wallets
ORDER BY wallet_id;
~~~

**Result:** Asha has 100.00; Ravi has 40.00.

### Example 2: Make two related updates as one unit

~~~sql
START TRANSACTION;

UPDATE practice_wallets
SET balance = balance - 25.00
WHERE wallet_id = 1;

UPDATE practice_wallets
SET balance = balance + 25.00
WHERE wallet_id = 2;

SELECT owner_name, balance
FROM practice_wallets
ORDER BY wallet_id;

ROLLBACK;
~~~

**Result before rollback:** Asha has 75.00; Ravi has 65.00. ROLLBACK cancels both updates, so the stored balances return to 100.00 and 40.00.

### Example 3: Commit a valid change

~~~sql
START TRANSACTION;

UPDATE practice_wallets
SET balance = balance - 10.00
WHERE wallet_id = 1;

UPDATE practice_wallets
SET balance = balance + 10.00
WHERE wallet_id = 2;

COMMIT;

SELECT owner_name, balance
FROM practice_wallets
ORDER BY wallet_id;
~~~

**Result:** The changes are committed: Asha has 90.00; Ravi has 50.00.

## Important transaction boundaries

- Transactions are most useful with transactional storage engines such as InnoDB.
- Some statements, especially many database-definition statements, cause an implicit commit. Do not expect ROLLBACK to undo every kind of statement.
- A transaction belongs to a connection. Keep all its statements on the same connection.
- A transaction does not replace validation. Check the amount and both account rows before changing balances.
- Long-running transactions can hold locks and block other work.

## Questions and answers

**Q: What does Atomicity mean in the wallet transfer?**

**Answer:** The debit and credit are treated as one unit. If the operation is cancelled, both changes are undone.

**Q: Does ROLLBACK undo a statement after it was committed?**

**Answer:** No. COMMIT makes the transaction permanent; a later ROLLBACK cannot reverse it.

**Q: Why specify InnoDB in the practice table?**

**Answer:** InnoDB supports transactions and row-level locking needed for the demonstrated behavior.

## Exercises with solutions

### Exercise 1: Check whether autocommit is enabled

~~~sql
SELECT @@autocommit;
~~~

**Solution:** The query returns the current session setting. A value of 1 means autocommit is enabled.

### Exercise 2: What is the balance after this transaction?

Starting from Asha 100.00 and Ravi 40.00:

~~~sql
START TRANSACTION;
UPDATE practice_wallets SET balance = balance - 5 WHERE wallet_id = 1;
UPDATE practice_wallets SET balance = balance + 5 WHERE wallet_id = 2;
ROLLBACK;
~~~

**Solution:** Asha remains at 100.00 and Ravi remains at 40.00 because both updates were rolled back.

### Exercise 3: Which ACID property describes committed data surviving a restart?

**Solution:** Durability.

## Coding challenge: Keep a wallet transfer balanced

Transfer 15.00 from Asha to Ravi. Confirm that both wallet rows exist, run the transfer in one transaction, and keep the changes only if both updates affect one row.

~~~sql
START TRANSACTION;

UPDATE practice_wallets
SET balance = balance - 15.00
WHERE wallet_id = 1 AND balance >= 15.00;

UPDATE practice_wallets
SET balance = balance + 15.00
WHERE wallet_id = 2;

SELECT owner_name, balance
FROM practice_wallets
WHERE wallet_id IN (1, 2)
ORDER BY wallet_id;

COMMIT;
~~~

**Solved result:** When both wallet rows exist and the debit condition matches, the total remains unchanged and 15.00 moves from Asha to Ravi. In application code, check both affected-row counts; if either update does not affect exactly one row, issue ROLLBACK instead of COMMIT.

## Key takeaways

- Use transactions to keep related changes together.
- COMMIT keeps successful changes; ROLLBACK cancels uncommitted changes.
- Understand autocommit, storage-engine support, and implicit commit behavior.
- Validate inputs and rows before committing.

| [Previous: Chapter 212 - Answer Data Questions with Subqueries](./212-answer-data-questions-with-subqueries.md) | [Next: Chapter 214 - Control Transactions with Commit, Rollback, and Savepoints](./214-control-transactions-with-savepoints.md) |
## References

- [START TRANSACTION, COMMIT, and ROLLBACK](https://dev.mysql.com/doc/refman/8.4/en/commit.html)

# Chapter 214 - Control Transactions with Commit, Rollback, and Savepoints

| [Previous: Chapter 213 - Protect Related Changes with Transactions](./213-protect-related-changes-with-transactions.md) | [Next: Chapter 215 - Understand Concurrent Queries, Locks, and Isolation](./215-understand-concurrency-locks-and-isolation.md) |

**Course section:** Transactions and safe data changes
**Prerequisites:** Chapter 213 and UPDATE statements
**Core idea:** Transaction-control statements start a unit of work, keep its changes, cancel them, or undo only part of the work using a savepoint.

## Transaction control at a glance

| Statement | What it does |
| --- | --- |
| START TRANSACTION | Begins a transaction explicitly |
| COMMIT | Makes the current transaction's changes permanent |
| ROLLBACK | Cancels all uncommitted changes in the transaction |
| SAVEPOINT name | Marks a point that can be returned to |
| ROLLBACK TO SAVEPOINT name | Undoes changes made after that point |
| RELEASE SAVEPOINT name | Removes a savepoint marker |

These statements affect the current connection. Keep the whole sequence on that same connection.

## Practice table

~~~sql
DROP TEMPORARY TABLE IF EXISTS points_wallet;

CREATE TEMPORARY TABLE points_wallet (
  wallet_id INT PRIMARY KEY,
  member_name VARCHAR(30) NOT NULL,
  points INT NOT NULL
) ENGINE=InnoDB;

INSERT INTO points_wallet VALUES
  (1, 'Nia', 100),
  (2, 'Omar', 40),
  (3, 'Pia', 20);
~~~

## Example 1: Commit a complete change

~~~sql
START TRANSACTION;

UPDATE points_wallet
SET points = points + 10
WHERE wallet_id = 1;

COMMIT;

SELECT member_name, points
FROM points_wallet
WHERE wallet_id = 1;
~~~

**Result:** Nia has 110 points. COMMIT makes the update permanent for this temporary table's session.

## Example 2: Cancel all changes

~~~sql
START TRANSACTION;

UPDATE points_wallet
SET points = points - 25
WHERE wallet_id = 2;

ROLLBACK;

SELECT member_name, points
FROM points_wallet
WHERE wallet_id = 2;
~~~

**Result:** Omar still has 40 points because the update was cancelled.

## Example 3: Keep early work and undo later work

~~~sql
START TRANSACTION;

UPDATE points_wallet
SET points = points - 10
WHERE wallet_id = 1;

SAVEPOINT after_debit;

UPDATE points_wallet
SET points = points + 10
WHERE wallet_id = 2;

ROLLBACK TO SAVEPOINT after_debit;

SELECT member_name, points
FROM points_wallet
WHERE wallet_id IN (1, 2)
ORDER BY wallet_id;

ROLLBACK;
~~~

**Result before the final rollback:** Nia has 90 and Omar remains at 40. Returning to the savepoint cancelled only the later credit. The final ROLLBACK resets the entire practice sequence.

## Example 4: Release a savepoint after finishing with it

~~~sql
START TRANSACTION;

UPDATE points_wallet
SET points = points + 5
WHERE wallet_id = 3;

SAVEPOINT after_bonus;

UPDATE points_wallet
SET points = points - 3
WHERE wallet_id = 3;

ROLLBACK TO SAVEPOINT after_bonus;
RELEASE SAVEPOINT after_bonus;

COMMIT;
~~~

**Result:** Pia has 25 points. The 3-point deduction was undone, and the 5-point bonus was committed.

## Example 5: Roll back the whole transaction after validation fails

~~~sql
START TRANSACTION;

UPDATE points_wallet
SET points = points - 500
WHERE wallet_id = 1
  AND points >= 500;

SELECT ROW_COUNT() AS changed_rows;

ROLLBACK;
~~~

**Result:** changed_rows is 0 when Nia does not have 500 points. The example rolls back so no practice change remains. In an application, check the result and choose to commit or roll back based on the business rule.

## Rules to remember

- A plain ROLLBACK cancels the entire active transaction.
- ROLLBACK TO SAVEPOINT keeps the transaction active and undoes work after the marker.
- A savepoint is not a separate transaction; it exists inside the current transaction.
- COMMIT ends the transaction. A later rollback cannot undo committed work.
- DDL statements may cause implicit commits, so do not use them as if they were ordinary reversible updates.
- If a client disconnects before committing, uncommitted transactional work is normally rolled back by the server.

## Questions and answers

**Q: Does ROLLBACK TO SAVEPOINT end the transaction?**

**Answer:** No. The transaction remains active and can continue, commit, or roll back.

**Q: Can ROLLBACK undo a committed change?**

**Answer:** No. Once committed, use a corrective update or restore strategy if a mistake must be repaired.

**Q: What does RELEASE SAVEPOINT do?**

**Answer:** It removes the named marker. It does not commit the transaction.

## Exercises with solutions

### Exercise 1: Return every update in a transaction to its original state

~~~sql
START TRANSACTION;
UPDATE points_wallet SET points = 0;
ROLLBACK;
~~~

**Solution:** ROLLBACK cancels the updates, so all point values return to their previous values. The broad UPDATE is shown only on temporary practice data.

### Exercise 2: Undo only the second change

~~~sql
START TRANSACTION;
UPDATE points_wallet SET points = points + 2 WHERE wallet_id = 1;
SAVEPOINT first_change;
UPDATE points_wallet SET points = points + 9 WHERE wallet_id = 2;
ROLLBACK TO SAVEPOINT first_change;
ROLLBACK;
~~~

**Solution:** The savepoint rollback undoes the second update. The final rollback also cancels the first update.

### Exercise 3: Which statement makes changes permanent?

**Solution:** COMMIT.

## Coding challenge: Apply a bonus, but undo an invalid adjustment

Give wallet 3 a 10-point bonus. Then attempt to subtract 100 points. If the balance would become negative, return to the savepoint and retain only the bonus.

~~~sql
START TRANSACTION;

UPDATE points_wallet
SET points = points + 10
WHERE wallet_id = 3;

SAVEPOINT bonus_applied;

UPDATE points_wallet
SET points = points - 100
WHERE wallet_id = 3
  AND points >= 100;

ROLLBACK TO SAVEPOINT bonus_applied;
RELEASE SAVEPOINT bonus_applied;
COMMIT;

SELECT member_name, points
FROM points_wallet
WHERE wallet_id = 3;
~~~

**Solved result:** Pia ends with 30 points: the bonus remains, while the invalid deduction is undone.

## Key takeaways

- Use COMMIT to keep a successful unit of work and ROLLBACK to cancel it.
- Savepoints support partial undo inside a transaction.
- Make the commit decision only after checking validation results.

| [Previous: Chapter 213 - Protect Related Changes with Transactions](./213-protect-related-changes-with-transactions.md) | [Next: Chapter 215 - Understand Concurrent Queries, Locks, and Isolation](./215-understand-concurrency-locks-and-isolation.md) |
## References

- [SAVEPOINT statement](https://dev.mysql.com/doc/refman/8.4/en/savepoint.html)

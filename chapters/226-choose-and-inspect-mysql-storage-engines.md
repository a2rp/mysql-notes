# Chapter 226 - Choose and Inspect MySQL Storage Engines

| [Previous: Chapter 225 - Store and Compare Text with Character Sets and Collations](./225-store-and-compare-text-with-character-sets-and-collations.md) | [Next: Chapter 227 - Design Indexes for Real Queries](./227-design-indexes-for-real-queries.md) |

**Course section:** Database design and operations
**Prerequisites:** Tables, transactions, indexes, and foreign keys
**Core idea:** A storage engine handles how a table stores rows and supports operations. The engine affects transactions, locking, indexes, and available features.

## What is a storage engine?

MySQL separates the SQL interface from the table storage engine. You can issue familiar SELECT and INSERT statements while the engine determines important table behavior underneath.

An engine can affect:

- whether transactions and rollback are supported;
- what locking behavior is available;
- whether foreign keys are enforced;
- how rows and indexes are stored;
- which performance and recovery features are available.

## Compare common engines

| Engine | Typical characteristics | Beginner guidance |
| --- | --- | --- |
| InnoDB | Transactions, crash recovery, foreign keys, row-level locking | Default choice for most application tables |
| MyISAM | Table-level locking; no transactional rollback or foreign keys | Legacy or specialized read-mostly cases; not a default for new transactional apps |
| MEMORY | Rows kept in memory and lost when the server stops | Temporary, disposable, small lookup data only when appropriate |
| CSV | Table data stored in a text-like CSV form with limited indexing | Interchange scenarios, not a general transactional engine |

The engines available depend on the server build and configuration. In current MySQL 8.x releases, InnoDB is the usual default, but inspect your server rather than assuming.

## Inspect engine support and defaults

~~~sql
SHOW ENGINES;
SELECT @@default_storage_engine AS default_engine;
~~~

`SHOW ENGINES` reports availability and engine capabilities on the connected server.

Inspect a specific table:

~~~sql
SHOW TABLE STATUS FROM training_db LIKE 'orders';
SHOW CREATE TABLE training_db.orders;
~~~

The output includes the table's engine. Use `SHOW CREATE TABLE` when you want the full table definition.

## Specify InnoDB explicitly

The engine may be omitted when InnoDB is the server default. Naming it makes the requirement visible in schema scripts.

~~~sql
CREATE TABLE orders (
  order_id INT PRIMARY KEY,
  customer_id INT NOT NULL,
  total DECIMAL(10,2) NOT NULL
) ENGINE=InnoDB;
~~~

Create a related table with a foreign key:

~~~sql
CREATE TABLE order_items (
  item_id INT PRIMARY KEY,
  order_id INT NOT NULL,
  product_name VARCHAR(100) NOT NULL,
  quantity INT NOT NULL,
  FOREIGN KEY (order_id) REFERENCES orders(order_id)
) ENGINE=InnoDB;
~~~

Use the same transaction-capable engine for tables that must participate together in a transaction.

## See how engine choice changes transactions

With InnoDB, changes can be committed or rolled back:

~~~sql
START TRANSACTION;
UPDATE orders SET total = total + 5.00 WHERE order_id = 1;
ROLLBACK;
~~~

The change is undone if the table uses InnoDB and the transaction has not already been committed. A non-transactional table cannot provide the same rollback behavior for its row changes.

Foreign-key support also depends on the engine. When the schema requires referential integrity, choose an engine that supports and enforces those constraints.

## Convert an existing table only after planning

~~~sql
ALTER TABLE legacy_orders ENGINE=InnoDB;
~~~

An engine conversion can rebuild a table, require disk space, take time, and affect locks or availability. Before converting an important table:

1. Take and verify a backup.
2. Test the conversion on a copy with representative data.
3. Check keys, constraints, and application behavior.
4. Plan maintenance time and sufficient free storage.
5. Verify the resulting engine with `SHOW TABLE STATUS`.

## Match the engine to the requirement

For an order system, account ledger, or enrollment database, atomic changes and foreign keys usually matter; InnoDB is a practical default. A MEMORY table is not a replacement for durable storage because rows do not survive a server restart. Avoid choosing an engine based only on an old benchmark or a short label like “faster.” Measure a real workload and include recovery and integrity needs.

## Worked example: check related tables

Inspect both sides of a foreign-key relationship before diagnosing an unexpected constraint issue:

~~~sql
SHOW TABLE STATUS FROM training_db LIKE 'orders';
SHOW TABLE STATUS FROM training_db LIKE 'order_items';
SHOW CREATE TABLE training_db.order_items;
~~~

If the table definitions use an engine that does not support the required foreign key, convert or recreate the tables only after backup and testing.

## Quick questions with answers

1. **What does a storage engine control?**
   Table-level storage behavior and capabilities such as transactions, locking, and indexes.

2. **Which engine is a typical default for transactional applications?**
   InnoDB.

3. **Why is MEMORY not durable storage?**
   Its table rows are held in memory and do not persist like ordinary disk-backed table data.

4. **Can every engine roll back an UPDATE?**
   No. Rollback requires a transactional engine for the affected table.

5. **What should happen before converting a production table's engine?**
   Back up, test the conversion, check constraints and application behavior, then schedule the change carefully.

## Exercises with solutions

### Exercise 1: inspect a server

Write the statements to list supported engines and the current default.

**Solution:**

~~~sql
SHOW ENGINES;
SELECT @@default_storage_engine;
~~~

### Exercise 2: choose an engine

An orders table needs transactions, foreign keys, and recovery after a crash. Which common engine is the suitable starting choice?

**Solution:** InnoDB, because it supports transactional behavior, foreign keys, and crash recovery.

### Exercise 3: check a table

Show the definition and engine of a table called `payments` in `shop_demo`.

**Solution:**

~~~sql
SHOW CREATE TABLE shop_demo.payments;
SHOW TABLE STATUS FROM shop_demo LIKE 'payments';
~~~

## Coding challenge: design a transactional pair

Create a bank account table and a transfer audit table using InnoDB. Ensure the audit account reference is a foreign key. Then show how two account changes could be rolled back together during a practice transaction.

**Solved solution:**

~~~sql
CREATE TABLE bank_accounts (
  account_id INT PRIMARY KEY,
  balance DECIMAL(12,2) NOT NULL
) ENGINE=InnoDB;

CREATE TABLE transfer_log (
  transfer_id INT PRIMARY KEY,
  from_account INT NOT NULL,
  to_account INT NOT NULL,
  amount DECIMAL(12,2) NOT NULL,
  FOREIGN KEY (from_account) REFERENCES bank_accounts(account_id),
  FOREIGN KEY (to_account) REFERENCES bank_accounts(account_id)
) ENGINE=InnoDB;

START TRANSACTION;
UPDATE bank_accounts SET balance = balance - 25.00 WHERE account_id = 1;
UPDATE bank_accounts SET balance = balance + 25.00 WHERE account_id = 2;
ROLLBACK;
~~~

Because both tables use InnoDB, these practice changes can be rolled back as a unit before COMMIT.

## Key takeaways

- Storage engines provide the table behavior behind SQL statements.
- InnoDB is the standard starting choice for transactional application tables.
- Inspect actual engine settings instead of assuming the server default.
- Back up and test before converting an important table to another engine.

| [Previous: Chapter 225 - Store and Compare Text with Character Sets and Collations](./225-store-and-compare-text-with-character-sets-and-collations.md) | [Next: Chapter 227 - Design Indexes for Real Queries](./227-design-indexes-for-real-queries.md) |
## References

- [Storage engines](https://dev.mysql.com/doc/refman/8.4/en/storage-engines.html)

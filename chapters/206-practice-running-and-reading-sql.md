# Chapter 206 - Practice Running and Reading SQL

| [Previous: Chapter 205 - Learn SQL Through Practical Query Examples](./205-learn-from-practical-query-examples.md) | [Next: Chapter 207 - Check Your SQL Understanding](./207-check-your-sql-understanding.md) |

**Course section:** Review, practice, and learning tools
**Prerequisites:** Chapters 001â€“205
**Core idea:** A reliable SQL workflow is to confirm the session, begin with a small read-only query, inspect results or errors, and save the statement that works. Use disposable data for practice.

## A beginner-safe query workflow

1. Confirm which server and database session you are using.
2. Start with a read-only query such as SELECT.
3. Inspect both the returned columns and rows.
4. For an error, check the reported location, spelling, punctuation, and clause order.
5. Save useful statements in named SQL files.
6. Before UPDATE or DELETE, run a SELECT with the same WHERE condition.
7. Keep practice data separate from important data.

## Example 1: Confirm your session

~~~sql
SELECT VERSION() AS server_version,
       DATABASE() AS selected_database,
       CONNECTION_ID() AS session_id;
~~~

**Result:** Shows the server version, selected database (possibly NULL), and session ID.

## Example 2: Test SQL without a table

~~~sql
SELECT 2 + 3 AS total;
~~~

**Result:** One row with total = 5.

## Example 3: Inspect a table

~~~sql
SELECT *
FROM products
LIMIT 5;
~~~

**Result:** Shows up to five rows and all columns. After inspection, name only the columns you need.

## Example 4: Fix a syntax mistake

~~~sql
SELECT product_name price
FROM products;
~~~

**What happens:** This is valid SQL, but price is read as an alias for product_name, so it does not select two columns.

~~~sql
SELECT product_name, price
FROM products;
~~~

**If you intended two columns:** Separate their names with a comma.

## Example 5: Preview a data change

~~~sql
SELECT product_id, product_name, stock
FROM products
WHERE product_id = 4;
~~~

**Result:** Confirms exactly which row matches before updating it.

~~~sql
UPDATE products
SET stock = stock + 1
WHERE product_id = 4;
~~~

**Result:** Adds one unit to the selected product only.

## Example 6: Inspect and undo a transaction

~~~sql
START TRANSACTION;

UPDATE products
SET stock = stock - 1
WHERE product_id = 1;

SELECT product_id, stock
FROM products
WHERE product_id = 1;

ROLLBACK;
~~~

**Result:** Lets you inspect the changed value and then undo it. Transaction behavior depends on the storage engine.

## Example 7: Keep a repeatable scrip

~~~sql
-- inventory-check.sql
SELECT product_name, stock
FROM products
WHERE stock < 10
ORDER BY stock;
~~~

**Result:** A saved statement can be rerun consistently.

## Troubleshooting checklis

- Unknown column: confirm the name and any table alias.
- Unknown table: confirm the database and spelling.
- Syntax error: check commas, parentheses, quotes, and clause order.
- Empty result: test the WHERE condition alone and inspect stored values.
- Too many changed rows: stop and inspect the missing or overly broad filter.
- Different row order: add ORDER BY.

## Questions and answers

**Q: What should you run before updating rows?**

**Answer:** A SELECT using the same WHERE condition, so you can inspect the target rows.

**Q: Why practice on disposable data?**

**Answer:** A mistaken change can affect many rows. A practice dataset reduces the cost of a mistake.

## Exercises with solutions

### Exercise 1: Run a no-table calculation

~~~sql
SELECT 8 * 7 AS answer;
~~~

**Solution:** answer = 56.

### Exercise 2: Explain and fix the ambiguous query

~~~sql
SELECT product_name price FROM products;
~~~

**Solution:** Without a comma, price is an alias for product_name. To select both columns, write SELECT product_name, price FROM products.

### Exercise 3: Inspect rows that are out of stock

~~~sql
SELECT product_id, stock
FROM products
WHERE stock = 0;
~~~

**Solution:** The query previews products whose stock is exactly zero.

## Coding challenge: Review before change

First identify low-stock products, then add five units to products that are still below 10.

~~~sql
SELECT product_id, product_name, stock
FROM products
WHERE stock < 10
ORDER BY product_id;

UPDATE products
SET stock = stock + 5
WHERE stock < 10;
~~~

**Solved result:** The SELECT lists the targets. The UPDATE changes only rows still below 10 when it runs. For important data, review the target and use a transaction or backup.

## Key takeaways

- Verify the session and database before querying.
- Start with SELECT and use errors as clues.
- Preview changes, save useful scripts, and practice on disposable data.

| [Previous: Chapter 205 - Learn SQL Through Practical Query Examples](./205-learn-from-practical-query-examples.md) | [Next: Chapter 207 - Check Your SQL Understanding](./207-check-your-sql-understanding.md) |
## References

- [MySQL tutorial: retrieving information](https://dev.mysql.com/doc/refman/8.4/en/selecting-from-single-tables.html)

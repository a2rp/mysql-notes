# Chapter 199 - Get the Last Generated ID

| [Previous: Chapter 198 - Test for NULL with ISNULL](./198-test-for-null-with-isnull.md) | [Next: Chapter 200 - Turn Matching Values into NULL with NULLIF](./200-turn-matching-values-into-null-with-nullif.md) |

**Course section:** MySQL functions and session tools
**Prerequisites:** Basic SELECT queries and SQL values
**Core idea:** LAST_INSERT_ID() reads the first automatically generated AUTO_INCREMENT value from the most recent insert statement on the current connection.

## What LAST_INSERT_ID() does

LAST_INSERT_ID() reads the first automatically generated AUTO_INCREMENT value from the most recent insert statement on the current connection.

## Syntax

~~~sql
SELECT LAST_INSERT_ID();
~~~

## Worked examples

### Example 1

~~~sql
SELECT LAST_INSERT_ID() AS generated_id;
~~~

**Result:** Returns the most recent generated value for this connection; before an auto-increment insert it is commonly 0.

### Example 2

~~~sql
CREATE TABLE demo_items (id INT AUTO_INCREMENT PRIMARY KEY, label VARCHAR(40));
INSERT INTO demo_items (label) VALUES ('Notebook');
SELECT LAST_INSERT_ID() AS generated_id;
~~~

**Result:** The SELECT returns the id assigned to the newly inserted row.

### Example 3

~~~sql
INSERT INTO demo_items (label) VALUES ('Pen'), ('Folder');
SELECT LAST_INSERT_ID() AS first_generated_id;
~~~

**Result:** For a multi-row insert, returns the first automatically generated ID from that statement.

### Example 4

~~~sql
SELECT LAST_INSERT_ID(500) AS set_and_read;
~~~

**Result:** 500 - the one-argument form sets the connection's value and returns it; use it deliberately.

## Practical guidance

- Run the query on the same connection when the function is session-specific.
- Give returned expressions aliases so results are easy to interpret.
- Treat runtime-specific values as examples; actual values depend on your server or session.

## Common mistakes

- The value is connection-specific; retrieve it on the same connection that performed the insert.
- For multi-row inserts, it is the first generated value, not a list of every row ID.
- Do not use a later query on another connection to guess the ID; capture it immediately after insertion.

## Questions and answers

**Q: What does the first worked query show?**

~~~sql
SELECT LAST_INSERT_ID() AS generated_id;
~~~

**Answer:** Returns the most recent generated value for this connection; before an auto-increment insert it is commonly 0.

**Q: What is one important limitation?**

**Answer:** The value is connection-specific; retrieve it on the same connection that performed the insert.

## Exercises with solutions

### Exercise 1
Predict the result, then run this query.

~~~sql
CREATE TABLE demo_items (id INT AUTO_INCREMENT PRIMARY KEY, label VARCHAR(40));
INSERT INTO demo_items (label) VALUES ('Notebook');
SELECT LAST_INSERT_ID() AS generated_id;
~~~

**Solution:** The SELECT returns the id assigned to the newly inserted row.

### Exercise 2
Use this second check to confirm the behavior.

~~~sql
INSERT INTO demo_items (label) VALUES ('Pen'), ('Folder');
SELECT LAST_INSERT_ID() AS first_generated_id;
~~~

**Solution:** For a multi-row insert, returns the first automatically generated ID from that statement.

### Exercise 3
Explain one safe-use rule in your own words.

**Solution:** For multi-row inserts, it is the first generated value, not a list of every row ID.

## Coding challenge

Write a short SQL task using LAST_INSERT_ID(). The completed query is shown below.

~~~sql
INSERT INTO demo_items (label) VALUES ('Marker');
SELECT LAST_INSERT_ID() AS new_item_id;
~~~

**Solved result:** The query returns the auto-generated id assigned to Marker; the numeric value depends on the table's current sequence.

## Key takeaways

- The value is connection-specific; retrieve it on the same connection that performed the insert.
- For multi-row inserts, it is the first generated value, not a list of every row ID.
- Do not use a later query on another connection to guess the ID; capture it immediately after insertion.

| [Previous: Chapter 198 - Test for NULL with ISNULL](./198-test-for-null-with-isnull.md) | [Next: Chapter 200 - Turn Matching Values into NULL with NULLIF](./200-turn-matching-values-into-null-with-nullif.md) |
## References

- [LAST_INSERT_ID() function](https://dev.mysql.com/doc/refman/8.4/en/information-functions.html#function_last-insert-id)

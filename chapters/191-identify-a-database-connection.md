# Chapter 191 - Identify a Database Connection with CONNECTION_ID

| [Previous: Chapter 190 - Choose the First Available Value with COALESCE](./190-choose-first-available-value-with-coalesce.md) | [All chapters](./) |

**Course section:** MySQL functions and session tools
**Prerequisites:** Basic SELECT queries and SQL values
**Core idea:** CONNECTION_ID() reports the server-assigned identifier for the current client connection. It can help diagnose sessions during a database session.

## What CONNECTION_ID() does

CONNECTION_ID() reports the server-assigned identifier for the current client connection. It can help diagnose sessions during a database session.

## Syntax

~~~sql
SELECT CONNECTION_ID();
~~~

## Worked examples

### Example 1

~~~sql
SELECT CONNECTION_ID() AS connection_id;
~~~

**Result:** Returns an integer identifying this current connection; the exact value varies by session.

### Example 2

~~~sql
SELECT CONNECTION_ID() = CONNECTION_ID() AS same_session;
~~~

**Result:** 1 - both calls run in the same connection.

### Example 3

~~~sql
SELECT CONCAT('session-', CONNECTION_ID()) AS session_label;
~~~

**Result:** Creates a readable label using this session's identifier.

### Example 4

~~~sql
SELECT CONNECTION_ID() IS NOT NULL AS id_available;
~~~

**Result:** 1 - an active MySQL connection has an identifier.

## Practical guidance

- Use this function when its behavior matches the data rule you need.
- Test boundary values such as NULL, zero, empty text, or a value with different letter case where relevant.
- Keep the expression readable by giving its result a clear column alias.

## Common mistakes

- A new connection can receive a different ID, so it is not a permanent user or row identifier.
- Do not store it as an account key or assume it is globally unique forever.
- The value is most useful for short-lived troubleshooting and session inspection.

## Questions and answers

**Q: What does this expression return?**

~~~sql
SELECT CONNECTION_ID() AS connection_id;
~~~

**Answer:** Returns an integer identifying this current connection; the exact value varies by session.

**Q: What should I remember when using it?**

**Answer:** A new connection can receive a different ID, so it is not a permanent user or row identifier.

## Exercises with solutions

### Exercise 1
Run this query and explain the result.

~~~sql
SELECT CONNECTION_ID() = CONNECTION_ID() AS same_session;
~~~

**Solution:** 1 - both calls run in the same connection.

### Exercise 2
Try this edge case.

~~~sql
SELECT CONNECTION_ID() IS NOT NULL AS id_available;
~~~

**Solution:** 1 - an active MySQL connection has an identifier.

### Exercise 3
State one limitation or safe-use rule for this function.

**Solution:** Do not store it as an account key or assume it is globally unique forever.

## Coding challenge

Write a query that uses CONNECTION_ID() for a small, realistic task. Then inspect the result.

~~~sql
SELECT CONNECTION_ID() AS current_session, CONNECTION_ID() = CONNECTION_ID() AS consistent;
~~~

**Solved result:** The ID is a session-specific integer and `consistent` is 1.

## Key takeaways

- A new connection can receive a different ID, so it is not a permanent user or row identifier.
- Do not store it as an account key or assume it is globally unique forever.
- The value is most useful for short-lived troubleshooting and session inspection.

| [Previous: Chapter 190 - Choose the First Available Value with COALESCE](./190-choose-first-available-value-with-coalesce.md) | [All chapters](./) |
## References

- [CONNECTION_ID() function](https://dev.mysql.com/doc/refman/8.4/en/information-functions.html#function_connection-id)

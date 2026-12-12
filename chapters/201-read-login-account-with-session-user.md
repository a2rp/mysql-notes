# Chapter 201 - Read the Session Account with SESSION_USER

| [Previous: Chapter 200 - Turn Matching Values into NULL with NULLIF](./200-turn-matching-values-into-null-with-nullif.md) | [Next: Chapter 202 - Read the System Account with SYSTEM_USER](./202-read-system-account-with-system-user.md) |

**Course section:** MySQL functions and session tools
**Prerequisites:** Basic SELECT queries and SQL values
**Core idea:** SESSION_USER() is a MySQL synonym for USER(). It reports the user and host associated with the client connection.

## What SESSION_USER() does

SESSION_USER() is a MySQL synonym for USER(). It reports the user and host associated with the client connection.

## Syntax

~~~sql
SELECT SESSION_USER();
~~~

## Worked examples

### Example 1

~~~sql
SELECT SESSION_USER() AS session_account;
~~~

**Result:** Returns an account string in user@host form; the exact value depends on the connection.

### Example 2

~~~sql
SELECT SESSION_USER() = USER() AS same_identity;
~~~

**Result:** 1 - these functions are synonyms in MySQL.

### Example 3

~~~sql
SELECT LENGTH(SESSION_USER()) > 0 AS account_is_present;
~~~

**Result:** 1 for an established session.

### Example 4

~~~sql
SELECT CONCAT('Connected as ', SESSION_USER()) AS message;
~~~

**Result:** Creates a diagnostic message containing the session account.

## Practical guidance

- Run the query on the same connection when the function is session-specific.
- Give returned expressions aliases so results are easy to interpret.
- Treat runtime-specific values as examples; actual values depend on your server or session.

## Common mistakes

- SESSION_USER() is an alias of USER() in MySQL, not a separate login-management mechanism.
- Its output identifies connection information, not a safe application authorization check by itself.
- Do not assume the exact host part will be identical across environments.

## Questions and answers

**Q: What does the first worked query show?**

~~~sql
SELECT SESSION_USER() AS session_account;
~~~

**Answer:** Returns an account string in user@host form; the exact value depends on the connection.

**Q: What is one important limitation?**

**Answer:** SESSION_USER() is an alias of USER() in MySQL, not a separate login-management mechanism.

## Exercises with solutions

### Exercise 1
Predict the result, then run this query.

~~~sql
SELECT SESSION_USER() = USER() AS same_identity;
~~~

**Solution:** 1 - these functions are synonyms in MySQL.

### Exercise 2
Use this second check to confirm the behavior.

~~~sql
SELECT LENGTH(SESSION_USER()) > 0 AS account_is_present;
~~~

**Solution:** 1 for an established session.

### Exercise 3
Explain one safe-use rule in your own words.

**Solution:** Its output identifies connection information, not a safe application authorization check by itself.

## Coding challenge

Write a short SQL task using SESSION_USER(). The completed query is shown below.

~~~sql
SELECT SESSION_USER() AS account, SESSION_USER() = USER() AS aliases_match;
~~~

**Solved result:** The account column reports the connection user@host; aliases_match is 1.

## Key takeaways

- SESSION_USER() is an alias of USER() in MySQL, not a separate login-management mechanism.
- Its output identifies connection information, not a safe application authorization check by itself.
- Do not assume the exact host part will be identical across environments.

| [Previous: Chapter 200 - Turn Matching Values into NULL with NULLIF](./200-turn-matching-values-into-null-with-nullif.md) | [Next: Chapter 202 - Read the System Account with SYSTEM_USER](./202-read-system-account-with-system-user.md) |
## References

- [SESSION_USER() function](https://dev.mysql.com/doc/refman/8.4/en/information-functions.html#function_session-user)

# Chapter 203 - Inspect a Connection User with USER

| [Previous: Chapter 202 - Read the System Account with SYSTEM_USER](./202-read-system-account-with-system-user.md) | [Next: Chapter 204 - Check Server Version with VERSION](./204-check-server-release-with-version.md) |

**Course section:** MySQL functions and session tools
**Prerequisites:** Basic SELECT queries and SQL values
**Core idea:** USER() returns the user name and host information supplied for the current MySQL connection. It can be useful in diagnostics.

## What USER() does

USER() returns the user name and host information supplied for the current MySQL connection. It can be useful in diagnostics.

## Syntax

~~~sql
SELECT USER();
~~~

## Worked examples

### Example 1

~~~sql
SELECT USER() AS connected_as;
~~~

**Result:** Returns an account string such as `name@client-host`; the exact text depends on the connection.

### Example 2

~~~sql
SELECT USER() = SESSION_USER() AS session_alias;
~~~

**Result:** 1 - SESSION_USER() is a synonym.

### Example 3

~~~sql
SELECT USER() = SYSTEM_USER() AS system_alias;
~~~

**Result:** 1 - SYSTEM_USER() is also a synonym in MySQL.

### Example 4

~~~sql
SELECT CONCAT('Current connection: ', USER()) AS details;
~~~

**Result:** Creates a readable diagnostic string.

## Practical guidance

- Run the query on the same connection when the function is session-specific.
- Give returned expressions aliases so results are easy to interpret.
- Treat runtime-specific values as examples; actual values depend on your server or session.

## Common mistakes

- USER() reports the client connection identity; CURRENT_USER() reports the account used for privilege checking, and the two can differ.
- Do not base application authorization solely on a displayed USER() value.
- The host portion can vary by network, name resolution, and connection setup.

## Questions and answers

**Q: What does the first worked query show?**

~~~sql
SELECT USER() AS connected_as;
~~~

**Answer:** Returns an account string such as `name@client-host`; the exact text depends on the connection.

**Q: What is one important limitation?**

**Answer:** USER() reports the client connection identity; CURRENT_USER() reports the account used for privilege checking, and the two can differ.

## Exercises with solutions

### Exercise 1
Predict the result, then run this query.

~~~sql
SELECT USER() = SESSION_USER() AS session_alias;
~~~

**Solution:** 1 - SESSION_USER() is a synonym.

### Exercise 2
Use this second check to confirm the behavior.

~~~sql
SELECT USER() = SYSTEM_USER() AS system_alias;
~~~

**Solution:** 1 - SYSTEM_USER() is also a synonym in MySQL.

### Exercise 3
Explain one safe-use rule in your own words.

**Solution:** Do not base application authorization solely on a displayed USER() value.

## Coding challenge

Write a short SQL task using USER(). The completed query is shown below.

~~~sql
SELECT USER() AS client_identity, CURRENT_USER() AS privilege_identity;
~~~

**Solved result:** The two columns show connection identity and effective privilege account; they may match or differ.

## Key takeaways

- USER() reports the client connection identity; CURRENT_USER() reports the account used for privilege checking, and the two can differ.
- Do not base application authorization solely on a displayed USER() value.
- The host portion can vary by network, name resolution, and connection setup.

| [Previous: Chapter 202 - Read the System Account with SYSTEM_USER](./202-read-system-account-with-system-user.md) | [Next: Chapter 204 - Check Server Version with VERSION](./204-check-server-release-with-version.md) |
## References

- [USER() function](https://dev.mysql.com/doc/refman/8.4/en/information-functions.html#function_user)

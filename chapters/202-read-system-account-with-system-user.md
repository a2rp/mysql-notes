# Chapter 202 - Read the System Account with SYSTEM_USER

| [Previous: Chapter 201 - Read the Session Account with SESSION_USER](./201-read-login-account-with-session-user.md) | [Next: Chapter 203 - Inspect a Connection User with USER](./203-inspect-session-user-with-user.md) |

**Course section:** MySQL functions and session tools
**Prerequisites:** Basic SELECT queries and SQL values
**Core idea:** SYSTEM_USER() is another MySQL synonym for USER(). It returns the account information associated with the client connection.

## What SYSTEM_USER() does

SYSTEM_USER() is another MySQL synonym for USER(). It returns the account information associated with the client connection.

## Syntax

~~~sql
SELECT SYSTEM_USER();
~~~

## Worked examples

### Example 1

~~~sql
SELECT SYSTEM_USER() AS system_user;
~~~

**Result:** Returns a user@host account string for this connection.

### Example 2

~~~sql
SELECT SYSTEM_USER() = USER() AS same_value;
~~~

**Result:** 1 - MySQL defines these as synonyms.

### Example 3

~~~sql
SELECT SYSTEM_USER() = SESSION_USER() AS same_session_value;
~~~

**Result:** 1 - all three names return the same connection identity in MySQL.

### Example 4

~~~sql
SELECT CONCAT('Session: ', SYSTEM_USER()) AS session_label;
~~~

**Result:** Builds a readable session label.

## Practical guidance

- Run the query on the same connection when the function is session-specific.
- Give returned expressions aliases so results are easy to interpret.
- Treat runtime-specific values as examples; actual values depend on your server or session.

## Common mistakes

- SYSTEM_USER() does not mean the operating-system account running the server; it is a SQL connection identity function.
- It is a synonym of USER() in MySQL.
- Use database privileges for access control; displaying this function is not authorization.

## Questions and answers

**Q: What does the first worked query show?**

~~~sql
SELECT SYSTEM_USER() AS system_user;
~~~

**Answer:** Returns a user@host account string for this connection.

**Q: What is one important limitation?**

**Answer:** SYSTEM_USER() does not mean the operating-system account running the server; it is a SQL connection identity function.

## Exercises with solutions

### Exercise 1
Predict the result, then run this query.

~~~sql
SELECT SYSTEM_USER() = USER() AS same_value;
~~~

**Solution:** 1 - MySQL defines these as synonyms.

### Exercise 2
Use this second check to confirm the behavior.

~~~sql
SELECT SYSTEM_USER() = SESSION_USER() AS same_session_value;
~~~

**Solution:** 1 - all three names return the same connection identity in MySQL.

### Exercise 3
Explain one safe-use rule in your own words.

**Solution:** It is a synonym of USER() in MySQL.

## Coding challenge

Write a short SQL task using SYSTEM_USER(). The completed query is shown below.

~~~sql
SELECT SYSTEM_USER() AS identity, SYSTEM_USER() = SESSION_USER() AS aliases_match;
~~~

**Solved result:** identity shows the connection account; aliases_match is 1.

## Key takeaways

- SYSTEM_USER() does not mean the operating-system account running the server; it is a SQL connection identity function.
- It is a synonym of USER() in MySQL.
- Use database privileges for access control; displaying this function is not authorization.

| [Previous: Chapter 201 - Read the Session Account with SESSION_USER](./201-read-login-account-with-session-user.md) | [Next: Chapter 203 - Inspect a Connection User with USER](./203-inspect-session-user-with-user.md) |
## References

- [SYSTEM_USER() function](https://dev.mysql.com/doc/refman/8.4/en/information-functions.html#function_system-user)

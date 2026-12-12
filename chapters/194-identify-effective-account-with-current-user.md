# Chapter 194 - Check Effective Account with CURRENT_USER

| [Previous: Chapter 193 - Convert Types and Character Sets with CONVERT](./193-convert-values-and-character-sets.md) | [Next: Chapter 195 - Find the Current Database with DATABASE](./195-find-selected-database-with-database.md) |

**Course section:** MySQL functions and session tools
**Prerequisites:** Basic SELECT queries and SQL values
**Core idea:** CURRENT_USER() shows the MySQL account whose privileges are used for the current session or routine context.

## What CURRENT_USER() does

CURRENT_USER() shows the MySQL account whose privileges are used for the current session or routine context.

## Syntax

~~~sql
SELECT CURRENT_USER();
~~~

## Worked examples

### Example 1

~~~sql
SELECT CURRENT_USER() AS privilege_account;
~~~

**Result:** Returns an account name in user@host form; the exact value depends on the authenticated account.

### Example 2

~~~sql
SELECT CURRENT_USER() = CURRENT_USER() AS stable_during_query;
~~~

**Result:** 1 - both calls refer to the same execution context.

### Example 3

~~~sql
SELECT LENGTH(CURRENT_USER()) > 0 AS account_name_present;
~~~

**Result:** 1 for an established session with a current account.

### Example 4

~~~sql
SELECT CONCAT('Privileges checked for ', CURRENT_USER()) AS message;
~~~

**Result:** Builds a readable account diagnostic.

## Practical guidance

- Run each query in a MySQL session and inspect the returned value.
- Use a clear alias so the result column explains its purpose.
- Try boundary cases relevant to the expression, including NULL and invalid input where safe.

## Common mistakes

- The exact account string depends on grants and connection matching, so do not hard-code it in examples.
- Inside stored routines, security mode can affect which account's privileges apply.
- CURRENT_USER() is not always the same as the login identity reported by USER().

## Questions and answers

**Q: What does the first worked query demonstrate?**

~~~sql
SELECT CURRENT_USER() AS privilege_account;
~~~

**Answer:** Returns an account name in user@host form; the exact value depends on the authenticated account.

**Q: What is one safe-use rule?**

**Answer:** The exact account string depends on grants and connection matching, so do not hard-code it in examples.

## Exercises with solutions

### Exercise 1
Predict this query's result, then run it.

~~~sql
SELECT CURRENT_USER() = CURRENT_USER() AS stable_during_query;
~~~

**Solution:** 1 - both calls refer to the same execution context.

### Exercise 2
Check the edge case shown here.

~~~sql
SELECT CONCAT('Privileges checked for ', CURRENT_USER()) AS message;
~~~

**Solution:** Builds a readable account diagnostic.

### Exercise 3
Name one case where another SQL feature may be a better fit.

**Solution:** Inside stored routines, security mode can affect which account's privileges apply.

## Coding challenge

Use CURRENT_USER() to solve a small real-world query task.

~~~sql
SELECT CURRENT_USER() AS effective_account, CURRENT_USER() = CURRENT_USER() AS consistent;
~~~

**Solved result:** The first column identifies the effective privilege account; `consistent` is 1.

## Key takeaways

- The exact account string depends on grants and connection matching, so do not hard-code it in examples.
- Inside stored routines, security mode can affect which account's privileges apply.
- CURRENT_USER() is not always the same as the login identity reported by USER().

| [Previous: Chapter 193 - Convert Types and Character Sets with CONVERT](./193-convert-values-and-character-sets.md) | [Next: Chapter 195 - Find the Current Database with DATABASE](./195-find-selected-database-with-database.md) |
## References

- [CURRENT_USER() function](https://dev.mysql.com/doc/refman/8.4/en/information-functions.html#function_current-user)

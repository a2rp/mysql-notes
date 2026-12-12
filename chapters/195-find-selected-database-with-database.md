# Chapter 195 - Find the Current Database with DATABASE

| [Previous: Chapter 194 - Check Effective Account with CURRENT_USER](./194-identify-effective-account-with-current-user.md) | [Next: Chapter 196 - Choose Between Results with IF](./196-choose-between-two-results-with-if.md) |

**Course section:** MySQL functions and session tools
**Prerequisites:** Basic SELECT queries and SQL values
**Core idea:** DATABASE() returns the default database selected for the current session. It returns NULL when no default database has been selected.

## What DATABASE() does

DATABASE() returns the default database selected for the current session. It returns NULL when no default database has been selected.

## Syntax

~~~sql
SELECT DATABASE();
~~~

## Worked examples

### Example 1

~~~sql
SELECT DATABASE() AS current_database;
~~~

**Result:** Returns the selected database name, or NULL if none is selected.

### Example 2

~~~sql
SELECT DATABASE() IS NULL AS no_database_selected;
~~~

**Result:** 1 means the session has no default database.

### Example 3

~~~sql
SELECT CONCAT('Using ', COALESCE(DATABASE(), 'no default database')) AS session_info;
~~~

**Result:** Displays a useful message even when DATABASE() is NULL.

### Example 4

~~~sql
SELECT DATABASE() = DATABASE() AS same_selection;
~~~

**Result:** 1 if the default database remains the same during the query.

## Practical guidance

- Run each query in a MySQL session and inspect the returned value.
- Use a clear alias so the result column explains its purpose.
- Try boundary cases relevant to the expression, including NULL and invalid input where safe.

## Common mistakes

- A session can connect without choosing a default database; select one before using unqualified table names.
- Use qualified names such as `shop.orders` when a query should identify its database explicitly.
- The return value is session-specific and can be NULL.

## Questions and answers

**Q: What does the first worked query demonstrate?**

~~~sql
SELECT DATABASE() AS current_database;
~~~

**Answer:** Returns the selected database name, or NULL if none is selected.

**Q: What is one safe-use rule?**

**Answer:** A session can connect without choosing a default database; select one before using unqualified table names.

## Exercises with solutions

### Exercise 1
Predict this query's result, then run it.

~~~sql
SELECT DATABASE() IS NULL AS no_database_selected;
~~~

**Solution:** 1 means the session has no default database.

### Exercise 2
Check the edge case shown here.

~~~sql
SELECT DATABASE() = DATABASE() AS same_selection;
~~~

**Solution:** 1 if the default database remains the same during the query.

### Exercise 3
Name one case where another SQL feature may be a better fit.

**Solution:** Use qualified names such as `shop.orders` when a query should identify its database explicitly.

## Coding challenge

Use DATABASE() to solve a small real-world query task.

~~~sql
SELECT COALESCE(DATABASE(), 'Select a database first') AS setup_status;
~~~

**Solved result:** Returns the current database name, or the fallback text when no database is selected.

## Key takeaways

- A session can connect without choosing a default database; select one before using unqualified table names.
- Use qualified names such as `shop.orders` when a query should identify its database explicitly.
- The return value is session-specific and can be NULL.

| [Previous: Chapter 194 - Check Effective Account with CURRENT_USER](./194-identify-effective-account-with-current-user.md) | [Next: Chapter 196 - Choose Between Results with IF](./196-choose-between-two-results-with-if.md) |
## References

- [DATABASE() function](https://dev.mysql.com/doc/refman/8.4/en/information-functions.html#function_database)

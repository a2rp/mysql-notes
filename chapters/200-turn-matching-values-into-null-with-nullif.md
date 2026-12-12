# Chapter 200 - Turn Matching Values into NULL with NULLIF

| [Previous: Chapter 199 - Get the Last Generated ID](./199-get-last-auto-id-with-last-insert-id.md) | [Next: Chapter 201 - Read the Session Account with SESSION_USER](./201-read-login-account-with-session-user.md) |

**Course section:** MySQL functions and session tools
**Prerequisites:** Basic SELECT queries and SQL values
**Core idea:** NULLIF(a, b) returns NULL when a equals b; otherwise it returns a. It can convert a special sentinel value into NULL.

## What NULLIF() does

NULLIF(a, b) returns NULL when a equals b; otherwise it returns a. It can convert a special sentinel value into NULL.

## Syntax

~~~sql
SELECT NULLIF(expression1, expression2);
~~~

## Worked examples

### Example 1

~~~sql
SELECT NULLIF(7, 7) AS result;
~~~

**Result:** NULL - the two expressions compare equal.

### Example 2

~~~sql
SELECT NULLIF(7, 3) AS result;
~~~

**Result:** 7 - when they differ, the first expression is returned.

### Example 3

~~~sql
SELECT 100 / NULLIF(0, 0) AS safe_ratio;
~~~

**Result:** NULL - denominator zero becomes NULL, avoiding a divide-by-zero calculation.

### Example 4

~~~sql
SELECT NULLIF('', '') AS cleaned_text;
~~~

**Result:** NULL - the matching empty strings are converted to NULL.

## Practical guidance

- Run the query on the same connection when the function is session-specific.
- Give returned expressions aliases so results are easy to interpret.
- Treat runtime-specific values as examples; actual values depend on your server or session.

## Common mistakes

- NULLIF() compares its two expressions using SQL comparison rules and returns NULL on equality.
- A NULL result propagates through many calculations, so decide how the caller should handle it.
- For avoiding division by zero, NULLIF(denominator, 0) makes the no-ratio case explicit.

## Questions and answers

**Q: What does the first worked query show?**

~~~sql
SELECT NULLIF(7, 7) AS result;
~~~

**Answer:** NULL - the two expressions compare equal.

**Q: What is one important limitation?**

**Answer:** NULLIF() compares its two expressions using SQL comparison rules and returns NULL on equality.

## Exercises with solutions

### Exercise 1
Predict the result, then run this query.

~~~sql
SELECT NULLIF(7, 3) AS result;
~~~

**Solution:** 7 - when they differ, the first expression is returned.

### Exercise 2
Use this second check to confirm the behavior.

~~~sql
SELECT 100 / NULLIF(0, 0) AS safe_ratio;
~~~

**Solution:** NULL - denominator zero becomes NULL, avoiding a divide-by-zero calculation.

### Exercise 3
Explain one safe-use rule in your own words.

**Solution:** A NULL result propagates through many calculations, so decide how the caller should handle it.

## Coding challenge

Write a short SQL task using NULLIF(). The completed query is shown below.

~~~sql
SELECT 45 / NULLIF(3, 0) AS ratio, 45 / NULLIF(0, 0) AS undefined_ratio;
~~~

**Solved result:** ratio is 15; undefined_ratio is NULL because the divisor is zero.

## Key takeaways

- NULLIF() compares its two expressions using SQL comparison rules and returns NULL on equality.
- A NULL result propagates through many calculations, so decide how the caller should handle it.
- For avoiding division by zero, NULLIF(denominator, 0) makes the no-ratio case explicit.

| [Previous: Chapter 199 - Get the Last Generated ID](./199-get-last-auto-id-with-last-insert-id.md) | [Next: Chapter 201 - Read the Session Account with SESSION_USER](./201-read-login-account-with-session-user.md) |
## References

- [NULLIF() function](https://dev.mysql.com/doc/refman/8.4/en/flow-control-functions.html#function_nullif)

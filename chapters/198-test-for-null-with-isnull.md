# Chapter 198 - Test for NULL with ISNULL

| [Previous: Chapter 197 - Replace Missing Values with IFNULL](./197-replace-null-values-with-ifnull.md) | [Next: Chapter 199 - Get the Last Generated ID](./199-get-last-auto-id-with-last-insert-id.md) |

**Course section:** MySQL functions and session tools
**Prerequisites:** Basic SELECT queries and SQL values
**Core idea:** ISNULL() returns 1 when its argument is NULL and 0 otherwise. It is a function form of a null test.

## What ISNULL() does

ISNULL() returns 1 when its argument is NULL and 0 otherwise. It is a function form of a null test.

## Syntax

~~~sql
SELECT ISNULL(expression);
~~~

## Worked examples

### Example 1

~~~sql
SELECT ISNULL(NULL) AS is_missing;
~~~

**Result:** 1 - the value is NULL.

### Example 2

~~~sql
SELECT ISNULL('hello') AS is_missing;
~~~

**Result:** 0 - a non-NULL string was supplied.

### Example 3

~~~sql
SELECT ISNULL(0) AS is_missing;
~~~

**Result:** 0 - zero is a value, not NULL.

### Example 4

~~~sql
SELECT ISNULL('') AS is_missing;
~~~

**Result:** 0 - an empty string is present, although it contains no characters.

## Practical guidance

- Run the query on the same connection when the function is session-specific.
- Give returned expressions aliases so results are easy to interpret.
- Treat runtime-specific values as examples; actual values depend on your server or session.

## Common mistakes

- In filters, `column IS NULL` and `column IS NOT NULL` are usually clearer than calling ISNULL().
- NULL is different from zero, false, and an empty string.
- ISNULL() takes one expression and returns a numeric 1 or 0.

## Questions and answers

**Q: What does the first worked query show?**

~~~sql
SELECT ISNULL(NULL) AS is_missing;
~~~

**Answer:** 1 - the value is NULL.

**Q: What is one important limitation?**

**Answer:** In filters, `column IS NULL` and `column IS NOT NULL` are usually clearer than calling ISNULL().

## Exercises with solutions

### Exercise 1
Predict the result, then run this query.

~~~sql
SELECT ISNULL('hello') AS is_missing;
~~~

**Solution:** 0 - a non-NULL string was supplied.

### Exercise 2
Use this second check to confirm the behavior.

~~~sql
SELECT ISNULL(0) AS is_missing;
~~~

**Solution:** 0 - zero is a value, not NULL.

### Exercise 3
Explain one safe-use rule in your own words.

**Solution:** NULL is different from zero, false, and an empty string.

## Coding challenge

Write a short SQL task using ISNULL(). The completed query is shown below.

~~~sql
SELECT ISNULL(NULLIF(5, 5)) AS result;
~~~

**Solved result:** 1 - NULLIF returns NULL when its two values match.

## Key takeaways

- In filters, `column IS NULL` and `column IS NOT NULL` are usually clearer than calling ISNULL().
- NULL is different from zero, false, and an empty string.
- ISNULL() takes one expression and returns a numeric 1 or 0.

| [Previous: Chapter 197 - Replace Missing Values with IFNULL](./197-replace-null-values-with-ifnull.md) | [Next: Chapter 199 - Get the Last Generated ID](./199-get-last-auto-id-with-last-insert-id.md) |
## References

- [ISNULL() function](https://dev.mysql.com/doc/refman/8.4/en/comparison-operators.html#function_isnull)

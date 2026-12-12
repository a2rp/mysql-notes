# Chapter 197 - Replace Missing Values with IFNULL

| [Previous: Chapter 196 - Choose Between Results with IF](./196-choose-between-two-results-with-if.md) | [Next: Chapter 198 - Test for NULL with ISNULL](./198-test-for-null-with-isnull.md) |

**Course section:** MySQL functions and session tools
**Prerequisites:** Basic SELECT queries and SQL values
**Core idea:** IFNULL() returns the first argument when it is not NULL; otherwise it returns the fallback argument.

## What IFNULL() does

IFNULL() returns the first argument when it is not NULL; otherwise it returns the fallback argument.

## Syntax

~~~sql
SELECT IFNULL(value, fallback);
~~~

## Worked examples

### Example 1

~~~sql
SELECT IFNULL(NULL, 'Not supplied') AS phone;
~~~

**Result:** Not supplied - the first expression is NULL.

### Example 2

~~~sql
SELECT IFNULL('555-0142', 'Not supplied') AS phone;
~~~

**Result:** 555-0142 - existing data is preserved.

### Example 3

~~~sql
SELECT IFNULL(0, 100) AS stock;
~~~

**Result:** 0 - zero is present and is not NULL.

### Example 4

~~~sql
SELECT IFNULL(NULL, 0) + 5 AS adjusted_count;
~~~

**Result:** 5 - fallback zero is used before addition.

## Practical guidance

- Run each query in a MySQL session and inspect the returned value.
- Use a clear alias so the result column explains its purpose.
- Try boundary cases relevant to the expression, including NULL and invalid input where safe.

## Common mistakes

- IFNULL() takes exactly two expressions; use COALESCE() when you need several fallback choices.
- NULL and empty text are different values; IFNULL('', 'fallback') returns the empty string.
- Use a fallback that makes sense for the column's meaning and type.

## Questions and answers

**Q: What does the first worked query demonstrate?**

~~~sql
SELECT IFNULL(NULL, 'Not supplied') AS phone;
~~~

**Answer:** Not supplied - the first expression is NULL.

**Q: What is one safe-use rule?**

**Answer:** IFNULL() takes exactly two expressions; use COALESCE() when you need several fallback choices.

## Exercises with solutions

### Exercise 1
Predict this query's result, then run it.

~~~sql
SELECT IFNULL('555-0142', 'Not supplied') AS phone;
~~~

**Solution:** 555-0142 - existing data is preserved.

### Exercise 2
Check the edge case shown here.

~~~sql
SELECT IFNULL(NULL, 0) + 5 AS adjusted_count;
~~~

**Solution:** 5 - fallback zero is used before addition.

### Exercise 3
Name one case where another SQL feature may be a better fit.

**Solution:** NULL and empty text are different values; IFNULL('', 'fallback') returns the empty string.

## Coding challenge

Use IFNULL() to solve a small real-world query task.

~~~sql
SELECT IFNULL(NULL, 12) * 3 AS total;
~~~

**Solved result:** 36 - the fallback 12 is selected and multiplied by 3.

## Key takeaways

- IFNULL() takes exactly two expressions; use COALESCE() when you need several fallback choices.
- NULL and empty text are different values; IFNULL('', 'fallback') returns the empty string.
- Use a fallback that makes sense for the column's meaning and type.

| [Previous: Chapter 196 - Choose Between Results with IF](./196-choose-between-two-results-with-if.md) | [Next: Chapter 198 - Test for NULL with ISNULL](./198-test-for-null-with-isnull.md) |
## References

- [IFNULL() function](https://dev.mysql.com/doc/refman/8.4/en/flow-control-functions.html#function_ifnull)

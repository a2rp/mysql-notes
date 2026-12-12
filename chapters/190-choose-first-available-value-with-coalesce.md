# Chapter 190 - Choose the First Available Value with COALESCE

| [Previous: Chapter 189 - Convert Values Explicitly with CAST](./189-convert-values-explicitly-with-cast.md) | [Next: Chapter 191 - Identify a Database Connection with CONNECTION_ID](./191-identify-a-database-connection.md) |

**Course section:** MySQL functions and session tools
**Prerequisites:** Basic SELECT queries and SQL values
**Core idea:** COALESCE() returns the first non-NULL expression. It is handy for fallback labels and for displaying optional data.

## What COALESCE() does

COALESCE() returns the first non-NULL expression. It is handy for fallback labels and for displaying optional data.

## Syntax

~~~sql
SELECT COALESCE(value1, value2, ...);
~~~

## Worked examples

### Example 1

~~~sql
SELECT COALESCE(NULL, NULL, 'Guest') AS display_name;
~~~

**Result:** Guest - the first two choices are NULL.

### Example 2

~~~sql
SELECT COALESCE('Mira', 'Guest') AS display_name;
~~~

**Result:** Mira - the first value is already present.

### Example 3

~~~sql
SELECT COALESCE(NULL, 0, 99) AS stock_count;
~~~

**Result:** 0 - zero is a real value, not NULL.

### Example 4

~~~sql
SELECT COALESCE(NULL, NULL, NULL) AS result;
~~~

**Result:** NULL - no non-NULL fallback exists.

## Practical guidance

- Use this function when its behavior matches the data rule you need.
- Test boundary values such as NULL, zero, empty text, or a value with different letter case where relevant.
- Keep the expression readable by giving its result a clear column alias.

## Common mistakes

- COALESCE() accepts two or more expressions; all arguments should be compatible types.
- Use it to display a fallback without changing the stored row.
- Do not replace meaningful values such as 0 or an empty string unless the business rule says they count as missing.

## Questions and answers

**Q: What does this expression return?**

~~~sql
SELECT COALESCE(NULL, NULL, 'Guest') AS display_name;
~~~

**Answer:** Guest - the first two choices are NULL.

**Q: What should I remember when using it?**

**Answer:** COALESCE() accepts two or more expressions; all arguments should be compatible types.

## Exercises with solutions

### Exercise 1
Run this query and explain the result.

~~~sql
SELECT COALESCE('Mira', 'Guest') AS display_name;
~~~

**Solution:** Mira - the first value is already present.

### Exercise 2
Try this edge case.

~~~sql
SELECT COALESCE(NULL, NULL, NULL) AS result;
~~~

**Solution:** NULL - no non-NULL fallback exists.

### Exercise 3
State one limitation or safe-use rule for this function.

**Solution:** Use it to display a fallback without changing the stored row.

## Coding challenge

Write a query that uses COALESCE() for a small, realistic task. Then inspect the result.

~~~sql
SELECT COALESCE(NULL, NULL, 'Not provided', 'Unknown') AS contact_label;
~~~

**Solved result:** Not provided - it is the first non-NULL option.

## Key takeaways

- COALESCE() accepts two or more expressions; all arguments should be compatible types.
- Use it to display a fallback without changing the stored row.
- Do not replace meaningful values such as 0 or an empty string unless the business rule says they count as missing.

| [Previous: Chapter 189 - Convert Values Explicitly with CAST](./189-convert-values-explicitly-with-cast.md) | [Next: Chapter 191 - Identify a Database Connection with CONNECTION_ID](./191-identify-a-database-connection.md) |
## References

- [COALESCE() function](https://dev.mysql.com/doc/refman/8.4/en/comparison-operators.html#function_coalesce)

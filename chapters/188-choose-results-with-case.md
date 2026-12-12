# Chapter 188 - Choose Results with CASE

| [Previous: Chapter 187 - Compare Text as Binary](./187-compare-text-as-binary.md) | [Next: Chapter 189 - Convert Values Explicitly with CAST](./189-convert-values-explicitly-with-cast.md) |

**Course section:** MySQL functions and session tools
**Prerequisites:** Basic SELECT queries and SQL values
**Core idea:** CASE lets a query return a value selected by conditions. It is useful for readable labels, categories, and conditional calculations.

## What CASE expression does

CASE lets a query return a value selected by conditions. It is useful for readable labels, categories, and conditional calculations.

## Syntax

~~~sql
SELECT CASE WHEN condition THEN result ... ELSE fallback END;
~~~

## Worked examples

### Example 1

~~~sql
SELECT CASE WHEN 92 >= 90 THEN 'A' WHEN 80 <= 92 THEN 'B' ELSE 'C' END AS grade;
~~~

**Result:** A - the first true WHEN branch wins.

### Example 2

~~~sql
SELECT CASE 'paid' WHEN 'paid' THEN 'Complete' WHEN 'pending' THEN 'Waiting' ELSE 'Unknown' END AS status_label;
~~~

**Result:** Complete - this is the simple CASE form, matching one expression against values.

### Example 3

~~~sql
SELECT CASE WHEN 3 > 5 THEN 'yes' ELSE 'no' END AS answer;
~~~

**Result:** no - ELSE handles the unmatched case.

### Example 4

~~~sql
SELECT CASE WHEN NULL IS NULL THEN 'missing' ELSE 'present' END AS value_state;
~~~

**Result:** missing - write an explicit NULL check rather than comparing with = NULL.

## Practical guidance

- Use this function when its behavior matches the data rule you need.
- Test boundary values such as NULL, zero, empty text, or a value with different letter case where relevant.
- Keep the expression readable by giving its result a clear column alias.

## Common mistakes

- CASE is an expression that returns a value; it can appear in SELECT, ORDER BY, or other expressions.
- Branches are checked in order, so put the most specific condition first.
- If ELSE is omitted and no branch matches, the result is NULL.

## Questions and answers

**Q: What does this expression return?**

~~~sql
SELECT CASE WHEN 92 >= 90 THEN 'A' WHEN 80 <= 92 THEN 'B' ELSE 'C' END AS grade;
~~~

**Answer:** A - the first true WHEN branch wins.

**Q: What should I remember when using it?**

**Answer:** CASE is an expression that returns a value; it can appear in SELECT, ORDER BY, or other expressions.

## Exercises with solutions

### Exercise 1
Run this query and explain the result.

~~~sql
SELECT CASE 'paid' WHEN 'paid' THEN 'Complete' WHEN 'pending' THEN 'Waiting' ELSE 'Unknown' END AS status_label;
~~~

**Solution:** Complete - this is the simple CASE form, matching one expression against values.

### Exercise 2
Try this edge case.

~~~sql
SELECT CASE WHEN NULL IS NULL THEN 'missing' ELSE 'present' END AS value_state;
~~~

**Solution:** missing - write an explicit NULL check rather than comparing with = NULL.

### Exercise 3
State one limitation or safe-use rule for this function.

**Solution:** Branches are checked in order, so put the most specific condition first.

## Coding challenge

Write a query that uses CASE expression for a small, realistic task. Then inspect the result.

~~~sql
SELECT CASE WHEN 74 >= 90 THEN 'A' WHEN 74 >= 80 THEN 'B' WHEN 74 >= 70 THEN 'C' ELSE 'Needs practice' END AS grade;
~~~

**Solved result:** C - the first matching threshold is 70.

## Key takeaways

- CASE is an expression that returns a value; it can appear in SELECT, ORDER BY, or other expressions.
- Branches are checked in order, so put the most specific condition first.
- If ELSE is omitted and no branch matches, the result is NULL.

| [Previous: Chapter 187 - Compare Text as Binary](./187-compare-text-as-binary.md) | [Next: Chapter 189 - Convert Values Explicitly with CAST](./189-convert-values-explicitly-with-cast.md) |
## References

- [CASE operator](https://dev.mysql.com/doc/refman/8.4/en/flow-control-functions.html#operator_case)

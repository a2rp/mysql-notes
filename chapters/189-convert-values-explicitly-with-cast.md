# Chapter 189 - Convert Values Explicitly with CAST

| [Previous: Chapter 188 - Choose Results with CASE](./188-choose-results-with-case.md) | [Next: Chapter 190 - Choose the First Available Value with COALESCE](./190-choose-first-available-value-with-coalesce.md) |

**Course section:** MySQL functions and session tools
**Prerequisites:** Basic SELECT queries and SQL values
**Core idea:** CAST() converts an expression into a requested SQL type. Explicit conversion makes query intent clearer and helps avoid accidental type assumptions.

## What CAST() does

CAST() converts an expression into a requested SQL type. Explicit conversion makes query intent clearer and helps avoid accidental type assumptions.

## Syntax

~~~sql
SELECT CAST(expression AS type);
~~~

## Worked examples

### Example 1

~~~sql
SELECT CAST('42' AS UNSIGNED) AS quantity;
~~~

**Result:** 42 as an unsigned integer.

### Example 2

~~~sql
SELECT CAST(19.876 AS DECIMAL(5,2)) AS price;
~~~

**Result:** 19.88 - decimal conversion rounds to the requested scale.

### Example 3

~~~sql
SELECT CAST('2026-12-07' AS DATE) AS event_date;
~~~

**Result:** 2026-12-07 as a DATE value.

### Example 4

~~~sql
SELECT CAST(125 AS CHAR) AS text_value;
~~~

**Result:** 125 represented as character text.

## Practical guidance

- Use this function when its behavior matches the data rule you need.
- Test boundary values such as NULL, zero, empty text, or a value with different letter case where relevant.
- Keep the expression readable by giving its result a clear column alias.

## Common mistakes

- Choose a type that can represent the input; invalid or out-of-range conversions can produce warnings or changed values.
- DECIMAL(M,D) uses M total digits and D digits after the decimal point.
- Casting is not validation: check user input before relying on a conversion.

## Questions and answers

**Q: What does this expression return?**

~~~sql
SELECT CAST('42' AS UNSIGNED) AS quantity;
~~~

**Answer:** 42 as an unsigned integer.

**Q: What should I remember when using it?**

**Answer:** Choose a type that can represent the input; invalid or out-of-range conversions can produce warnings or changed values.

## Exercises with solutions

### Exercise 1
Run this query and explain the result.

~~~sql
SELECT CAST(19.876 AS DECIMAL(5,2)) AS price;
~~~

**Solution:** 19.88 - decimal conversion rounds to the requested scale.

### Exercise 2
Try this edge case.

~~~sql
SELECT CAST(125 AS CHAR) AS text_value;
~~~

**Solution:** 125 represented as character text.

### Exercise 3
State one limitation or safe-use rule for this function.

**Solution:** DECIMAL(M,D) uses M total digits and D digits after the decimal point.

## Coding challenge

Write a query that uses CAST() for a small, realistic task. Then inspect the result.

~~~sql
SELECT CAST('7.5' AS DECIMAL(4,1)) * 2 AS doubled;
~~~

**Solved result:** 15.0 - the text is converted to a one-decimal-place number first.

## Key takeaways

- Choose a type that can represent the input; invalid or out-of-range conversions can produce warnings or changed values.
- DECIMAL(M,D) uses M total digits and D digits after the decimal point.
- Casting is not validation: check user input before relying on a conversion.

| [Previous: Chapter 188 - Choose Results with CASE](./188-choose-results-with-case.md) | [Next: Chapter 190 - Choose the First Available Value with COALESCE](./190-choose-first-available-value-with-coalesce.md) |
## References

- [CAST() function](https://dev.mysql.com/doc/refman/8.4/en/cast-functions.html#function_cast)

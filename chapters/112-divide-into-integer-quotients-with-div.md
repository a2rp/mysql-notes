# Chapter 112 - Divide into Integer Quotients with DIV

| Previous: [Chapter 111 - Convert Radians to Degrees](./111-convert-radians-to-degrees.md) | Next: [Chapter 113 - Calculate Exponents with EXP](./113-calculate-exponents-with-exp.md) |

## Core idea

DIV performs integer division and returns the quotient without the fractional portion. For negative operands, MySQL truncates the quotient toward zero.

## Syntax

~~~sql
dividend DIV divisor
~~~

## Worked examples

~~~sql
SELECT 17 DIV 5 AS quotient;
~~~

**Result:** 3

~~~sql
SELECT 20 DIV 4 AS quotient;
~~~

**Result:** 5

~~~sql
SELECT -17 DIV 5 AS quotient;
~~~

**Result:** -3

~~~sql
SELECT 17 DIV -5 AS quotient;
~~~

**Result:** -3

~~~sql
SELECT 17 DIV 0 AS quotient;
~~~

**Result:** NULL

## Applying it to table data

Use a descriptive alias for a calculated column. For grouped calculations, add GROUP BY and use HAVING when filtering an aggregate result.

~~~sql
SELECT category, dividend DIV diviso(measurement) AS result
FROM measurements
GROUP BY category;
~~~

## Common mistakes

DIV discards the remainder; use MOD() when the remainder matters. A zero divisor produces NULL. For negative values, truncation toward zero differs from FLOOR(), so choose based on the needed rule.

## Questions with answers

1. **What is the main purpose of this function?** DIV performs integer division and returns the quotient without the fractional portion.
2. **What should I check before using it?** DIV discards the remainder; use MOD() when the remainder matters. A zero divisor produces NULL. For negative values, truncation toward zero differs from FLOOR(), so choose based on the needed rule.
3. **How do I use it with rows?** Put a column expression in the function call; for a summary per category, group the rows by that category.

## Exercises with solutions

1. **Evaluate a simple input.**

   ~~~sql
   SELECT dividend DIV diviso(2) AS result;
   ~~~

   **Solution:** The query evaluates the function for 2 and labels the result `result`.

2. **Calculate a value for every record.**

   ~~~sql
   SELECT record_id, dividend DIV diviso(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** Each selected row receives its own calculated result.

3. **Handle missing or invalid data.** Decide how NULL and any invalid domain values should appear before using the result in a report.

   **Solution:** Keep missing values as NULL unless the business rule defines a fallback. Use CASE to guard domain restrictions.

## Coding challenge with solution

**Challenge:** Convert each duration in seconds to complete minutes and leftover seconds.

~~~sql
SELECT duration_seconds,
       duration_seconds DIV 60 AS complete_minutes,
       MOD(duration_seconds, 60) AS leftover_seconds
FROM durations;
~~~

**Why it works:** The expression calculates the requested value while following the function's unit, domain, grouping, or NULL rules.

| Previous: [Chapter 111 - Convert Radians to Degrees](./111-convert-radians-to-degrees.md) | Next: [Chapter 113 - Calculate Exponents with EXP](./113-calculate-exponents-with-exp.md) |
## References

- [DIV operator](https://dev.mysql.com/doc/refman/8.4/en/arithmetic-functions.html#operator_div)

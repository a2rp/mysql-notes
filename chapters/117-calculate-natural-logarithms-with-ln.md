# Chapter 117 - Calculate Natural Logarithms with LN

| Previous: [Chapter 116 - Choose the Least Value with LEAST](./116-choose-the-least-value.md) | Next: [Chapter 118 - Calculate Logarithms with LOG](./118-calculate-logarithms-with-log.md) |

## Core idea

LN(x) returns the natural logarithm of x, the logarithm to base e. It is the inverse of EXP() and is defined for positive inputs.

## Syntax

~~~sql
LN(number)
~~~

## Worked examples

~~~sql
SELECT LN(1) AS result;
~~~

**Result:** 0

~~~sql
SELECT LN(EXP(1)) AS result;
~~~

**Result:** 1

~~~sql
SELECT LN(EXP(2)) AS result;
~~~

**Result:** Approximately 2

~~~sql
SELECT LN(10) AS result;
~~~

**Result:** Approximately 2.302585

~~~sql
SELECT LN(0) AS result;
~~~

**Result:** NULL because logarithm is undefined for zero

## Applying it to table data

Use a descriptive alias for a calculated column. For grouped calculations, add GROUP BY and use HAVING when filtering an aggregate result.

~~~sql
SELECT category, LN(measurement) AS result
FROM measurements
GROUP BY category;
~~~

## Common mistakes

The input must be greater than zero. Zero and negative inputs do not produce a real-valued natural logarithm. Use LOG10() or LOG2() when those bases make the calculation clearer.

## Questions with answers

1. **What is the main purpose of this function?** LN(x) returns the natural logarithm of x, the logarithm to base e.
2. **What should I check before using it?** The input must be greater than zero. Zero and negative inputs do not produce a real-valued natural logarithm. Use LOG10() or LOG2() when those bases make the calculation clearer.
3. **How do I use it with rows?** Put a column expression in the function call; for a summary per category, group the rows by that category.

## Exercises with solutions

1. **Evaluate a simple input.**

   ~~~sql
   SELECT LN(2) AS result;
   ~~~

   **Solution:** The query evaluates the function for 2 and labels the result `result`.

2. **Calculate a value for every record.**

   ~~~sql
   SELECT record_id, LN(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** Each selected row receives its own calculated result.

3. **Handle missing or invalid data.** Decide how NULL and any invalid domain values should appear before using the result in a report.

   **Solution:** Keep missing values as NULL unless the business rule defines a fallback. Use CASE to guard domain restrictions.

## Coding challenge with solution

**Challenge:** Return the natural log of each positive measurement, leaving invalid or missing values as NULL.

~~~sql
SELECT measurement_id,
       CASE WHEN reading > 0 THEN LN(reading) ELSE NULL END AS natural_log
FROM measurements;
~~~

**Why it works:** The expression calculates the requested value while following the function's unit, domain, grouping, or NULL rules.

| Previous: [Chapter 116 - Choose the Least Value with LEAST](./116-choose-the-least-value.md) | Next: [Chapter 118 - Calculate Logarithms with LOG](./118-calculate-logarithms-with-log.md) |
## References

- [LN() function](https://dev.mysql.com/doc/refman/8.4/en/mathematical-functions.html#function_ln)

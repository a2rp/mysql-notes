# Chapter 118 - Calculate Logarithms with LOG

| Previous: [Chapter 117 - Calculate Natural Logarithms with LN](./117-calculate-natural-logarithms-with-ln.md) | Next: [Chapter 119 - Calculate Base-Ten Logarithms](./119-calculate-base-ten-logarithms.md) |

## Core idea

LOG() calculates a logarithm. In MySQL, the one-argument form is the natural logarithm, while LOG(base, value) specifies another base.

## Syntax

~~~sql
LOG(value) | LOG(base, value)
~~~

## Worked examples

~~~sql
SELECT LOG(1) AS result;
~~~

**Result:** 0

~~~sql
SELECT LOG(EXP(1)) AS result;
~~~

**Result:** 1

~~~sql
SELECT LOG(2, 8) AS result;
~~~

**Result:** 3, because 2^3 = 8

~~~sql
SELECT LOG(10, 1000) AS result;
~~~

**Result:** 3

~~~sql
SELECT LOG(2, -8) AS result;
~~~

**Result:** NULL; a logarithm's value must be positive

## Applying it to table data

Use a descriptive alias for a calculated column. For grouped calculations, add GROUP BY and use HAVING when filtering an aggregate result.

~~~sql
SELECT category, LOG(measurement) AS result
FROM measurements
GROUP BY category;
~~~

## Common mistakes

The argument order for two arguments is base first, value second. The base must be positive and not equal to 1, and the value must be positive. LOG(x) without a base uses e.

## Questions with answers

1. **What is the main purpose of this function?** LOG() calculates a logarithm.
2. **What should I check before using it?** The argument order for two arguments is base first, value second. The base must be positive and not equal to 1, and the value must be positive. LOG(x) without a base uses e.
3. **How do I use it with rows?** Put a column expression in the function call; for a summary per category, group the rows by that category.

## Exercises with solutions

1. **Evaluate a simple input.**

   ~~~sql
   SELECT LOG(2) AS result;
   ~~~

   **Solution:** The query evaluates the function for 2 and labels the result `result`.

2. **Calculate a value for every record.**

   ~~~sql
   SELECT record_id, LOG(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** Each selected row receives its own calculated result.

3. **Handle missing or invalid data.** Decide how NULL and any invalid domain values should appear before using the result in a report.

   **Solution:** Keep missing values as NULL unless the business rule defines a fallback. Use CASE to guard domain restrictions.

## Coding challenge with solution

**Challenge:** Calculate each positive measurement's logarithm in base 2, returning NULL for non-positive rows.

~~~sql
SELECT measurement_id,
       CASE WHEN reading > 0 THEN LOG(2, reading) ELSE NULL END AS log_base_2
FROM measurements;
~~~

**Why it works:** The expression calculates the requested value while following the function's unit, domain, grouping, or NULL rules.

| Previous: [Chapter 117 - Calculate Natural Logarithms with LN](./117-calculate-natural-logarithms-with-ln.md) | Next: [Chapter 119 - Calculate Base-Ten Logarithms](./119-calculate-base-ten-logarithms.md) |
## References

- [LOG() function](https://dev.mysql.com/doc/refman/8.4/en/mathematical-functions.html#function_log)

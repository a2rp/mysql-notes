# Chapter 119 - Calculate Base-Ten Logarithms

| Previous: [Chapter 118 - Calculate Logarithms with LOG](./118-calculate-logarithms-with-log.md) | Next: [Chapter 120 - Calculate Base-Two Logarithms](./120-calculate-base-two-logarithms.md) |

## Core idea

LOG10(x) returns the logarithm of x to base 10. It answers the question: which power of 10 produces x? Its input must be positive.

## Syntax

~~~sql
LOG10(number)
~~~

## Worked examples

~~~sql
SELECT LOG10(1) AS result;
~~~

**Result:** 0

~~~sql
SELECT LOG10(10) AS result;
~~~

**Result:** 1

~~~sql
SELECT LOG10(1000) AS result;
~~~

**Result:** 3

~~~sql
SELECT LOG10(0.01) AS result;
~~~

**Result:** -2

~~~sql
SELECT LOG10(0) AS result;
~~~

**Result:** NULL because the logarithm is undefined for zero

## Applying it to table data

Give calculated columns clear aliases. If the function is an aggregate, pair it with GROUP BY to summarize categories and use HAVING to filter the resulting groups.

~~~sql
SELECT LOG10(value) AS calculated_value
FROM measurements;
~~~

## Common mistakes

Only positive values have real base-10 logarithms. Negative and zero inputs do not yield a real result. Use LOG(10, value) when choosing the base dynamically.

## Questions with answers

1. **What does this function calculate?** LOG10(x) returns the logarithm of x to base 10.
2. **How does it treat missing or invalid input?** Only positive values have real base-10 logarithms. Negative and zero inputs do not yield a real result. Use LOG(10, value) when choosing the base dynamically.
3. **How can I use it on a table?** Put a column or expression inside the function call and give the result a descriptive alias.

## Exercises with solutions

1. **Evaluate a simple example.**

   ~~~sql
   SELECT LOG10(2) AS result;
   ~~~

   **Solution:** The query evaluates the function for the given value and labels the output `result`.

2. **Apply the function to every row.**

   ~~~sql
   SELECT record_id, LOG10(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** Each matching row receives its own calculated value.

3. **Explain a boundary case.** Use the examples above to identify what happens for a missing value, empty result, or special input.

   **Solution:** Follow the function-specific rule in the common mistakes section; do not assume NULL means zero.

## Coding challenge with solution

**Challenge:** Return base-10 logarithms for positive sensor readings and NULL for all other readings.

~~~sql
SELECT sensor_id,
       CASE WHEN reading > 0 THEN LOG10(reading) ELSE NULL END AS log10_reading
FROM sensor_readings;
~~~

**Why it works:** The query uses the function at the right scope, labels the result clearly, and observes its input and NULL behavior.

| Previous: [Chapter 118 - Calculate Logarithms with LOG](./118-calculate-logarithms-with-log.md) | Next: [Chapter 120 - Calculate Base-Two Logarithms](./120-calculate-base-two-logarithms.md) |
## References

- [LOG10() function](https://dev.mysql.com/doc/refman/8.4/en/mathematical-functions.html#function_log10)

# Chapter 126 - Use POWER as an Alias for POW

| Previous: [Chapter 125 - Raise Values to a Power with POW](./125-raise-values-to-a-power-with-pow.md) | Next: [Chapter 127 - Convert Degrees to Radians](./127-convert-degrees-to-radians.md) |

## Core idea

POWER(base, exponent) raises a base to an exponent and is equivalent to POW(base, exponent). Either name produces the same mathematical result.

## Syntax

~~~sql
POWER(base, exponent)
~~~

## Worked examples

~~~sql
SELECT POWER(2, 3) AS result;
~~~

**Result:** 8

~~~sql
SELECT POWER(10, 2) AS result;
~~~

**Result:** 100

~~~sql
SELECT POWER(16, 0.5) AS result;
~~~

**Result:** 4

~~~sql
SELECT POWER(2, -3) AS result;
~~~

**Result:** 0.125

~~~sql
SELECT POWER(3, 2) = POW(3, 2) AS same_result;
~~~

**Result:** 1 (true)

## Applying it to table data

Give calculated columns clear aliases. If the function is an aggregate, pair it with GROUP BY to summarize categories and use HAVING to filter the resulting groups.

~~~sql
SELECT POWER(value) AS calculated_value
FROM measurements;
~~~

## Common mistakes

Choose POW() or POWER() for readability and use a consistent style. Both support an exponent expression. Their results are numeric and may be approximate for non-integer exponents.

## Questions with answers

1. **What does this function calculate?** POWER(base, exponent) raises a base to an exponent and is equivalent to POW(base, exponent).
2. **How does it treat missing or invalid input?** Choose POW() or POWER() for readability and use a consistent style. Both support an exponent expression. Their results are numeric and may be approximate for non-integer exponents.
3. **How can I use it on a table?** Put a column or expression inside the function call and give the result a descriptive alias.

## Exercises with solutions

1. **Evaluate a simple example.**

   ~~~sql
   SELECT POWER(2) AS result;
   ~~~

   **Solution:** The query evaluates the function for the given value and labels the output `result`.

2. **Apply the function to every row.**

   ~~~sql
   SELECT record_id, POWER(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** Each matching row receives its own calculated value.

3. **Explain a boundary case.** Use the examples above to identify what happens for a missing value, empty result, or special input.

   **Solution:** Follow the function-specific rule in the common mistakes section; do not assume NULL means zero.

## Coding challenge with solution

**Challenge:** Compute the compound-growth factor (1 + rate)^periods for each savings scenario.

~~~sql
SELECT scenario_id,
       POWER(1 + annual_rate, years) AS growth_factor
FROM savings_scenarios;
~~~

**Why it works:** The query uses the function at the right scope, labels the result clearly, and observes its input and NULL behavior.

| Previous: [Chapter 125 - Raise Values to a Power with POW](./125-raise-values-to-a-power-with-pow.md) | Next: [Chapter 127 - Convert Degrees to Radians](./127-convert-degrees-to-radians.md) |
## References

- [POWER() function](https://dev.mysql.com/doc/refman/8.4/en/mathematical-functions.html#function_power)

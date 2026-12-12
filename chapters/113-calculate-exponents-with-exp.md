# Chapter 113 - Calculate Exponents with EXP

| Previous: [Chapter 112 - Divide into Integer Quotients with DIV](./112-divide-into-integer-quotients-with-div.md) | Next: [Chapter 114 - Round Down with FLOOR](./114-round-down-with-floor.md) |

## Core idea

EXP(x) returns e raised to the power x, where e is the natural-logarithm base, approximately 2.71828. It is the inverse operation of LN() for valid positive values.

## Syntax

~~~sql
EXP(number)
~~~

## Worked examples

~~~sql
SELECT EXP(0) AS result;
~~~

**Result:** 1

~~~sql
SELECT EXP(1) AS result;
~~~

**Result:** Approximately 2.71828

~~~sql
SELECT EXP(2) AS result;
~~~

**Result:** Approximately 7.38906

~~~sql
SELECT LN(EXP(3)) AS result;
~~~

**Result:** Approximately 3

~~~sql
SELECT EXP(NULL) AS result;
~~~

**Result:** NULL

## Applying it to table data

Use a descriptive alias for a calculated column. For grouped calculations, add GROUP BY and use HAVING when filtering an aggregate result.

~~~sql
SELECT category, EXP(measurement) AS result
FROM measurements
GROUP BY category;
~~~

## Common mistakes

Results can grow very quickly and may overflow for large inputs. Floating-point results are approximate. EXP(x) means e^x; use POW(base, exponent) for another base.

## Questions with answers

1. **What is the main purpose of this function?** EXP(x) returns e raised to the power x, where e is the natural-logarithm base, approximately 2.
2. **What should I check before using it?** Results can grow very quickly and may overflow for large inputs. Floating-point results are approximate. EXP(x) means e^x; use POW(base, exponent) for another base.
3. **How do I use it with rows?** Put a column expression in the function call; for a summary per category, group the rows by that category.

## Exercises with solutions

1. **Evaluate a simple input.**

   ~~~sql
   SELECT EXP(2) AS result;
   ~~~

   **Solution:** The query evaluates the function for 2 and labels the result `result`.

2. **Calculate a value for every record.**

   ~~~sql
   SELECT record_id, EXP(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** Each selected row receives its own calculated result.

3. **Handle missing or invalid data.** Decide how NULL and any invalid domain values should appear before using the result in a report.

   **Solution:** Keep missing values as NULL unless the business rule defines a fallback. Use CASE to guard domain restrictions.

## Coding challenge with solution

**Challenge:** Calculate a continuous growth projection using initial value P and rate r over time t: P multiplied by e^(r*t).

~~~sql
SELECT account_id, initial_amount,
       initial_amount * EXP(annual_rate * years) AS projected_amount
FROM growth_scenarios;
~~~

**Why it works:** The expression calculates the requested value while following the function's unit, domain, grouping, or NULL rules.

| Previous: [Chapter 112 - Divide into Integer Quotients with DIV](./112-divide-into-integer-quotients-with-div.md) | Next: [Chapter 114 - Round Down with FLOOR](./114-round-down-with-floor.md) |
## References

- [EXP() function](https://dev.mysql.com/doc/refman/8.4/en/mathematical-functions.html#function_exp)

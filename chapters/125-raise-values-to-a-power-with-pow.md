# Chapter 125 - Raise Values to a Power with POW

| Previous: [Chapter 124 - Use the Constant PI](./124-use-the-constant-pi.md) | Next: [Chapter 126 - Use POWER as an Alias for POW](./126-use-power-as-an-alias-for-pow.md) |

## Core idea

POW(base, exponent) returns the base raised to the exponent. It is useful for squares, cubes, and other exponential calculations.

## Syntax

~~~sql
POW(base, exponent)
~~~

## Worked examples

~~~sql
SELECT POW(2, 3) AS result;
~~~

**Result:** 8

~~~sql
SELECT POW(5, 2) AS result;
~~~

**Result:** 25

~~~sql
SELECT POW(9, 0.5) AS result;
~~~

**Result:** 3

~~~sql
SELECT POW(2, -2) AS result;
~~~

**Result:** 0.25

~~~sql
SELECT POW(-2, 3) AS result;
~~~

**Result:** -8

## Applying it to table data

Give calculated columns clear aliases. If the function is an aggregate, pair it with GROUP BY to summarize categories and use HAVING to filter the resulting groups.

~~~sql
SELECT POW(value) AS calculated_value
FROM measurements;
~~~

## Common mistakes

POW() and POWER() are synonyms. Fractional exponents of negative bases may not have a real-valued result. Large exponents can overflow; approximate results may show floating-point rounding.

## Questions with answers

1. **What does this function calculate?** POW(base, exponent) returns the base raised to the exponent.
2. **How does it treat missing or invalid input?** POW() and POWER() are synonyms. Fractional exponents of negative bases may not have a real-valued result. Large exponents can overflow; approximate results may show floating-point rounding.
3. **How can I use it on a table?** Put a column or expression inside the function call and give the result a descriptive alias.

## Exercises with solutions

1. **Evaluate a simple example.**

   ~~~sql
   SELECT POW(2) AS result;
   ~~~

   **Solution:** The query evaluates the function for the given value and labels the output `result`.

2. **Apply the function to every row.**

   ~~~sql
   SELECT record_id, POW(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** Each matching row receives its own calculated value.

3. **Explain a boundary case.** Use the examples above to identify what happens for a missing value, empty result, or special input.

   **Solution:** Follow the function-specific rule in the common mistakes section; do not assume NULL means zero.

## Coding challenge with solution

**Challenge:** Calculate each rectangle's diagonal using the Pythagorean theorem.

~~~sql
SELECT rectangle_id,
       SQRT(POW(width, 2) + POW(height, 2)) AS diagonal
FROM rectangles;
~~~

**Why it works:** The query uses the function at the right scope, labels the result clearly, and observes its input and NULL behavior.

| Previous: [Chapter 124 - Use the Constant PI](./124-use-the-constant-pi.md) | Next: [Chapter 126 - Use POWER as an Alias for POW](./126-use-power-as-an-alias-for-pow.md) |
## References

- [POW() function](https://dev.mysql.com/doc/refman/8.4/en/mathematical-functions.html#function_pow)

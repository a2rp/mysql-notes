# Chapter 124 - Use the Constant PI

| Previous: [Chapter 123 - Find Remainders with MOD](./123-find-remainders-with-mod.md) | Next: [Chapter 125 - Raise Values to a Power with POW](./125-raise-values-to-a-power-with-pow.md) |

## Core idea

PI() returns an approximation of the mathematical constant π, the ratio of a circle's circumference to its diameter. Use the function in circle calculations and angle conversions.

## Syntax

~~~sql
PI()
~~~

## Worked examples

~~~sql
SELECT PI() AS pi_value;
~~~

**Result:** Approximately 3.141593

~~~sql
SELECT 2 * PI() AS full_turn_radians;
~~~

**Result:** Approximately 6.283185

~~~sql
SELECT PI() * 5 * 5 AS area_of_circle;
~~~

**Result:** Approximately 78.539816 for radius 5

~~~sql
SELECT 2 * PI() * 5 AS circumference;
~~~

**Result:** Approximately 31.415927 for radius 5

~~~sql
SELECT DEGREES(PI()) AS degrees;
~~~

**Result:** 180

## Applying it to table data

Give calculated columns clear aliases. If the function is an aggregate, pair it with GROUP BY to summarize categories and use HAVING to filter the resulting groups.

~~~sql
SELECT PI(value) AS calculated_value
FROM measurements;
~~~

## Common mistakes

PI() is an approximation, so calculated results are approximate. The function takes no arguments. Keep radius and diameter distinct: area uses radius squared, while circumference uses diameter or 2πr.

## Questions with answers

1. **What does this function calculate?** PI() returns an approximation of the mathematical constant π, the ratio of a circle's circumference to its diameter.
2. **How does it treat missing or invalid input?** PI() is an approximation, so calculated results are approximate. The function takes no arguments. Keep radius and diameter distinct: area uses radius squared, while circumference uses diameter or 2πr.
3. **How can I use it on a table?** Put a column or expression inside the function call and give the result a descriptive alias.

## Exercises with solutions

1. **Evaluate a simple example.**

   ~~~sql
   SELECT PI(2) AS result;
   ~~~

   **Solution:** The query evaluates the function for the given value and labels the output `result`.

2. **Apply the function to every row.**

   ~~~sql
   SELECT record_id, PI(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** Each matching row receives its own calculated value.

3. **Explain a boundary case.** Use the examples above to identify what happens for a missing value, empty result, or special input.

   **Solution:** Follow the function-specific rule in the common mistakes section; do not assume NULL means zero.

## Coding challenge with solution

**Challenge:** For each circle, return area and circumference from its radius.

~~~sql
SELECT circle_id, radius,
       PI() * radius * radius AS area,
       2 * PI() * radius AS circumference
FROM circles;
~~~

**Why it works:** The query uses the function at the right scope, labels the result clearly, and observes its input and NULL behavior.

| Previous: [Chapter 123 - Find Remainders with MOD](./123-find-remainders-with-mod.md) | Next: [Chapter 125 - Raise Values to a Power with POW](./125-raise-values-to-a-power-with-pow.md) |
## References

- [PI() function](https://dev.mysql.com/doc/refman/8.4/en/mathematical-functions.html#function_pi)

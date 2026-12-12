# Chapter 131 - Calculate Sine with SIN

| Previous: [Chapter 130 - Read a Number's Direction with SIGN](./130-read-a-numbers-direction-with-sign.md) | Next: [Chapter 132 - Find Square Roots with SQRT](./132-find-square-roots-with-sqrt.md) |

## Core idea

SIN() calculates the sine of an angle supplied in radians. Convert a degree-valued angle with RADIANS() before passing it to SIN().

## Syntax

~~~sql
SIN(angle_in_radians)
~~~

## Worked examples

~~~sql
SELECT SIN(0) AS sine_value;
~~~

**Result:** 0

~~~sql
SELECT SIN(PI() / 2) AS sine_value;
~~~

**Result:** 1

~~~sql
SELECT SIN(PI()) AS sine_value;
~~~

**Result:** Approximately 0; small floating-point residue may appear

~~~sql
SELECT SIN(RADIANS(30)) AS sine_value;
~~~

**Result:** Approximately 0.5

~~~sql
SELECT SIN(NULL) AS sine_value;
~~~

**Result:** NULL

## Applying it to table data

Use an alias that explains the unit or meaning of a calculated result. This makes a query easier to review and its output easier to understand.

~~~sql
SELECT record_id, SIN(measurement) AS calculated_value
FROM measurements;
~~~

## Common mistakes

Input is radians, not degrees. Sine output is approximate, so compare with a tolerance rather than exact equality when testing trigonometric results.

## Questions with answers

1. **What does this function do?** SIN() calculates the sine of an angle supplied in radians.
2. **What input detail matters most?** Input is radians, not degrees. Sine output is approximate, so compare with a tolerance rather than exact equality when testing trigonometric results.
3. **How can the result be used in a query?** Put a number or column expression inside the function and select it with a descriptive alias.

## Exercises with solutions

1. **Evaluate one value.**

   ~~~sql
   SELECT SIN(2) AS result;
   ~~~

   **Solution:** The function is evaluated for 2 and the output column is named `result`.

2. **Apply the function to stored values.**

   ~~~sql
   SELECT record_id, SIN(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** The query returns one calculated output for each row.

3. **Choose appropriate handling for a boundary or NULL case.**

   **Solution:** Apply the input rule described above. Keep NULL as NULL unless the data rules explicitly define a fallback.

## Coding challenge with solution

**Challenge:** Find each ramp's vertical component when its length and angle in degrees are known.

~~~sql
SELECT ramp_id,
       length * SIN(RADIANS(angle_degrees)) AS vertical_component
FROM ramps;
~~~

**Why it works:** It expresses the requested calculation directly and names the result so the output is easy to interpret.

| Previous: [Chapter 130 - Read a Number's Direction with SIGN](./130-read-a-numbers-direction-with-sign.md) | Next: [Chapter 132 - Find Square Roots with SQRT](./132-find-square-roots-with-sqrt.md) |
## References

- [SIN() function](https://dev.mysql.com/doc/refman/8.4/en/mathematical-functions.html#function_sin)

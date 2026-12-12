# Chapter 127 - Convert Degrees to Radians

| Previous: [Chapter 126 - Use POWER as an Alias for POW](./126-use-power-as-an-alias-for-pow.md) | Next: [Chapter 128 - Generate Random Values with RAND](./128-generate-random-values-with-rand.md) |

## Core idea

RADIANS() converts an angle measured in degrees into radians. A half-turn is 180 degrees or π radians, so the conversion is degrees multiplied by π/180.

## Syntax

~~~sql
RADIANS(degrees)
~~~

## Worked examples

~~~sql
SELECT RADIANS(180) AS radians;
~~~

**Result:** Approximately 3.141593 (π)

~~~sql
SELECT RADIANS(90) AS radians;
~~~

**Result:** Approximately 1.570796 (π/2)

~~~sql
SELECT RADIANS(0) AS radians;
~~~

**Result:** 0

~~~sql
SELECT COS(RADIANS(60)) AS cosine;
~~~

**Result:** Approximately 0.5

~~~sql
SELECT RADIANS(-45) AS radians;
~~~

**Result:** Approximately -0.785398

## Applying it to table data

Use an alias that explains the unit or meaning of a calculated result. This makes a query easier to review and its output easier to understand.

~~~sql
SELECT record_id, RADIANS(measurement) AS calculated_value
FROM measurements;
~~~

## Common mistakes

Trigonometric functions expect radians. Convert degree-valued columns before using SIN(), COS(), TAN(), or COT(). Conversion results use approximate numeric values.

## Questions with answers

1. **What does this function do?** RADIANS() converts an angle measured in degrees into radians.
2. **What input detail matters most?** Trigonometric functions expect radians. Convert degree-valued columns before using SIN(), COS(), TAN(), or COT(). Conversion results use approximate numeric values.
3. **How can the result be used in a query?** Put a number or column expression inside the function and select it with a descriptive alias.

## Exercises with solutions

1. **Evaluate one value.**

   ~~~sql
   SELECT RADIANS(2) AS result;
   ~~~

   **Solution:** The function is evaluated for 2 and the output column is named `result`.

2. **Apply the function to stored values.**

   ~~~sql
   SELECT record_id, RADIANS(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** The query returns one calculated output for each row.

3. **Choose appropriate handling for a boundary or NULL case.**

   **Solution:** Apply the input rule described above. Keep NULL as NULL unless the data rules explicitly define a fallback.

## Coding challenge with solution

**Challenge:** For every angle stored in degrees, return its radian value and cosine.

~~~sql
SELECT angle_id, angle_degrees,
       RADIANS(angle_degrees) AS angle_radians,
       COS(RADIANS(angle_degrees)) AS cosine_value
FROM angles;
~~~

**Why it works:** It expresses the requested calculation directly and names the result so the output is easy to interpret.

| Previous: [Chapter 126 - Use POWER as an Alias for POW](./126-use-power-as-an-alias-for-pow.md) | Next: [Chapter 128 - Generate Random Values with RAND](./128-generate-random-values-with-rand.md) |
## References

- [RADIANS() function](https://dev.mysql.com/doc/refman/8.4/en/mathematical-functions.html#function_radians)

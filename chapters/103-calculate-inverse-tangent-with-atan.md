# Chapter 103 - Calculate Inverse Tangent with ATAN

| Previous: [Chapter 102 - Calculate Inverse Sine with ASIN](./102-calculate-inverse-sine-with-asin.md) | Next: [Chapter 104 - Find an Angle from Coordinates with ATAN2](./104-find-an-angle-from-coordinates-with-atan2.md) |

## Core idea

ATAN() returns the principal angle whose tangent is a supplied ratio. The result is in radians and approaches, but does not reach, plus or minus pi/2 for very large magnitudes.

## Syntax

~~~sql
ATAN(number)
~~~

## Worked examples

~~~sql
SELECT ATAN(0) AS angle_radians;
~~~

**Result:** 0 radians

~~~sql
SELECT DEGREES(ATAN(1)) AS angle_degrees;
~~~

**Result:** 45 degrees

~~~sql
SELECT DEGREES(ATAN(-1)) AS angle_degrees;
~~~

**Result:** -45 degrees

~~~sql
SELECT DEGREES(ATAN(1000000)) AS angle_degrees;
~~~

**Result:** A value close to 90 degrees

~~~sql
SELECT ATAN(NULL) AS angle;
~~~

**Result:** NULL

## Practical use

A calculated value is most useful when its units and meaning are clear. Use a descriptive alias, validate inputs when the function has a restricted domain, and combine this function with other expressions only when the calculation remains understandable.

~~~sql
SELECT ATAN(value) AS calculated_value
FROM measurements
WHERE value IS NOT NULL;
~~~

## Common mistakes

ATAN() takes one ratio. A ratio cannot identify the quadrant of a coordinate pair; use ATAN2(y, x) for that case. Convert the result with DEGREES() only when degrees are needed.

## Questions with answers

1. **What does this function return?** ATAN() returns the principal angle whose tangent is a supplied ratio.
2. **What unit or input rule should I remember?** ATAN() takes one ratio. A ratio cannot identify the quadrant of a coordinate pair; use ATAN2(y, x) for that case. Convert the result with DEGREES() only when degrees are needed.
3. **How can I apply it to every row?** Put a column expression inside the function in a SELECT list, then name the result with `AS`.

## Exercises with solutions

1. **Evaluate the function for a simple value.**

   ~~~sql
   SELECT ATAN(2) AS result;
   ~~~

   **Solution:** The query evaluates the function for 2 and labels the result `result`.

2. **Apply it to a table column.**

   ~~~sql
   SELECT record_id, ATAN(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** The function is evaluated once for each row returned by the query.

3. **Handle a missing or invalid value thoughtfully.** Check whether the argument is NULL or outside the function's allowed domain before calculating. Do not silently replace missing data with zero unless zero has the correct meaning.

   **Solution:** Use a `CASE` expression for domain validation. Use `COALESCE()` only when a default is a documented part of the rule.

## Coding challenge with solution

**Challenge:** Calculate the incline angle in degrees from each ramp's slope.

~~~sql
SELECT ramp_name, slope,
       DEGREES(ATAN(slope)) AS incline_degrees
FROM ramps;
~~~

**Why it works:** The query calculates the requested value for each relevant row, gives the result a useful name, and follows the function's input rules.

| Previous: [Chapter 102 - Calculate Inverse Sine with ASIN](./102-calculate-inverse-sine-with-asin.md) | Next: [Chapter 104 - Find an Angle from Coordinates with ATAN2](./104-find-an-angle-from-coordinates-with-atan2.md) |
## References

- [ATAN() function](https://dev.mysql.com/doc/refman/8.4/en/mathematical-functions.html#function_atan)

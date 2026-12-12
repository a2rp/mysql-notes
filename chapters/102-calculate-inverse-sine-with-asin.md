# Chapter 102 - Calculate Inverse Sine with ASIN

| Previous: [Chapter 101 - Calculate Inverse Cosine with ACOS](./101-calculate-inverse-cosine-with-acos.md) | Next: [Chapter 103 - Calculate Inverse Tangent with ATAN](./103-calculate-inverse-tangent-with-atan.md) |

## Core idea

ASIN() reverses sine and returns a principal angle in radians for an input ratio from -1 through 1. Use DEGREES() to display the result in degrees.

## Syntax

~~~sql
ASIN(number)
~~~

## Worked examples

~~~sql
SELECT ASIN(0) AS angle_radians;
~~~

**Result:** 0 radians

~~~sql
SELECT DEGREES(ASIN(0.5)) AS angle_degrees;
~~~

**Result:** 30 degrees

~~~sql
SELECT DEGREES(ASIN(1)) AS angle_degrees;
~~~

**Result:** 90 degrees

~~~sql
SELECT DEGREES(ASIN(-1)) AS angle_degrees;
~~~

**Result:** -90 degrees

~~~sql
SELECT ASIN(2) AS angle;
~~~

**Result:** NULL because 2 is outside the valid domain.

## Practical use

A calculated value is most useful when its units and meaning are clear. Use a descriptive alias, validate inputs when the function has a restricted domain, and combine this function with other expressions only when the calculation remains understandable.

~~~sql
SELECT ASIN(value) AS calculated_value
FROM measurements
WHERE value IS NOT NULL;
~~~

## Common mistakes

ASIN() returns only an angle in the principal range from -pi/2 to pi/2. A sine ratio can correspond to other angles too; additional context is needed to select them.

## Questions with answers

1. **What does this function return?** ASIN() reverses sine and returns a principal angle in radians for an input ratio from -1 through 1.
2. **What unit or input rule should I remember?** ASIN() returns only an angle in the principal range from -pi/2 to pi/2. A sine ratio can correspond to other angles too; additional context is needed to select them.
3. **How can I apply it to every row?** Put a column expression inside the function in a SELECT list, then name the result with `AS`.

## Exercises with solutions

1. **Evaluate the function for a simple value.**

   ~~~sql
   SELECT ASIN(2) AS result;
   ~~~

   **Solution:** The query evaluates the function for 2 and labels the result `result`.

2. **Apply it to a table column.**

   ~~~sql
   SELECT record_id, ASIN(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** The function is evaluated once for each row returned by the query.

3. **Handle a missing or invalid value thoughtfully.** Check whether the argument is NULL or outside the function's allowed domain before calculating. Do not silently replace missing data with zero unless zero has the correct meaning.

   **Solution:** Use a `CASE` expression for domain validation. Use `COALESCE()` only when a default is a documented part of the rule.

## Coding challenge with solution

**Challenge:** Return each vertical ratio and its angle in degrees, guarding against values outside the valid domain.

~~~sql
SELECT component_y,
       CASE WHEN component_y BETWEEN -1 AND 1
            THEN DEGREES(ASIN(component_y))
            ELSE NULL END AS angle_degrees
FROM vectors;
~~~

**Why it works:** The query calculates the requested value for each relevant row, gives the result a useful name, and follows the function's input rules.

| Previous: [Chapter 101 - Calculate Inverse Cosine with ACOS](./101-calculate-inverse-cosine-with-acos.md) | Next: [Chapter 103 - Calculate Inverse Tangent with ATAN](./103-calculate-inverse-tangent-with-atan.md) |
## References

- [ASIN() function](https://dev.mysql.com/doc/refman/8.4/en/mathematical-functions.html#function_asin)

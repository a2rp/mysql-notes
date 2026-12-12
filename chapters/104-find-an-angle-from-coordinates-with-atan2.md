# Chapter 104 - Find an Angle from Coordinates with ATAN2

| Previous: [Chapter 103 - Calculate Inverse Tangent with ATAN](./103-calculate-inverse-tangent-with-atan.md) | Next: [Chapter 105 - Calculate Averages with AVG](./105-calculate-averages-with-avg.md) |

## Core idea

ATAN2() finds a direction from a y-coordinate and an x-coordinate, preserving the point's quadrant. Its argument order is ATAN2(y, x), and its output is radians.

## Syntax

~~~sql
ATAN2(y_coordinate, x_coordinate)
~~~

## Worked examples

~~~sql
SELECT DEGREES(ATAN2(1, 1)) AS direction;
~~~

**Result:** 45 degrees

~~~sql
SELECT DEGREES(ATAN2(1, -1)) AS direction;
~~~

**Result:** 135 degrees

~~~sql
SELECT DEGREES(ATAN2(-1, -1)) AS direction;
~~~

**Result:** -135 degrees

~~~sql
SELECT DEGREES(ATAN2(-1, 1)) AS direction;
~~~

**Result:** -45 degrees

~~~sql
SELECT DEGREES(ATAN2(0, 0)) AS direction;
~~~

**Result:** The origin has no meaningful direction; handle it explicitly.

## Practical use

A calculated value is most useful when its units and meaning are clear. Use a descriptive alias, validate inputs when the function has a restricted domain, and combine this function with other expressions only when the calculation remains understandable.

~~~sql
SELECT ATAN2(value) AS calculated_value
FROM measurements
WHERE value IS NOT NULL;
~~~

## Common mistakes

Supply y first and x second. Swapping the arguments changes the direction. A point at the origin has no direction, so special-case it rather than treating the result as a real bearing.

## Questions with answers

1. **What does this function return?** ATAN2() finds a direction from a y-coordinate and an x-coordinate, preserving the point's quadrant.
2. **What unit or input rule should I remember?** Supply y first and x second. Swapping the arguments changes the direction. A point at the origin has no direction, so special-case it rather than treating the result as a real bearing.
3. **How can I apply it to every row?** Put a column expression inside the function in a SELECT list, then name the result with `AS`.

## Exercises with solutions

1. **Evaluate the function for a simple value.**

   ~~~sql
   SELECT ATAN2(2) AS result;
   ~~~

   **Solution:** The query evaluates the function for 2 and labels the result `result`.

2. **Apply it to a table column.**

   ~~~sql
   SELECT record_id, ATAN2(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** The function is evaluated once for each row returned by the query.

3. **Handle a missing or invalid value thoughtfully.** Check whether the argument is NULL or outside the function's allowed domain before calculating. Do not silently replace missing data with zero unless zero has the correct meaning.

   **Solution:** Use a `CASE` expression for domain validation. Use `COALESCE()` only when a default is a documented part of the rule.

## Coding challenge with solution

**Challenge:** Find each point's direction in degrees and return NULL for the origin.

~~~sql
SELECT point_id,
       CASE WHEN x = 0 AND y = 0 THEN NULL
            ELSE DEGREES(ATAN2(y, x)) END AS direction_degrees
FROM points;
~~~

**Why it works:** The query calculates the requested value for each relevant row, gives the result a useful name, and follows the function's input rules.

| Previous: [Chapter 103 - Calculate Inverse Tangent with ATAN](./103-calculate-inverse-tangent-with-atan.md) | Next: [Chapter 105 - Calculate Averages with AVG](./105-calculate-averages-with-avg.md) |
## References

- [ATAN2() function](https://dev.mysql.com/doc/refman/8.4/en/mathematical-functions.html#function_atan2)

# Chapter 101 - Calculate Inverse Cosine with ACOS

| Previous: [Chapter 100 - Find Distance from Zero with ABS](./100-find-distance-from-zero-with-abs.md) | Next: [Chapter 102 - Calculate Inverse Sine with ASIN](./102-calculate-inverse-sine-with-asin.md) |

## Core idea

ACOS() reverses cosine: it returns the principal angle whose cosine is the supplied ratio. Input must be in the inclusive range -1 to 1; the result is in radians. Wrap it in DEGREES() for degrees.

## Syntax

~~~sql
ACOS(number)
~~~

## Worked examples

~~~sql
SELECT ACOS(1) AS angle_radians;
~~~

**Result:** 0 radians

~~~sql
SELECT DEGREES(ACOS(1)) AS angle_degrees;
~~~

**Result:** 0 degrees

~~~sql
SELECT DEGREES(ACOS(0)) AS angle_degrees;
~~~

**Result:** 90 degrees

~~~sql
SELECT DEGREES(ACOS(-1)) AS angle_degrees;
~~~

**Result:** 180 degrees

~~~sql
SELECT ACOS(1.5) AS angle;
~~~

**Result:** NULL because the ratio is outside [-1, 1].

## Practical use

A calculated value is most useful when its units and meaning are clear. Use a descriptive alias, validate inputs when the function has a restricted domain, and combine this function with other expressions only when the calculation remains understandable.

~~~sql
SELECT ACOS(value) AS calculated_value
FROM measurements
WHERE value IS NOT NULL;
~~~

## Common mistakes

ACOS() expects a cosine ratio, not degrees or radians. Floating-point calculations may drift just outside the valid range, so validate or deliberately clamp a computed ratio only when that matches the domain rules.

## Questions with answers

1. **What does this function return?** ACOS() reverses cosine: it returns the principal angle whose cosine is the supplied ratio.
2. **What unit or input rule should I remember?** ACOS() expects a cosine ratio, not degrees or radians. Floating-point calculations may drift just outside the valid range, so validate or deliberately clamp a computed ratio only when that matches the domain rules.
3. **How can I apply it to every row?** Put a column expression inside the function in a SELECT list, then name the result with `AS`.

## Exercises with solutions

1. **Evaluate the function for a simple value.**

   ~~~sql
   SELECT ACOS(2) AS result;
   ~~~

   **Solution:** The query evaluates the function for 2 and labels the result `result`.

2. **Apply it to a table column.**

   ~~~sql
   SELECT record_id, ACOS(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** The function is evaluated once for each row returned by the query.

3. **Handle a missing or invalid value thoughtfully.** Check whether the argument is NULL or outside the function's allowed domain before calculating. Do not silently replace missing data with zero unless zero has the correct meaning.

   **Solution:** Use a `CASE` expression for domain validation. Use `COALESCE()` only when a default is a documented part of the rule.

## Coding challenge with solution

**Challenge:** Convert each valid cosine ratio to an angle in degrees. Invalid ratios should produce NULL.

~~~sql
SELECT pair_id,
       CASE WHEN cosine_ratio BETWEEN -1 AND 1
            THEN DEGREES(ACOS(cosine_ratio))
            ELSE NULL END AS angle_degrees
FROM vector_pairs;
~~~

**Why it works:** The query calculates the requested value for each relevant row, gives the result a useful name, and follows the function's input rules.

| Previous: [Chapter 100 - Find Distance from Zero with ABS](./100-find-distance-from-zero-with-abs.md) | Next: [Chapter 102 - Calculate Inverse Sine with ASIN](./102-calculate-inverse-sine-with-asin.md) |
## References

- [ACOS() function](https://dev.mysql.com/doc/refman/8.4/en/mathematical-functions.html#function_acos)

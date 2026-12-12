# Chapter 108 - Calculate Cosine with COS

| Previous: [Chapter 107 - Use CEILING as an Alias for CEIL](./107-use-ceiling-as-an-alias-for-ceil.md) | Next: [Chapter 109 - Calculate Cotangent with COT](./109-calculate-cotangent-with-cot.md) |

## Core idea

COS() calculates the cosine of an angle supplied in radians. Convert degree-based input with RADIANS() first.

## Syntax

~~~sql
COS(angle_in_radians)
~~~

## Worked examples

~~~sql
SELECT COS(0) AS cosine_value;
~~~

**Result:** 1

~~~sql
SELECT COS(PI() / 3) AS cosine_value;
~~~

**Result:** Approximately 0.5

~~~sql
SELECT COS(RADIANS(60)) AS cosine_value;
~~~

**Result:** Approximately 0.5

~~~sql
SELECT COS(PI()) AS cosine_value;
~~~

**Result:** -1

~~~sql
SELECT COS(NULL) AS cosine_value;
~~~

**Result:** NULL

## Practical use

A calculated value is most useful when its units and meaning are clear. Use a descriptive alias, validate inputs when the function has a restricted domain, and combine this function with other expressions only when the calculation remains understandable.

~~~sql
SELECT COS(value) AS calculated_value
FROM measurements
WHERE value IS NOT NULL;
~~~

## Common mistakes

COS(60) means 60 radians, not 60 degrees. Use RADIANS(degrees). Results may be approximate because trigonometric calculations use floating-point values.

## Questions with answers

1. **What does this function return?** COS() calculates the cosine of an angle supplied in radians.
2. **What unit or input rule should I remember?** COS(60) means 60 radians, not 60 degrees. Use RADIANS(degrees). Results may be approximate because trigonometric calculations use floating-point values.
3. **How can I apply it to every row?** Put a column expression inside the function in a SELECT list, then name the result with `AS`.

## Exercises with solutions

1. **Evaluate the function for a simple value.**

   ~~~sql
   SELECT COS(2) AS result;
   ~~~

   **Solution:** The query evaluates the function for 2 and labels the result `result`.

2. **Apply it to a table column.**

   ~~~sql
   SELECT record_id, COS(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** The function is evaluated once for each row returned by the query.

3. **Handle a missing or invalid value thoughtfully.** Check whether the argument is NULL or outside the function's allowed domain before calculating. Do not silently replace missing data with zero unless zero has the correct meaning.

   **Solution:** Use a `CASE` expression for domain validation. Use `COALESCE()` only when a default is a documented part of the rule.

## Coding challenge with solution

**Challenge:** Calculate each bearing's cosine after converting its degree value to radians.

~~~sql
SELECT bearing_degrees,
       COS(RADIANS(bearing_degrees)) AS horizontal_component
FROM bearings;
~~~

**Why it works:** The query calculates the requested value for each relevant row, gives the result a useful name, and follows the function's input rules.

| Previous: [Chapter 107 - Use CEILING as an Alias for CEIL](./107-use-ceiling-as-an-alias-for-ceil.md) | Next: [Chapter 109 - Calculate Cotangent with COT](./109-calculate-cotangent-with-cot.md) |
## References

- [COS() function](https://dev.mysql.com/doc/refman/8.4/en/mathematical-functions.html#function_cos)

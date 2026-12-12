# Chapter 109 - Calculate Cotangent with COT

| Previous: [Chapter 108 - Calculate Cosine with COS](./108-calculate-cosine-with-cos.md) | Next: [Chapter 110 - Count Rows and Values with COUNT](./110-count-rows-and-values-with-count.md) |

## Core idea

COT() returns the cotangent of an angle in radians. Cotangent is cosine divided by sine, or the reciprocal of tangent where defined.

## Syntax

~~~sql
COT(angle_in_radians)
~~~

## Worked examples

~~~sql
SELECT COT(PI() / 4) AS cotangent;
~~~

**Result:** Approximately 1

~~~sql
SELECT COT(PI() / 3) AS cotangent;
~~~

**Result:** Approximately 0.57735

~~~sql
SELECT COT(RADIANS(45)) AS cotangent;
~~~

**Result:** Approximately 1

~~~sql
SELECT COT(PI() / 2) AS cotangent;
~~~

**Result:** Approximately 0

~~~sql
SELECT COT(0) AS cotangent;
~~~

**Result:** NULL/error-like undefined result because sine is zero

## Applying it to table data

Use a descriptive alias for a calculated column. For grouped calculations, add GROUP BY and use HAVING when filtering an aggregate result.

~~~sql
SELECT category, COT(measurement) AS result
FROM measurements
GROUP BY category;
~~~

## Common mistakes

Input is radians, not degrees. Cotangent is undefined where sine is zero, such as zero radians; avoid relying on such inputs. Floating-point output is approximate.

## Questions with answers

1. **What is the main purpose of this function?** COT() returns the cotangent of an angle in radians.
2. **What should I check before using it?** Input is radians, not degrees. Cotangent is undefined where sine is zero, such as zero radians; avoid relying on such inputs. Floating-point output is approximate.
3. **How do I use it with rows?** Put a column expression in the function call; for a summary per category, group the rows by that category.

## Exercises with solutions

1. **Evaluate a simple input.**

   ~~~sql
   SELECT COT(2) AS result;
   ~~~

   **Solution:** The query evaluates the function for 2 and labels the result `result`.

2. **Calculate a value for every record.**

   ~~~sql
   SELECT record_id, COT(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** Each selected row receives its own calculated result.

3. **Handle missing or invalid data.** Decide how NULL and any invalid domain values should appear before using the result in a report.

   **Solution:** Keep missing values as NULL unless the business rule defines a fallback. Use CASE to guard domain restrictions.

## Coding challenge with solution

**Challenge:** Calculate each camera's cotangent from a field-of-view angle stored in degrees.

~~~sql
SELECT camera_id, COT(RADIANS(field_of_view_degrees)) AS cotangent
FROM cameras
WHERE field_of_view_degrees IS NOT NULL;
~~~

**Why it works:** The expression calculates the requested value while following the function's unit, domain, grouping, or NULL rules.

| Previous: [Chapter 108 - Calculate Cosine with COS](./108-calculate-cosine-with-cos.md) | Next: [Chapter 110 - Count Rows and Values with COUNT](./110-count-rows-and-values-with-count.md) |
## References

- [COT() function](https://dev.mysql.com/doc/refman/8.4/en/mathematical-functions.html#function_cot)

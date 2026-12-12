# Chapter 134 - Calculate Tangent with TAN

| Previous: [Chapter 133 - Add Values with SUM](./133-add-values-with-sum.md) | Next: [Chapter 135 - Truncate Values with TRUNCATE](./135-truncate-values-with-truncate.md) |

## Core idea

TAN() calculates the tangent of an angle in radians. Tangent is sine divided by cosine and becomes undefined where cosine is zero.

## Syntax

~~~sql
TAN(angle_in_radians)
~~~

## Worked examples

~~~sql
SELECT TAN(0) AS tangent_value;
~~~

**Result:** 0

~~~sql
SELECT TAN(PI() / 4) AS tangent_value;
~~~

**Result:** Approximately 1

~~~sql
SELECT TAN(RADIANS(45)) AS tangent_value;
~~~

**Result:** Approximately 1

~~~sql
SELECT TAN(PI()) AS tangent_value;
~~~

**Result:** Approximately 0; floating-point residue may appear

~~~sql
SELECT TAN(PI() / 2) AS tangent_value;
~~~

**Result:** Undefined mathematically; floating-point computation may produce a very large value

## Applying it to table data

Use an alias that explains the unit or meaning of a calculated result. This makes a query easier to review and its output easier to understand.

~~~sql
SELECT record_id, TAN(measurement) AS calculated_value
FROM measurements;
~~~

## Common mistakes

Use radians or convert degree inputs with RADIANS(). Tangent is undefined where cosine is zero, even if floating-point arithmetic returns a large finite-looking number. Avoid relying on exact equality for approximate trig output.

## Questions with answers

1. **What does this function do?** TAN() calculates the tangent of an angle in radians.
2. **What input detail matters most?** Use radians or convert degree inputs with RADIANS(). Tangent is undefined where cosine is zero, even if floating-point arithmetic returns a large finite-looking number. Avoid relying on exact equality for approximate trig output.
3. **How can the result be used in a query?** Put a number or column expression inside the function and select it with a descriptive alias.

## Exercises with solutions

1. **Evaluate one value.**

   ~~~sql
   SELECT TAN(2) AS result;
   ~~~

   **Solution:** The function is evaluated for 2 and the output column is named `result`.

2. **Apply the function to stored values.**

   ~~~sql
   SELECT record_id, TAN(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** The query returns one calculated output for each row.

3. **Choose appropriate handling for a boundary or NULL case.**

   **Solution:** Apply the input rule described above. Keep NULL as NULL unless the data rules explicitly define a fallback.

## Coding challenge with solution

**Challenge:** Calculate the horizontal run for each ramp when its rise and incline angle in degrees are known.

~~~sql
SELECT ramp_id, rise,
       rise / TAN(RADIANS(angle_degrees)) AS horizontal_run
FROM ramps
WHERE angle_degrees IS NOT NULL;
~~~

**Why it works:** It expresses the requested calculation directly and names the result so the output is easy to interpret.

| Previous: [Chapter 133 - Add Values with SUM](./133-add-values-with-sum.md) | Next: [Chapter 135 - Truncate Values with TRUNCATE](./135-truncate-values-with-truncate.md) |
## References

- [TAN() function](https://dev.mysql.com/doc/refman/8.4/en/mathematical-functions.html#function_tan)

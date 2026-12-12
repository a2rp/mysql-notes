# Chapter 132 - Find Square Roots with SQRT

| Previous: [Chapter 131 - Calculate Sine with SIN](./131-calculate-sine-with-sin.md) | Next: [Chapter 133 - Add Values with SUM](./133-add-values-with-sum.md) |

## Core idea

SQRT(x) returns the non-negative square root of x. For example, the square root of 49 is 7 because 7 multiplied by 7 equals 49.

## Syntax

~~~sql
SQRT(number)
~~~

## Worked examples

~~~sql
SELECT SQRT(49) AS root;
~~~

**Result:** 7

~~~sql
SELECT SQRT(2.25) AS root;
~~~

**Result:** 1.5

~~~sql
SELECT SQRT(0) AS root;
~~~

**Result:** 0

~~~sql
SELECT SQRT(-9) AS root;
~~~

**Result:** NULL because a negative value has no real square root

~~~sql
SELECT SQRT(POW(3, 2) + POW(4, 2)) AS distance;
~~~

**Result:** 5

## Applying it to table data

Use an alias that explains the unit or meaning of a calculated result. This makes a query easier to review and its output easier to understand.

~~~sql
SELECT record_id, SQRT(measurement) AS calculated_value
FROM measurements;
~~~

## Common mistakes

Real-valued square roots require a non-negative input. Validate input when a column might contain negatives. Floating-point roots may be approximate; POW(x, 0.5) is another expression but SQRT() is clearer for square roots.

## Questions with answers

1. **What does this function do?** SQRT(x) returns the non-negative square root of x.
2. **What input detail matters most?** Real-valued square roots require a non-negative input. Validate input when a column might contain negatives. Floating-point roots may be approximate; POW(x, 0.5) is another expression but SQRT() is clearer for square roots.
3. **How can the result be used in a query?** Put a number or column expression inside the function and select it with a descriptive alias.

## Exercises with solutions

1. **Evaluate one value.**

   ~~~sql
   SELECT SQRT(2) AS result;
   ~~~

   **Solution:** The function is evaluated for 2 and the output column is named `result`.

2. **Apply the function to stored values.**

   ~~~sql
   SELECT record_id, SQRT(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** The query returns one calculated output for each row.

3. **Choose appropriate handling for a boundary or NULL case.**

   **Solution:** Apply the input rule described above. Keep NULL as NULL unless the data rules explicitly define a fallback.

## Coding challenge with solution

**Challenge:** Calculate the straight-line distance from the origin for each non-negative coordinate pair.

~~~sql
SELECT point_id,
       SQRT(POW(x, 2) + POW(y, 2)) AS distance_from_origin
FROM points
WHERE x IS NOT NULL AND y IS NOT NULL;
~~~

**Why it works:** It expresses the requested calculation directly and names the result so the output is easy to interpret.

| Previous: [Chapter 131 - Calculate Sine with SIN](./131-calculate-sine-with-sin.md) | Next: [Chapter 133 - Add Values with SUM](./133-add-values-with-sum.md) |
## References

- [SQRT() function](https://dev.mysql.com/doc/refman/8.4/en/mathematical-functions.html#function_sqrt)

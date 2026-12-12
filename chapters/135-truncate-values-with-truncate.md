# Chapter 135 - Truncate Values with TRUNCATE

| Previous: [Chapter 134 - Calculate Tangent with TAN](./134-calculate-tangent-with-tan.md) | Next: [All chapters](./) |

## Core idea

TRUNCATE(number, places) cuts off digits without rounding. Positive places keep decimal digits, zero removes the fractional part, and negative places remove digits to the left of the decimal point. The result moves toward zero.

## Syntax

~~~sql
TRUNCATE(number, decimal_places)
~~~

## Worked examples

~~~sql
SELECT TRUNCATE(12.349, 2) AS result;
~~~

**Result:** 12.34

~~~sql
SELECT TRUNCATE(12.349, 0) AS result;
~~~

**Result:** 12

~~~sql
SELECT TRUNCATE(1234, -2) AS result;
~~~

**Result:** 1200

~~~sql
SELECT TRUNCATE(-12.349, 2) AS result;
~~~

**Result:** -12.34

~~~sql
SELECT TRUNCATE(ROUND(12.349, 2), 1) AS result;
~~~

**Result:** 12.3; each step has its own rule

## Applying it to table data

Use an alias that explains the unit or meaning of a calculated result. This makes a query easier to review and its output easier to understand.

~~~sql
SELECT record_id, TRUNCATE(measurement) AS calculated_value
FROM measurements;
~~~

## Common mistakes

TRUNCATE() does not round: 12.349 truncated to two places is 12.34, whereas ROUND() gives 12.35. For negative values truncation moves toward zero. Do not use it for currency unless the business rule explicitly calls for cutting digits.

## Questions with answers

1. **What does this function do?** TRUNCATE(number, places) cuts off digits without rounding.
2. **What input detail matters most?** TRUNCATE() does not round: 12.349 truncated to two places is 12.34, whereas ROUND() gives 12.35. For negative values truncation moves toward zero. Do not use it for currency unless the business rule explicitly calls for cutting digits.
3. **How can the result be used in a query?** Put a number or column expression inside the function and select it with a descriptive alias.

## Exercises with solutions

1. **Evaluate one value.**

   ~~~sql
   SELECT TRUNCATE(2) AS result;
   ~~~

   **Solution:** The function is evaluated for 2 and the output column is named `result`.

2. **Apply the function to stored values.**

   ~~~sql
   SELECT record_id, TRUNCATE(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** The query returns one calculated output for each row.

3. **Choose appropriate handling for a boundary or NULL case.**

   **Solution:** Apply the input rule described above. Keep NULL as NULL unless the data rules explicitly define a fallback.

## Coding challenge with solution

**Challenge:** Show each measured value truncated to three decimal places alongside the original reading.

~~~sql
SELECT measurement_id, reading,
       TRUNCATE(reading, 3) AS reading_to_three_places
FROM measurements;
~~~

**Why it works:** It expresses the requested calculation directly and names the result so the output is easy to interpret.

| Previous: [Chapter 134 - Calculate Tangent with TAN](./134-calculate-tangent-with-tan.md) | Next: [All chapters](./) |
## References

- [TRUNCATE() function](https://dev.mysql.com/doc/refman/8.4/en/mathematical-functions.html#function_truncate)

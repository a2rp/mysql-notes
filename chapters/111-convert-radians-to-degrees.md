# Chapter 111 - Convert Radians to Degrees

| Previous: [Chapter 110 - Count Rows and Values with COUNT](./110-count-rows-and-values-with-count.md) | Next: [Chapter 112 - Divide into Integer Quotients with DIV](./112-divide-into-integer-quotients-with-div.md) |

## Core idea

DEGREES() converts an angle from radians to degrees. A full turn is 2π radians or 360 degrees, so π radians equals 180 degrees.

## Syntax

~~~sql
DEGREES(radians)
~~~

## Worked examples

~~~sql
SELECT DEGREES(PI()) AS degrees;
~~~

**Result:** 180

~~~sql
SELECT DEGREES(PI() / 2) AS degrees;
~~~

**Result:** 90

~~~sql
SELECT DEGREES(0) AS degrees;
~~~

**Result:** 0

~~~sql
SELECT DEGREES(ATAN(1)) AS degrees;
~~~

**Result:** 45

~~~sql
SELECT DEGREES(-PI() / 4) AS degrees;
~~~

**Result:** -45

## Applying it to table data

Use a descriptive alias for a calculated column. For grouped calculations, add GROUP BY and use HAVING when filtering an aggregate result.

~~~sql
SELECT category, DEGREES(measurement) AS result
FROM measurements
GROUP BY category;
~~~

## Common mistakes

DEGREES() converts units; it does not calculate an inverse trigonometric function. Trigonometric functions such as SIN() and COS() expect radians, so use RADIANS() to go the other direction.

## Questions with answers

1. **What is the main purpose of this function?** DEGREES() converts an angle from radians to degrees.
2. **What should I check before using it?** DEGREES() converts units; it does not calculate an inverse trigonometric function. Trigonometric functions such as SIN() and COS() expect radians, so use RADIANS() to go the other direction.
3. **How do I use it with rows?** Put a column expression in the function call; for a summary per category, group the rows by that category.

## Exercises with solutions

1. **Evaluate a simple input.**

   ~~~sql
   SELECT DEGREES(2) AS result;
   ~~~

   **Solution:** The query evaluates the function for 2 and labels the result `result`.

2. **Calculate a value for every record.**

   ~~~sql
   SELECT record_id, DEGREES(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** Each selected row receives its own calculated result.

3. **Handle missing or invalid data.** Decide how NULL and any invalid domain values should appear before using the result in a report.

   **Solution:** Keep missing values as NULL unless the business rule defines a fallback. Use CASE to guard domain restrictions.

## Coding challenge with solution

**Challenge:** Show each stored radian angle in both radians and degrees.

~~~sql
SELECT event_id, angle_radians,
       DEGREES(angle_radians) AS angle_degrees
FROM angle_events;
~~~

**Why it works:** The expression calculates the requested value while following the function's unit, domain, grouping, or NULL rules.

| Previous: [Chapter 110 - Count Rows and Values with COUNT](./110-count-rows-and-values-with-count.md) | Next: [Chapter 112 - Divide into Integer Quotients with DIV](./112-divide-into-integer-quotients-with-div.md) |
## References

- [DEGREES() function](https://dev.mysql.com/doc/refman/8.4/en/mathematical-functions.html#function_degrees)

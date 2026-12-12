# Chapter 105 - Calculate Averages with AVG

| Previous: [Chapter 104 - Find an Angle from Coordinates with ATAN2](./104-find-an-angle-from-coordinates-with-atan2.md) | Next: [Chapter 106 - Round Up with CEIL](./106-round-up-with-ceil.md) |

## Core idea

AVG() returns the arithmetic mean of non-NULL values. It is an aggregate that summarizes a result or, with GROUP BY, computes one mean per group.

## Syntax

~~~sql
AVG([DISTINCT] expression)
~~~

## Worked examples

~~~sql
SELECT AVG(score) AS class_average FROM exam_results;
~~~

**Result:** Mean of non-NULL scores

~~~sql
SELECT course_id, AVG(score) AS average_score FROM exam_results GROUP BY course_id;
~~~

**Result:** One mean per course

~~~sql
SELECT AVG(DISTINCT score) AS unique_score_mean FROM exam_results;
~~~

**Result:** Mean of distinct non-NULL scores

~~~sql
SELECT AVG(COALESCE(score, 0)) AS mean_with_missing_as_zero FROM exam_results;
~~~

**Result:** Includes missing scores as zero; use only when intended

~~~sql
SELECT department, ROUND(AVG(salary), 2) AS average_salary FROM employees GROUP BY department;
~~~

**Result:** Mean salary per department rounded for display

## Practical use

A calculated value is most useful when its units and meaning are clear. Use a descriptive alias, validate inputs when the function has a restricted domain, and combine this function with other expressions only when the calculation remains understandable.

~~~sql
SELECT AVG(value) AS calculated_value
FROM measurements
WHERE value IS NOT NULL;
~~~

## Common mistakes

NULL values are skipped, not treated as zero. Use HAVING to filter groups by their average. Keep monetary columns as DECIMAL and choose display rounding deliberately.

## Questions with answers

1. **What does this function return?** AVG() returns the arithmetic mean of non-NULL values.
2. **What unit or input rule should I remember?** NULL values are skipped, not treated as zero. Use HAVING to filter groups by their average. Keep monetary columns as DECIMAL and choose display rounding deliberately.
3. **How can I apply it to every row?** Put a column expression inside the function in a SELECT list, then name the result with `AS`.

## Exercises with solutions

1. **Evaluate the function for a simple value.**

   ~~~sql
   SELECT AVG(2) AS result;
   ~~~

   **Solution:** The query evaluates the function for 2 and labels the result `result`.

2. **Apply it to a table column.**

   ~~~sql
   SELECT record_id, AVG(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** The function is evaluated once for each row returned by the query.

3. **Handle a missing or invalid value thoughtfully.** Check whether the argument is NULL or outside the function's allowed domain before calculating. Do not silently replace missing data with zero unless zero has the correct meaning.

   **Solution:** Use a `CASE` expression for domain validation. Use `COALESCE()` only when a default is a documented part of the rule.

## Coding challenge with solution

**Challenge:** Show each course's mean score and count of submitted scores, only for courses with at least five submissions.

~~~sql
SELECT course_id, AVG(score) AS average_score, COUNT(score) AS submissions
FROM exam_results
GROUP BY course_id
HAVING COUNT(score) >= 5;
~~~

**Why it works:** The query calculates the requested value for each relevant row, gives the result a useful name, and follows the function's input rules.

| Previous: [Chapter 104 - Find an Angle from Coordinates with ATAN2](./104-find-an-angle-from-coordinates-with-atan2.md) | Next: [Chapter 106 - Round Up with CEIL](./106-round-up-with-ceil.md) |
## References

- [AVG() aggregate function](https://dev.mysql.com/doc/refman/8.4/en/aggregate-functions.html#function_avg)

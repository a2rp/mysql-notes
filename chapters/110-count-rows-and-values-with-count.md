# Chapter 110 - Count Rows and Values with COUNT

| Previous: [Chapter 109 - Calculate Cotangent with COT](./109-calculate-cotangent-with-cot.md) | Next: [Chapter 111 - Convert Radians to Degrees](./111-convert-radians-to-degrees.md) |

## Core idea

COUNT() is an aggregate for counting rows or non-NULL values. COUNT(*) counts rows, COUNT(column) skips NULL in that column, and COUNT(DISTINCT column) counts distinct non-NULL values.

## Syntax

~~~sql
COUNT(*) | COUNT(expression) | COUNT(DISTINCT expression)
~~~

## Worked examples

~~~sql
SELECT COUNT(*) AS all_rows FROM registrations;
~~~

**Result:** Number of rows, including rows where some columns are NULL

~~~sql
SELECT COUNT(email) AS known_emails FROM registrations;
~~~

**Result:** Number of non-NULL email values

~~~sql
SELECT COUNT(DISTINCT city) AS unique_cities FROM customers;
~~~

**Result:** Number of distinct non-NULL cities

~~~sql
SELECT department, COUNT(*) AS employees FROM staff GROUP BY department;
~~~

**Result:** One row count per department

~~~sql
SELECT COUNT(*) AS matching_rows FROM orders WHERE status = 'open';
~~~

**Result:** Number of open orders

## Applying it to table data

Use a descriptive alias for a calculated column. For grouped calculations, add GROUP BY and use HAVING when filtering an aggregate result.

~~~sql
SELECT category, COUNT(measurement) AS result
FROM measurements
GROUP BY category;
~~~

## Common mistakes

COUNT(column) does not count NULL. COUNT(*) counts a row regardless of its column values. For grouped results, use GROUP BY; use HAVING to filter groups by their count.

## Questions with answers

1. **What is the main purpose of this function?** COUNT() is an aggregate for counting rows or non-NULL values.
2. **What should I check before using it?** COUNT(column) does not count NULL. COUNT(*) counts a row regardless of its column values. For grouped results, use GROUP BY; use HAVING to filter groups by their count.
3. **How do I use it with rows?** Put a column expression in the function call; for a summary per category, group the rows by that category.

## Exercises with solutions

1. **Evaluate a simple input.**

   ~~~sql
   SELECT COUNT(2) AS result;
   ~~~

   **Solution:** The query evaluates the function for 2 and labels the result `result`.

2. **Calculate a value for every record.**

   ~~~sql
   SELECT record_id, COUNT(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** Each selected row receives its own calculated result.

3. **Handle missing or invalid data.** Decide how NULL and any invalid domain values should appear before using the result in a report.

   **Solution:** Keep missing values as NULL unless the business rule defines a fallback. Use CASE to guard domain restrictions.

## Coding challenge with solution

**Challenge:** Return each department's employee count, counting all employee rows and showing only departments with at least three employees.

~~~sql
SELECT department_id, COUNT(*) AS employee_count
FROM employees
GROUP BY department_id
HAVING COUNT(*) >= 3;
~~~

**Why it works:** The expression calculates the requested value while following the function's unit, domain, grouping, or NULL rules.

| Previous: [Chapter 109 - Calculate Cotangent with COT](./109-calculate-cotangent-with-cot.md) | Next: [Chapter 111 - Convert Radians to Degrees](./111-convert-radians-to-degrees.md) |
## References

- [COUNT() aggregate function](https://dev.mysql.com/doc/refman/8.4/en/aggregate-functions.html#function_count)

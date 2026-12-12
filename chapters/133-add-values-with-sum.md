# Chapter 133 - Add Values with SUM

| Previous: [Chapter 132 - Find Square Roots with SQRT](./132-find-square-roots-with-sqrt.md) | Next: [Chapter 134 - Calculate Tangent with TAN](./134-calculate-tangent-with-tan.md) |

## Core idea

SUM(expression) adds non-NULL values across rows. With GROUP BY, it produces a separate total for each category. When no non-NULL rows match, SUM() returns NULL.

## Syntax

~~~sql
SUM([DISTINCT] expression)
~~~

## Worked examples

~~~sql
SELECT SUM(amount) AS revenue FROM payments;
~~~

**Result:** Sum of all non-NULL payment amounts

~~~sql
SELECT customer_id, SUM(amount) AS customer_total FROM payments GROUP BY customer_id;
~~~

**Result:** One total per customer

~~~sql
SELECT SUM(DISTINCT amount) AS unique_amount_total FROM payments;
~~~

**Result:** Adds each distinct non-NULL amount once; use only when duplicates should be ignored

~~~sql
SELECT SUM(amount) AS month_total FROM payments WHERE paid_at >= '2026-01-01' AND paid_at < '2026-02-01';
~~~

**Result:** Total for the selected date range

~~~sql
SELECT COALESCE(SUM(amount), 0) AS revenue_or_zero FROM payments WHERE status = 'settled';
~~~

**Result:** Displays zero if there are no non-NULL matching amounts

## Applying it to table data

Use an alias that explains the unit or meaning of a calculated result. This makes a query easier to review and its output easier to understand.

~~~sql
SELECT record_id, SUM(measurement) AS calculated_value
FROM measurements;
~~~

## Common mistakes

NULL values are ignored. An empty matching set produces NULL, not zero; use COALESCE(SUM(...), 0) only when zero is the desired reporting convention. Store currency as DECIMAL, not FLOAT.

## Questions with answers

1. **What does this function do?** SUM(expression) adds non-NULL values across rows.
2. **What input detail matters most?** NULL values are ignored. An empty matching set produces NULL, not zero; use COALESCE(SUM(...), 0) only when zero is the desired reporting convention. Store currency as DECIMAL, not FLOAT.
3. **How can the result be used in a query?** Put a number or column expression inside the function and select it with a descriptive alias.

## Exercises with solutions

1. **Evaluate one value.**

   ~~~sql
   SELECT SUM(2) AS result;
   ~~~

   **Solution:** The function is evaluated for 2 and the output column is named `result`.

2. **Apply the function to stored values.**

   ~~~sql
   SELECT record_id, SUM(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** The query returns one calculated output for each row.

3. **Choose appropriate handling for a boundary or NULL case.**

   **Solution:** Apply the input rule described above. Keep NULL as NULL unless the data rules explicitly define a fallback.

## Coding challenge with solution

**Challenge:** For each customer, total settled payment amounts and return only customers whose total exceeds 1,000.

~~~sql
SELECT customer_id, SUM(amount) AS settled_total
FROM payments
WHERE status = 'settled'
GROUP BY customer_id
HAVING SUM(amount) > 1000;
~~~

**Why it works:** It expresses the requested calculation directly and names the result so the output is easy to interpret.

| Previous: [Chapter 132 - Find Square Roots with SQRT](./132-find-square-roots-with-sqrt.md) | Next: [Chapter 134 - Calculate Tangent with TAN](./134-calculate-tangent-with-tan.md) |
## References

- [SUM() aggregate function](https://dev.mysql.com/doc/refman/8.4/en/aggregate-functions.html#function_sum)

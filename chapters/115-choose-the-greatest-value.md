# Chapter 115 - Choose the Greatest Value with GREATEST

| Previous: [Chapter 114 - Round Down with FLOOR](./114-round-down-with-floor.md) | Next: [Chapter 116 - Choose the Least Value with LEAST](./116-choose-the-least-value.md) |

## Core idea

GREATEST() compares two or more scalar expressions and returns the largest. It is useful for row-by-row comparisons, such as choosing a guaranteed minimum fee or the higher of two measurements.

## Syntax

~~~sql
GREATEST(value1, value2, ...)
~~~

## Worked examples

~~~sql
SELECT GREATEST(4, 9, 2) AS largest;
~~~

**Result:** 9

~~~sql
SELECT GREATEST(-3, -8, -1) AS largest;
~~~

**Result:** -1

~~~sql
SELECT GREATEST(price, minimum_price) AS billable_price FROM items;
~~~

**Result:** The larger value for each row

~~~sql
SELECT GREATEST(2.5, 2.50, 2.75) AS largest;
~~~

**Result:** 2.75

~~~sql
SELECT GREATEST(1, NULL, 3) AS largest;
~~~

**Result:** NULL; a NULL argument makes this comparison NULL

## Applying it to table data

Use a descriptive alias for a calculated column. For grouped calculations, add GROUP BY and use HAVING when filtering an aggregate result.

~~~sql
SELECT category, GREATEST(measurement) AS result
FROM measurements
GROUP BY category;
~~~

## Common mistakes

GREATEST() is a scalar function, so it compares values within one row; it does not find the maximum across rows. Use MAX(column) for that. In MySQL, any NULL argument causes GREATEST() to return NULL; handle missing values explicitly if needed.

## Questions with answers

1. **What is the main purpose of this function?** GREATEST() compares two or more scalar expressions and returns the largest.
2. **What should I check before using it?** GREATEST() is a scalar function, so it compares values within one row; it does not find the maximum across rows. Use MAX(column) for that. In MySQL, any NULL argument causes GREATEST() to return NULL; handle missing values explicitly if needed.
3. **How do I use it with rows?** Put a column expression in the function call; for a summary per category, group the rows by that category.

## Exercises with solutions

1. **Evaluate a simple input.**

   ~~~sql
   SELECT GREATEST(2) AS result;
   ~~~

   **Solution:** The query evaluates the function for 2 and labels the result `result`.

2. **Calculate a value for every record.**

   ~~~sql
   SELECT record_id, GREATEST(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** Each selected row receives its own calculated result.

3. **Handle missing or invalid data.** Decide how NULL and any invalid domain values should appear before using the result in a report.

   **Solution:** Keep missing values as NULL unless the business rule defines a fallback. Use CASE to guard domain restrictions.

## Coding challenge with solution

**Challenge:** Apply a minimum delivery fee of 5 while preserving any larger calculated fee.

~~~sql
SELECT order_id,
       GREATEST(calculated_fee, 5) AS final_fee
FROM delivery_quotes;
~~~

**Why it works:** The expression calculates the requested value while following the function's unit, domain, grouping, or NULL rules.

| Previous: [Chapter 114 - Round Down with FLOOR](./114-round-down-with-floor.md) | Next: [Chapter 116 - Choose the Least Value with LEAST](./116-choose-the-least-value.md) |
## References

- [GREATEST() function](https://dev.mysql.com/doc/refman/8.4/en/comparison-operators.html#function_greatest)

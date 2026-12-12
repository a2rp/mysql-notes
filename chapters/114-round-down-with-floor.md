# Chapter 114 - Round Down with FLOOR

| Previous: [Chapter 113 - Calculate Exponents with EXP](./113-calculate-exponents-with-exp.md) | Next: [Chapter 115 - Choose the Greatest Value with GREATEST](./115-choose-the-greatest-value.md) |

## Core idea

FLOOR() returns the largest integer that is less than or equal to the input. It rounds toward negative infinity.

## Syntax

~~~sql
FLOOR(number)
~~~

## Worked examples

~~~sql
SELECT FLOOR(4.99) AS result;
~~~

**Result:** 4

~~~sql
SELECT FLOOR(4.00) AS result;
~~~

**Result:** 4

~~~sql
SELECT FLOOR(-4.01) AS result;
~~~

**Result:** -5

~~~sql
SELECT FLOOR(-4.00) AS result;
~~~

**Result:** -4

~~~sql
SELECT FLOOR(price / 10) AS full_tens FROM products;
~~~

**Result:** Whole groups of ten in each price

## Applying it to table data

Use a descriptive alias for a calculated column. For grouped calculations, add GROUP BY and use HAVING when filtering an aggregate result.

~~~sql
SELECT category, FLOOR(measurement) AS result
FROM measurements
GROUP BY category;
~~~

## Common mistakes

For negative values, FLOOR(-4.01) is -5. That differs from truncating toward zero, which would give -4. If the value represents money, do not use FLOOR() unless rounding down is specifically intended.

## Questions with answers

1. **What is the main purpose of this function?** FLOOR() returns the largest integer that is less than or equal to the input.
2. **What should I check before using it?** For negative values, FLOOR(-4.01) is -5. That differs from truncating toward zero, which would give -4. If the value represents money, do not use FLOOR() unless rounding down is specifically intended.
3. **How do I use it with rows?** Put a column expression in the function call; for a summary per category, group the rows by that category.

## Exercises with solutions

1. **Evaluate a simple input.**

   ~~~sql
   SELECT FLOOR(2) AS result;
   ~~~

   **Solution:** The query evaluates the function for 2 and labels the result `result`.

2. **Calculate a value for every record.**

   ~~~sql
   SELECT record_id, FLOOR(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** Each selected row receives its own calculated result.

3. **Handle missing or invalid data.** Decide how NULL and any invalid domain values should appear before using the result in a report.

   **Solution:** Keep missing values as NULL unless the business rule defines a fallback. Use CASE to guard domain restrictions.

## Coding challenge with solution

**Challenge:** Count complete 8-unit boxes in each shipment, discarding any partial box.

~~~sql
SELECT shipment_id, quantity,
       FLOOR(quantity / 8.0) AS complete_boxes
FROM shipments;
~~~

**Why it works:** The expression calculates the requested value while following the function's unit, domain, grouping, or NULL rules.

| Previous: [Chapter 113 - Calculate Exponents with EXP](./113-calculate-exponents-with-exp.md) | Next: [Chapter 115 - Choose the Greatest Value with GREATEST](./115-choose-the-greatest-value.md) |
## References

- [FLOOR() function](https://dev.mysql.com/doc/refman/8.4/en/mathematical-functions.html#function_floor)

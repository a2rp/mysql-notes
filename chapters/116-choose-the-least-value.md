# Chapter 116 - Choose the Least Value with LEAST

| Previous: [Chapter 115 - Choose the Greatest Value with GREATEST](./115-choose-the-greatest-value.md) | Next: [Chapter 117 - Calculate Natural Logarithms with LN](./117-calculate-natural-logarithms-with-ln.md) |

## Core idea

LEAST() compares two or more scalar expressions and returns the smallest. It is handy for applying a cap, such as limiting a discount to the remaining balance.

## Syntax

~~~sql
LEAST(value1, value2, ...)
~~~

## Worked examples

~~~sql
SELECT LEAST(4, 9, 2) AS smallest;
~~~

**Result:** 2

~~~sql
SELECT LEAST(-3, -8, -1) AS smallest;
~~~

**Result:** -8

~~~sql
SELECT LEAST(discount, item_price) AS safe_discount FROM items;
~~~

**Result:** The smaller value for each row

~~~sql
SELECT LEAST(2.5, 2.50, 2.75) AS smallest;
~~~

**Result:** 2.5

~~~sql
SELECT LEAST(1, NULL, 3) AS smallest;
~~~

**Result:** NULL; a NULL argument makes this comparison NULL

## Applying it to table data

Use a descriptive alias for a calculated column. For grouped calculations, add GROUP BY and use HAVING when filtering an aggregate result.

~~~sql
SELECT category, LEAST(measurement) AS result
FROM measurements
GROUP BY category;
~~~

## Common mistakes

LEAST() compares arguments within each row; MIN(column) finds the lowest value across rows. A NULL argument makes LEAST() return NULL in MySQL. Use COALESCE() only if a specific fallback is appropriate.

## Questions with answers

1. **What is the main purpose of this function?** LEAST() compares two or more scalar expressions and returns the smallest.
2. **What should I check before using it?** LEAST() compares arguments within each row; MIN(column) finds the lowest value across rows. A NULL argument makes LEAST() return NULL in MySQL. Use COALESCE() only if a specific fallback is appropriate.
3. **How do I use it with rows?** Put a column expression in the function call; for a summary per category, group the rows by that category.

## Exercises with solutions

1. **Evaluate a simple input.**

   ~~~sql
   SELECT LEAST(2) AS result;
   ~~~

   **Solution:** The query evaluates the function for 2 and labels the result `result`.

2. **Calculate a value for every record.**

   ~~~sql
   SELECT record_id, LEAST(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** Each selected row receives its own calculated result.

3. **Handle missing or invalid data.** Decide how NULL and any invalid domain values should appear before using the result in a report.

   **Solution:** Keep missing values as NULL unless the business rule defines a fallback. Use CASE to guard domain restrictions.

## Coding challenge with solution

**Challenge:** Cap every requested discount at the item's price so a discount cannot exceed that price.

~~~sql
SELECT item_id, item_price, requested_discount,
       LEAST(requested_discount, item_price) AS allowed_discount
FROM discount_requests;
~~~

**Why it works:** The expression calculates the requested value while following the function's unit, domain, grouping, or NULL rules.

| Previous: [Chapter 115 - Choose the Greatest Value with GREATEST](./115-choose-the-greatest-value.md) | Next: [Chapter 117 - Calculate Natural Logarithms with LN](./117-calculate-natural-logarithms-with-ln.md) |
## References

- [LEAST() function](https://dev.mysql.com/doc/refman/8.4/en/comparison-operators.html#function_least)

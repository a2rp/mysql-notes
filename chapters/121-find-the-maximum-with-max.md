# Chapter 121 - Find the Maximum with MAX

| Previous: [Chapter 120 - Calculate Base-Two Logarithms](./120-calculate-base-two-logarithms.md) | Next: [Chapter 122 - Find the Minimum with MIN](./122-find-the-minimum-with-min.md) |

## Core idea

MAX(expression) is an aggregate that returns the greatest non-NULL value from the selected rows. With GROUP BY, it returns one maximum per group.

## Syntax

~~~sql
MAX(expression)
~~~

## Worked examples

~~~sql
SELECT MAX(price) AS highest_price FROM products;
~~~

**Result:** Largest non-NULL product price

~~~sql
SELECT department_id, MAX(salary) AS top_salary FROM employees GROUP BY department_id;
~~~

**Result:** Highest salary in each department

~~~sql
SELECT MAX(DISTINCT score) AS highest_score FROM exams;
~~~

**Result:** Largest distinct non-NULL score; DISTINCT is generally unnecessary for MAX

~~~sql
SELECT MAX(created_at) AS latest_order FROM orders;
~~~

**Result:** Latest non-NULL timestamp

~~~sql
SELECT MAX(price) AS highest_price FROM products WHERE category = 'book';
~~~

**Result:** Highest matching book price, or NULL if no values match

## Applying it to table data

Give calculated columns clear aliases. If the function is an aggregate, pair it with GROUP BY to summarize categories and use HAVING to filter the resulting groups.

~~~sql
SELECT MAX(value) AS calculated_value
FROM measurements;
~~~

## Common mistakes

MAX() summarizes across rows. GREATEST() compares several values within one row. NULL values are ignored; if there are no non-NULL values, the result is NULL. Use HAVING to filter grouped maxima.

## Questions with answers

1. **What does this function calculate?** MAX(expression) is an aggregate that returns the greatest non-NULL value from the selected rows.
2. **How does it treat missing or invalid input?** MAX() summarizes across rows. GREATEST() compares several values within one row. NULL values are ignored; if there are no non-NULL values, the result is NULL. Use HAVING to filter grouped maxima.
3. **How can I use it on a table?** Put a column or expression inside the function call and give the result a descriptive alias.

## Exercises with solutions

1. **Evaluate a simple example.**

   ~~~sql
   SELECT MAX(2) AS result;
   ~~~

   **Solution:** The query evaluates the function for the given value and labels the output `result`.

2. **Apply the function to every row.**

   ~~~sql
   SELECT record_id, MAX(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** Each matching row receives its own calculated value.

3. **Explain a boundary case.** Use the examples above to identify what happens for a missing value, empty result, or special input.

   **Solution:** Follow the function-specific rule in the common mistakes section; do not assume NULL means zero.

## Coding challenge with solution

**Challenge:** For each store, report the highest sale and only keep stores whose maximum is at least 500.

~~~sql
SELECT store_id, MAX(amount) AS largest_sale
FROM sales
GROUP BY store_id
HAVING MAX(amount) >= 500;
~~~

**Why it works:** The query uses the function at the right scope, labels the result clearly, and observes its input and NULL behavior.

| Previous: [Chapter 120 - Calculate Base-Two Logarithms](./120-calculate-base-two-logarithms.md) | Next: [Chapter 122 - Find the Minimum with MIN](./122-find-the-minimum-with-min.md) |
## References

- [MAX() aggregate function](https://dev.mysql.com/doc/refman/8.4/en/aggregate-functions.html#function_max)

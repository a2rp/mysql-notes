# Chapter 122 - Find the Minimum with MIN

| Previous: [Chapter 121 - Find the Maximum with MAX](./121-find-the-maximum-with-max.md) | Next: [Chapter 123 - Find Remainders with MOD](./123-find-remainders-with-mod.md) |

## Core idea

MIN(expression) is an aggregate that returns the smallest non-NULL value from the selected rows. With GROUP BY, it reports one minimum per category.

## Syntax

~~~sql
MIN(expression)
~~~

## Worked examples

~~~sql
SELECT MIN(price) AS lowest_price FROM products;
~~~

**Result:** Smallest non-NULL product price

~~~sql
SELECT category, MIN(price) AS entry_price FROM products GROUP BY category;
~~~

**Result:** Lowest price in each category

~~~sql
SELECT MIN(DISTINCT score) AS lowest_score FROM exams;
~~~

**Result:** Smallest distinct non-NULL score; DISTINCT is generally unnecessary

~~~sql
SELECT MIN(event_time) AS first_event FROM logs;
~~~

**Result:** Earliest non-NULL event time

~~~sql
SELECT MIN(price) AS lowest_price FROM products WHERE stock > 0;
~~~

**Result:** Lowest price among in-stock products, or NULL if none match

## Applying it to table data

Give calculated columns clear aliases. If the function is an aggregate, pair it with GROUP BY to summarize categories and use HAVING to filter the resulting groups.

~~~sql
SELECT MIN(value) AS calculated_value
FROM measurements;
~~~

## Common mistakes

MIN() summarizes down rows. LEAST() compares multiple expressions within one row. NULL values are ignored. When no non-NULL value matches, the result is NULL.

## Questions with answers

1. **What does this function calculate?** MIN(expression) is an aggregate that returns the smallest non-NULL value from the selected rows.
2. **How does it treat missing or invalid input?** MIN() summarizes down rows. LEAST() compares multiple expressions within one row. NULL values are ignored. When no non-NULL value matches, the result is NULL.
3. **How can I use it on a table?** Put a column or expression inside the function call and give the result a descriptive alias.

## Exercises with solutions

1. **Evaluate a simple example.**

   ~~~sql
   SELECT MIN(2) AS result;
   ~~~

   **Solution:** The query evaluates the function for the given value and labels the output `result`.

2. **Apply the function to every row.**

   ~~~sql
   SELECT record_id, MIN(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** Each matching row receives its own calculated value.

3. **Explain a boundary case.** Use the examples above to identify what happens for a missing value, empty result, or special input.

   **Solution:** Follow the function-specific rule in the common mistakes section; do not assume NULL means zero.

## Coding challenge with solution

**Challenge:** Find the cheapest in-stock product in each category and retain categories with a minimum price under 20.

~~~sql
SELECT category_id, MIN(price) AS lowest_in_stock_price
FROM products
WHERE stock > 0
GROUP BY category_id
HAVING MIN(price) < 20;
~~~

**Why it works:** The query uses the function at the right scope, labels the result clearly, and observes its input and NULL behavior.

| Previous: [Chapter 121 - Find the Maximum with MAX](./121-find-the-maximum-with-max.md) | Next: [Chapter 123 - Find Remainders with MOD](./123-find-remainders-with-mod.md) |
## References

- [MIN() aggregate function](https://dev.mysql.com/doc/refman/8.4/en/aggregate-functions.html#function_min)

# Chapter 163 - Extract a Month Number with MONTH

| Previous: [Chapter 162 - Extract Minutes with MINUTE](./162-extract-minute-with-minute.md) | Next: [Chapter 164 - Get a Month Name with MONTHNAME](./164-get-month-name-with-monthname.md) |

## Core idea

MONTH(date) returns the month number from 1 through 12. It is useful for calendar grouping and comparisons.

## Syntax

~~~sql
MONTH(date)
~~~

## Worked examples

~~~sql
SELECT MONTH('2026-01-15') AS month_number;
~~~

**Result:** 1

~~~sql
SELECT MONTH('2026-12-31') AS month_number;
~~~

**Result:** 12

~~~sql
SELECT MONTH(CURRENT_DATE) AS current_month;
~~~

**Result:** Current month number

~~~sql
SELECT MONTH(order_date) AS month_number, COUNT(*) AS orders FROM orders GROUP BY MONTH(order_date);
~~~

**Result:** Counts by month number across all years

~~~sql
SELECT MONTH(NULL) AS month_number;
~~~

**Result:** NULL

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

Grouping only by MONTH() combines the same month across all years. For year-and-month reporting, include the year too or use EXTRACT(YEAR_MONTH FROM date).

## Questions with answers

1. **What does this function return?** MONTH(date) returns the month number from 1 through 12.
2. **What calendar, clock, or output detail matters?** Grouping only by MONTH() combines the same month across all years. For year-and-month reporting, include the year too or use EXTRACT(YEAR_MONTH FROM date).
3. **How does it handle a missing argument?** A NULL temporal input generally produces NULL; keep that distinct from zero or an incomplete date.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT MONTH('2026-01-15') AS month_number;
   ~~~

   **Solution:** 1.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT MONTH('2026-12-31') AS month_number;
   ~~~

   **Solution:** 12.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** Grouping only by MONTH() combines the same month across all years. For year-and-month reporting, include the year too or use EXTRACT(YEAR_MONTH FROM date). Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Count orders by calendar year and month without combining January from different years.

~~~sql
SELECT YEAR(order_date) AS order_year,
       MONTH(order_date) AS order_month,
       COUNT(*) AS order_count
FROM orders
GROUP BY YEAR(order_date), MONTH(order_date)
ORDER BY order_year, order_month;
~~~

**Why it works:** The query applies the temporal function to the right input and makes the returned component or timestamp clear.

| Previous: [Chapter 162 - Extract Minutes with MINUTE](./162-extract-minute-with-minute.md) | Next: [Chapter 164 - Get a Month Name with MONTHNAME](./164-get-month-name-with-monthname.md) |
## References

- [MONTH() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_month)

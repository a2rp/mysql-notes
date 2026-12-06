# Chapter 163 - Extract a Month Number with MONTH

| Previous: [Chapter 162 - Extract Minutes with MINUTE](./162-extract-minute-with-minute.md) | Next: [Chapter 163 - Extract a Month Number with MONTH](./163-extract-month-number-with-month.md) |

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

## Using it with stored values

Apply the function to a temporal column to calculate a result for each row. Use aliases that distinguish numeric parts, display strings, dates, and times.

~~~sql
SELECT record_id, MONTH(date_value) AS calculated_value
FROM date_records;
~~~

## Common mistakes

Grouping only by MONTH() combines the same month across all years. For year-and-month reporting, include the year too or use EXTRACT(YEAR_MONTH FROM date).

## Questions with answers

1. **What does this function return?** MONTH(date) returns the month number from 1 through 12.
2. **What calendar, clock, or output detail matters?** Grouping only by MONTH() combines the same month across all years. For year-and-month reporting, include the year too or use EXTRACT(YEAR_MONTH FROM date).
3. **How does it handle a missing argument?** A NULL temporal input generally produces NULL; keep that distinct from zero or an incomplete date.

## Exercises with solutions

1. **Try a literal value.**

   ~~~sql
   SELECT MONTH('2026-05-15') AS result;
   ~~~

   **Solution:** The output column `result` contains the function's calculated value.

2. **Apply it to a table.**

   ~~~sql
   SELECT record_id, MONTH(date_value) AS result
   FROM date_records;
   ~~~

   **Solution:** Each row's value is calculated independently.

3. **Explain one boundary case.**

   **Solution:** Apply the valid range, locale, precision, time-zone, or alias rule stated above; do not assume date and time functions all interpret values identically.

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
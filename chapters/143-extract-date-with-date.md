# Chapter 143 - Extract a Date with DATE

| Previous: [Chapter 142 - Get the Current Time with CURTIME](./142-get-current-time-with-curtime.md) | Next: [Chapter 143 - Extract a Date with DATE](./143-extract-date-with-date.md) |

## Core idea

DATE(expression) extracts the calendar date from a DATE or DATETIME expression and drops the time portion. It returns NULL when its argument is NULL.

## Syntax

~~~sql
DATE(date_or_datetime_expression)
~~~

## Worked examples

~~~sql
SELECT DATE('2026-05-12 18:45:30') AS event_date;
~~~

**Result:** 2026-05-12

~~~sql
SELECT DATE('2026-05-12') AS event_date;
~~~

**Result:** 2026-05-12

~~~sql
SELECT DATE(NULL) AS event_date;
~~~

**Result:** NULL

~~~sql
SELECT DATE(created_at) AS created_day, COUNT(*) AS records FROM logs GROUP BY DATE(created_at);
~~~

**Result:** Counts records by calendar date

~~~sql
SELECT * FROM bookings WHERE DATE(starts_at) = '2026-05-12';
~~~

**Result:** Bookings that start on the selected date

## Applying it to table data

Use an alias that makes the returned date or time value clear. When filtering large tables, prefer ranges on the original indexed date/time column where possible.

~~~sql
SELECT record_id, DATE(date_value) AS calculated_value
FROM date_records;
~~~

## Common mistakes

Extracting DATE() is convenient but wrapping an indexed datetime column in a function can prevent an efficient range lookup. For large tables, prefer a half-open range: starts_at >= date and starts_at < next date.

## Questions with answers

1. **What does this function return?** DATE(expression) extracts the calendar date from a DATE or DATETIME expression and drops the time portion.
2. **What unit, argument order, or time-zone detail should I remember?** Extracting DATE() is convenient but wrapping an indexed datetime column in a function can prevent an efficient range lookup. For large tables, prefer a half-open range: starts_at >= date and starts_at < next date.
3. **What happens to NULL input?** Date and time functions generally return NULL when a required argument is NULL; check the examples for the specific signature.

## Exercises with solutions

1. **Run a basic example.**

   ~~~sql
   SELECT DATE('2026-06-15') AS result;
   ~~~

   **Solution:** The query evaluates the function and labels its output `result`.

2. **Apply it to a table column.**

   ~~~sql
   SELECT record_id, DATE(date_value) AS result
   FROM date_records;
   ~~~

   **Solution:** It returns a calculated value for each row in the result set.

3. **Choose a safe rule for missing dates or boundary cases.**

   **Solution:** Keep NULL values visible unless the application defines a fallback. Use CASE to handle special cases and verify whether the calculation uses calendar units or elapsed time.

## Coding challenge with solution

**Challenge:** Count sign-ins per calendar day for one date range, grouping timestamps by their date.

~~~sql
SELECT DATE(signed_in_at) AS sign_in_day, COUNT(*) AS sign_in_count
FROM sign_ins
WHERE signed_in_at >= '2026-05-01'
  AND signed_in_at < '2026-06-01'
GROUP BY DATE(signed_in_at)
ORDER BY sign_in_day;
~~~

**Why it works:** The query names the result clearly and uses the correct date/time units, boundaries, and NULL behavior.

| Previous: [Chapter 142 - Get the Current Time with CURTIME](./142-get-current-time-with-curtime.md) | Next: [Chapter 144 - Calculate Day Differences with DATEDIFF](./144-calculate-day-differences-with-datediff.md) |
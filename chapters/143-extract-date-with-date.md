# Chapter 143 - Extract a Date with DATE

| Previous: [Chapter 142 - Get the Current Time with CURTIME](./142-get-current-time-with-curtime.md) | Next: [Chapter 144 - Calculate Day Differences with DATEDIFF](./144-calculate-day-differences-with-datediff.md) |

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

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

Extracting DATE() is convenient but wrapping an indexed datetime column in a function can prevent an efficient range lookup. For large tables, prefer a half-open range: starts_at >= date and starts_at < next date.

## Questions with answers

1. **What does this function return?** DATE(expression) extracts the calendar date from a DATE or DATETIME expression and drops the time portion.
2. **What unit, argument order, or time-zone detail should I remember?** Extracting DATE() is convenient but wrapping an indexed datetime column in a function can prevent an efficient range lookup. For large tables, prefer a half-open range: starts_at >= date and starts_at < next date.
3. **What happens to NULL input?** Date and time functions generally return NULL when a required argument is NULL; check the examples for the specific signature.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT DATE('2026-05-12 18:45:30') AS event_date;
   ~~~

   **Solution:** 2026-05-12.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT DATE('2026-05-12') AS event_date;
   ~~~

   **Solution:** 2026-05-12.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** Extracting DATE() is convenient but wrapping an indexed datetime column in a function can prevent an efficient range lookup. For large tables, prefer a half-open range: starts_at >= date and starts_at < next date. Keep NULL and invalid values distinct from valid zero values.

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
## References

- [DATE() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_date)

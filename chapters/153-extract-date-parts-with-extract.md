# Chapter 153 - Extract Date Parts with EXTRACT

| Previous: [Chapter 152 - Get the Day of the Year](./152-get-day-of-year-with-dayofyear.md) | Next: [Chapter 154 - Convert Day Numbers with FROM_DAYS](./154-convert-day-number-to-date-with-from-days.md) |

## Core idea

EXTRACT(unit FROM date) returns a chosen component of a date or time. It supports simple parts such as YEAR and MONTH and combinations such as YEAR_MONTH.

## Syntax

~~~sql
EXTRACT(unit FROM date_or_time)
~~~

## Worked examples

~~~sql
SELECT EXTRACT(YEAR FROM '2026-11-24') AS year_number;
~~~

**Result:** 2026

~~~sql
SELECT EXTRACT(MONTH FROM '2026-11-24') AS month_number;
~~~

**Result:** 11

~~~sql
SELECT EXTRACT(DAY FROM '2026-11-24') AS day_number;
~~~

**Result:** 24

~~~sql
SELECT EXTRACT(HOUR_MINUTE FROM '15:42:09') AS hour_minute;
~~~

**Result:** 1542

~~~sql
SELECT EXTRACT(YEAR_MONTH FROM '2026-11-24') AS year_month;
~~~

**Result:** 202611

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

The unit is SQL syntax, not a quoted string. EXTRACT() is a general alternative to YEAR(), MONTH(), HOUR(), and related functions. Use the returned numeric parts for grouping and comparisons; use DATE_FORMAT() for display labels.

## Questions with answers

1. **What does this function do?** EXTRACT(unit FROM date) returns a chosen component of a date or time.
2. **Which input detail should I check?** The unit is SQL syntax, not a quoted string. EXTRACT() is a general alternative to YEAR(), MONTH(), HOUR(), and related functions. Use the returned numeric parts for grouping and comparisons; use DATE_FORMAT() for display labels.
3. **What happens for NULL input?** A required NULL argument normally gives a NULL result; keep that distinct from a genuine zero date or time.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT EXTRACT(YEAR FROM '2026-11-24') AS year_number;
   ~~~

   **Solution:** 2026.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT EXTRACT(MONTH FROM '2026-11-24') AS month_number;
   ~~~

   **Solution:** 11.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** The unit is SQL syntax, not a quoted string. EXTRACT() is a general alternative to YEAR(), MONTH(), HOUR(), and related functions. Use the returned numeric parts for grouping and comparisons; use DATE_FORMAT() for display labels. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Group support tickets by year and month and count each month's tickets.

~~~sql
SELECT EXTRACT(YEAR_MONTH FROM created_at) AS year_month,
       COUNT(*) AS ticket_count
FROM support_tickets
GROUP BY year_month
ORDER BY year_month;
~~~

**Why it works:** The query applies the function to the correct value, communicates the output with a clear alias, and respects calendar or clock semantics.

| Previous: [Chapter 152 - Get the Day of the Year](./152-get-day-of-year-with-dayofyear.md) | Next: [Chapter 154 - Convert Day Numbers with FROM_DAYS](./154-convert-day-number-to-date-with-from-days.md) |
## References

- [EXTRACT() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_extract)

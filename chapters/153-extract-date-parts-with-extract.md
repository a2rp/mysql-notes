# Chapter 153 - Extract Date Parts with EXTRACT

| Previous: [Chapter 152 - Get the Day of the Year](./152-get-day-of-year-with-dayofyear.md) | Next: [Chapter 153 - Extract Date Parts with EXTRACT](./153-extract-date-parts-with-extract.md) |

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

## Using it with stored values

A date or time function can be applied to a literal or a column. Name computed outputs by their purpose so a report is readable.

~~~sql
SELECT record_id, EXTRACT(date_value) AS computed_value
FROM date_records;
~~~

## Common mistakes

The unit is SQL syntax, not a quoted string. EXTRACT() is a general alternative to YEAR(), MONTH(), HOUR(), and related functions. Use the returned numeric parts for grouping and comparisons; use DATE_FORMAT() for display labels.

## Questions with answers

1. **What does this function do?** EXTRACT(unit FROM date) returns a chosen component of a date or time.
2. **Which input detail should I check?** The unit is SQL syntax, not a quoted string. EXTRACT() is a general alternative to YEAR(), MONTH(), HOUR(), and related functions. Use the returned numeric parts for grouping and comparisons; use DATE_FORMAT() for display labels.
3. **What happens for NULL input?** A required NULL argument normally gives a NULL result; keep that distinct from a genuine zero date or time.

## Exercises with solutions

1. **Try the function on one literal.**

   ~~~sql
   SELECT EXTRACT('2026-05-20') AS result;
   ~~~

   **Solution:** The query returns the computed value in a column named `result`.

2. **Apply it to a column.**

   ~~~sql
   SELECT record_id, EXTRACT(date_value) AS result
   FROM date_records;
   ~~~

   **Solution:** Each row gets an output calculated from its own stored value.

3. **Use the function safely around boundaries or missing data.**

   **Solution:** Preserve NULLs unless a fallback is intentional, and use complete valid date/time values for calculations that require them.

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
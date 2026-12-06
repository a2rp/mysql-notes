# Chapter 140 - Get the Current Time with CURRENT_TIME

| Previous: [Chapter 139 - Use CURRENT_DATE as a Date Alias](./139-use-current-date-alias.md) | Next: [Chapter 140 - Get the Current Time with CURRENT_TIME](./140-get-current-time-with-current-time.md) |

## Core idea

CURRENT_TIME and CURRENT_TIME() are synonyms for CURTIME(). They return the current session time, optionally with a requested fractional-second precision.

## Syntax

~~~sql
CURRENT_TIME | CURRENT_TIME(fractional_seconds_precision)
~~~

## Worked examples

~~~sql
SELECT CURRENT_TIME AS time_now;
~~~

**Result:** Current time in the session time zone

~~~sql
SELECT CURRENT_TIME() AS time_now;
~~~

**Result:** Same value as CURRENT_TIME

~~~sql
SELECT CURRENT_TIME(3) AS time_with_milliseconds;
~~~

**Result:** Current time with three fractional-second digits

~~~sql
SELECT CURRENT_TIME(6) AS time_with_microseconds;
~~~

**Result:** Current time with up to six fractional-second digits

~~~sql
SELECT CURRENT_TIME + 0 AS numeric_time;
~~~

**Result:** Numeric time representation such as 153045

## Applying it to table data

Use an alias that makes the returned date or time value clear. When filtering large tables, prefer ranges on the original indexed date/time column where possible.

~~~sql
SELECT record_id, CURRENT_TIME | CURRENT_TIME(date_value) AS calculated_value
FROM date_records;
~~~

## Common mistakes

CURRENT_TIME is the same function family as CURTIME(). Use precision from 0 through 6 when fractional seconds are needed. It returns a TIME, not a date; use CURRENT_TIMESTAMP for both.

## Questions with answers

1. **What does this function return?** CURRENT_TIME and CURRENT_TIME() are synonyms for CURTIME().
2. **What unit, argument order, or time-zone detail should I remember?** CURRENT_TIME is the same function family as CURTIME(). Use precision from 0 through 6 when fractional seconds are needed. It returns a TIME, not a date; use CURRENT_TIMESTAMP for both.
3. **What happens to NULL input?** Date and time functions generally return NULL when a required argument is NULL; check the examples for the specific signature.

## Exercises with solutions

1. **Run a basic example.**

   ~~~sql
   SELECT CURRENT_TIME | CURRENT_TIME('2026-06-15') AS result;
   ~~~

   **Solution:** The query evaluates the function and labels its output `result`.

2. **Apply it to a table column.**

   ~~~sql
   SELECT record_id, CURRENT_TIME | CURRENT_TIME(date_value) AS result
   FROM date_records;
   ~~~

   **Solution:** It returns a calculated value for each row in the result set.

3. **Choose a safe rule for missing dates or boundary cases.**

   **Solution:** Keep NULL values visible unless the application defines a fallback. Use CASE to handle special cases and verify whether the calculation uses calendar units or elapsed time.

## Coding challenge with solution

**Challenge:** Create a query that returns the current time and whether it is before noon.

~~~sql
SELECT CURRENT_TIME AS time_now,
       CASE WHEN CURRENT_TIME < '12:00:00' THEN 'morning' ELSE 'afternoon or later' END AS day_part;
~~~

**Why it works:** The query names the result clearly and uses the correct date/time units, boundaries, and NULL behavior.

| Previous: [Chapter 139 - Use CURRENT_DATE as a Date Alias](./139-use-current-date-alias.md) | Next: [Chapter 141 - Get the Current Timestamp with CURRENT_TIMESTAMP](./141-get-current-timestamp-with-current-timestamp.md) |
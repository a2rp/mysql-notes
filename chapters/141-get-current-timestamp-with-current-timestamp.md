# Chapter 141 - Get the Current Timestamp with CURRENT_TIMESTAMP

| Previous: [Chapter 140 - Get the Current Time with CURRENT_TIME](./140-get-current-time-with-current-time.md) | Next: [Chapter 141 - Get the Current Timestamp with CURRENT_TIMESTAMP](./141-get-current-timestamp-with-current-timestamp.md) |

## Core idea

CURRENT_TIMESTAMP and CURRENT_TIMESTAMP() are synonyms for NOW(). They return the current date and time in the session time zone, with optional fractional-second precision.

## Syntax

~~~sql
CURRENT_TIMESTAMP | CURRENT_TIMESTAMP(fractional_seconds_precision)
~~~

## Worked examples

~~~sql
SELECT CURRENT_TIMESTAMP AS captured_at;
~~~

**Result:** Current date and time

~~~sql
SELECT CURRENT_TIMESTAMP() AS captured_at;
~~~

**Result:** Same kind of value as CURRENT_TIMESTAMP

~~~sql
SELECT CURRENT_TIMESTAMP(3) AS captured_at;
~~~

**Result:** Timestamp with three fractional-second digits

~~~sql
SELECT DATE(CURRENT_TIMESTAMP) AS today;
~~~

**Result:** Date portion only

~~~sql
SELECT CURRENT_TIMESTAMP = NOW() AS same_query_value;
~~~

**Result:** 1 (true) within the same query

## Applying it to table data

Use an alias that makes the returned date or time value clear. When filtering large tables, prefer ranges on the original indexed date/time column where possible.

~~~sql
SELECT record_id, CURRENT_TIMESTAMP | CURRENT_TIMESTAMP(date_value) AS calculated_value
FROM date_records;
~~~

## Common mistakes

This value uses the session time zone and is fixed at the start of the query. It differs from SYSDATE(), which reflects the time the function executes. Choose precision 0 through 6 as needed.

## Questions with answers

1. **What does this function return?** CURRENT_TIMESTAMP and CURRENT_TIMESTAMP() are synonyms for NOW().
2. **What unit, argument order, or time-zone detail should I remember?** This value uses the session time zone and is fixed at the start of the query. It differs from SYSDATE(), which reflects the time the function executes. Choose precision 0 through 6 as needed.
3. **What happens to NULL input?** Date and time functions generally return NULL when a required argument is NULL; check the examples for the specific signature.

## Exercises with solutions

1. **Run a basic example.**

   ~~~sql
   SELECT CURRENT_TIMESTAMP | CURRENT_TIMESTAMP('2026-06-15') AS result;
   ~~~

   **Solution:** The query evaluates the function and labels its output `result`.

2. **Apply it to a table column.**

   ~~~sql
   SELECT record_id, CURRENT_TIMESTAMP | CURRENT_TIMESTAMP(date_value) AS result
   FROM date_records;
   ~~~

   **Solution:** It returns a calculated value for each row in the result set.

3. **Choose a safe rule for missing dates or boundary cases.**

   **Solution:** Keep NULL values visible unless the application defines a fallback. Use CASE to handle special cases and verify whether the calculation uses calendar units or elapsed time.

## Coding challenge with solution

**Challenge:** Insert a new audit row with the current session timestamp and a descriptive event type.

~~~sql
INSERT INTO audit_log (event_type, created_at)
VALUES ('record_created', CURRENT_TIMESTAMP(3));
~~~

**Why it works:** The query names the result clearly and uses the correct date/time units, boundaries, and NULL behavior.

| Previous: [Chapter 140 - Get the Current Time with CURRENT_TIME](./140-get-current-time-with-current-time.md) | Next: [Chapter 142 - Get the Current Time with CURTIME](./142-get-current-time-with-curtime.md) |
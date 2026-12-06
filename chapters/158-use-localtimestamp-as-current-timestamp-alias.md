# Chapter 158 - Use LOCALTIMESTAMP as a Current Time Alias

| Previous: [Chapter 157 - Use LOCALTIME as a Current Timestamp Alias](./157-use-localtime-as-current-timestamp-alias.md) | Next: [Chapter 158 - Use LOCALTIMESTAMP as a Current Time Alias](./158-use-localtimestamp-as-current-timestamp-alias.md) |

## Core idea

LOCALTIMESTAMP and LOCALTIMESTAMP() are synonyms for NOW(). They return the current date and time according to the session time zone.

## Syntax

~~~sql
LOCALTIMESTAMP | LOCALTIMESTAMP(fractional_seconds_precision)
~~~

## Worked examples

~~~sql
SELECT LOCALTIMESTAMP AS current_stamp;
~~~

**Result:** Current session date and time

~~~sql
SELECT LOCALTIMESTAMP() AS current_stamp;
~~~

**Result:** Same kind of result as LOCALTIMESTAMP

~~~sql
SELECT LOCALTIMESTAMP(6) AS precise_stamp;
~~~

**Result:** Timestamp with up to six fractional digits

~~~sql
SELECT LOCALTIMESTAMP = NOW() AS same_query_value;
~~~

**Result:** 1 (true) within one query

~~~sql
SELECT TIME(LOCALTIMESTAMP) AS current_clock;
~~~

**Result:** Time component of the value

## Using it with stored values

Apply the function to a temporal column to calculate a result for each row. Use aliases that distinguish numeric parts, display strings, dates, and times.

~~~sql
SELECT record_id, LOCALTIMESTAMP | LOCALTIMESTAMP(date_value) AS calculated_value
FROM date_records;
~~~

## Common mistakes

LOCALTIMESTAMP is a synonym of NOW(), not a time-only value. Use CURTIME() when only a time is needed. This current-time value is consistent within a query and follows the session time zone.

## Questions with answers

1. **What does this function return?** LOCALTIMESTAMP and LOCALTIMESTAMP() are synonyms for NOW().
2. **What calendar, clock, or output detail matters?** LOCALTIMESTAMP is a synonym of NOW(), not a time-only value. Use CURTIME() when only a time is needed. This current-time value is consistent within a query and follows the session time zone.
3. **How does it handle a missing argument?** A NULL temporal input generally produces NULL; keep that distinct from zero or an incomplete date.

## Exercises with solutions

1. **Try a literal value.**

   ~~~sql
   SELECT LOCALTIMESTAMP | LOCALTIMESTAMP('2026-05-15') AS result;
   ~~~

   **Solution:** The output column `result` contains the function's calculated value.

2. **Apply it to a table.**

   ~~~sql
   SELECT record_id, LOCALTIMESTAMP | LOCALTIMESTAMP(date_value) AS result
   FROM date_records;
   ~~~

   **Solution:** Each row's value is calculated independently.

3. **Explain one boundary case.**

   **Solution:** Apply the valid range, locale, precision, time-zone, or alias rule stated above; do not assume date and time functions all interpret values identically.

## Coding challenge with solution

**Challenge:** Add an event row using LOCALTIMESTAMP and store a human-readable message.

~~~sql
INSERT INTO event_log (message, created_at)
VALUES ('Import started', LOCALTIMESTAMP(3));
~~~

**Why it works:** The query applies the temporal function to the right input and makes the returned component or timestamp clear.

| Previous: [Chapter 157 - Use LOCALTIME as a Current Timestamp Alias](./157-use-localtime-as-current-timestamp-alias.md) | Next: [Chapter 159 - Build a Date with MAKEDATE](./159-build-date-from-year-and-day-with-makedate.md) |
# Chapter 157 - Use LOCALTIME as a Current Timestamp Alias

| Previous: [Chapter 156 - Find Month End with LAST_DAY](./156-find-month-end-with-last-day.md) | Next: [Chapter 157 - Use LOCALTIME as a Current Timestamp Alias](./157-use-localtime-as-current-timestamp-alias.md) |

## Core idea

LOCALTIME and LOCALTIME() are synonyms for NOW(). They return the current session date and time, optionally with fractional-second precision.

## Syntax

~~~sql
LOCALTIME | LOCALTIME(fractional_seconds_precision)
~~~

## Worked examples

~~~sql
SELECT LOCALTIME AS captured_at;
~~~

**Result:** Current session date and time

~~~sql
SELECT LOCALTIME() AS captured_at;
~~~

**Result:** Same kind of value as LOCALTIME

~~~sql
SELECT LOCALTIME(3) AS captured_at;
~~~

**Result:** Current timestamp with three fractional digits

~~~sql
SELECT LOCALTIME = NOW() AS same_query_time;
~~~

**Result:** 1 (true) within one query

~~~sql
SELECT DATE(LOCALTIME) AS today;
~~~

**Result:** Date part of the current local timestamp

## Using it with stored values

Apply the function to a temporal column to calculate a result for each row. Use aliases that distinguish numeric parts, display strings, dates, and times.

~~~sql
SELECT record_id, LOCALTIME | LOCALTIME(date_value) AS calculated_value
FROM date_records;
~~~

## Common mistakes

Despite its name, LOCALTIME returns a datetime value, not only a time. It is a synonym for NOW(), uses the session time zone, and is fixed at the start of the query.

## Questions with answers

1. **What does this function return?** LOCALTIME and LOCALTIME() are synonyms for NOW().
2. **What calendar, clock, or output detail matters?** Despite its name, LOCALTIME returns a datetime value, not only a time. It is a synonym for NOW(), uses the session time zone, and is fixed at the start of the query.
3. **How does it handle a missing argument?** A NULL temporal input generally produces NULL; keep that distinct from zero or an incomplete date.

## Exercises with solutions

1. **Try a literal value.**

   ~~~sql
   SELECT LOCALTIME | LOCALTIME('2026-05-15') AS result;
   ~~~

   **Solution:** The output column `result` contains the function's calculated value.

2. **Apply it to a table.**

   ~~~sql
   SELECT record_id, LOCALTIME | LOCALTIME(date_value) AS result
   FROM date_records;
   ~~~

   **Solution:** Each row's value is calculated independently.

3. **Explain one boundary case.**

   **Solution:** Apply the valid range, locale, precision, time-zone, or alias rule stated above; do not assume date and time functions all interpret values identically.

## Coding challenge with solution

**Challenge:** Create a log entry timestamp using LOCALTIME with millisecond precision.

~~~sql
INSERT INTO activity_log (action_name, occurred_at)
VALUES ('session_opened', LOCALTIME(3));
~~~

**Why it works:** The query applies the temporal function to the right input and makes the returned component or timestamp clear.

| Previous: [Chapter 156 - Find Month End with LAST_DAY](./156-find-month-end-with-last-day.md) | Next: [Chapter 158 - Use LOCALTIMESTAMP as a Current Time Alias](./158-use-localtimestamp-as-current-timestamp-alias.md) |
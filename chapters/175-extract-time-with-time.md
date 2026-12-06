# Chapter 175 - Extract Time with TIME

| Previous: [Chapter 174 - Read Execution Time with SYSDATE](./174-read-execution-time-with-sysdate.md) | Next: [Chapter 175 - Extract Time with TIME](./175-extract-time-with-time.md) |

## Core idea

TIME(expression) extracts the time portion of a datetime expression, or converts a supported time-like expression to a TIME value.

## Syntax

~~~sql
TIME(date_or_datetime_expression)
~~~

## Worked examples

~~~sql
SELECT TIME('2026-10-03 14:25:36') AS clock_time;
~~~

**Result:** 14:25:36

~~~sql
SELECT TIME('14:25:36') AS clock_time;
~~~

**Result:** 14:25:36

~~~sql
SELECT TIME('2026-10-03 14:25:36.123456') AS clock_time;
~~~

**Result:** 14:25:36.123456

~~~sql
SELECT TIME(NULL) AS clock_time;
~~~

**Result:** NULL

~~~sql
SELECT TIME(created_at) AS local_clock FROM records;
~~~

**Result:** Time component for each row

## Using it with stored values

Use a clear alias for the calculated temporal value. When the function only extracts one component, keep the original date or time column available if the full context matters.

~~~sql
SELECT record_id, TIME(temporal_value) AS calculated_value
FROM temporal_records;
~~~

## Common mistakes

TIME() drops the date, so two events on different days can yield the same time. Use DATETIME or TIMESTAMP when the date matters. It is also different from HOUR(), MINUTE(), and SECOND(), which extract one component.

## Questions with answers

1. **What does this function return?** TIME(expression) extracts the time portion of a datetime expression, or converts a supported time-like expression to a TIME value.
2. **Which date/time rule matters most?** TIME() drops the date, so two events on different days can yield the same time. Use DATETIME or TIMESTAMP when the date matters. It is also different from HOUR(), MINUTE(), and SECOND(), which extract one component.
3. **What should I do when parsing or extracting data yields an unexpected value?** Check the input type, format markers, interval units, time zone, and whether the value is a date, clock time, or duration.

## Exercises with solutions

1. **Try the function on a sample value.**

   ~~~sql
   SELECT TIME('2026-09-20') AS result;
   ~~~

   **Solution:** The query evaluates the function and labels its result `result`.

2. **Use it with a table column.**

   ~~~sql
   SELECT record_id, TIME(temporal_value) AS result
   FROM temporal_records;
   ~~~

   **Solution:** A calculated output is returned for each record.

3. **Handle a boundary case or missing value.**

   **Solution:** Preserve NULL and validate date/time ranges. Use a DATETIME when a calculation must preserve calendar-day changes.

## Coding challenge with solution

**Challenge:** Find appointments scheduled after 17:00, comparing only the clock time.

~~~sql
SELECT appointment_id, starts_at
FROM appointments
WHERE TIME(starts_at) >= '17:00:00';
~~~

**Why it works:** The query applies the temporal operation to the correct kind of value and keeps the output meaning clear.

| Previous: [Chapter 174 - Read Execution Time with SYSDATE](./174-read-execution-time-with-sysdate.md) | Next: [Chapter 176 - Format a Time with TIME_FORMAT](./176-format-time-with-time-format.md) |
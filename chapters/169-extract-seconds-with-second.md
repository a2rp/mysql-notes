# Chapter 169 - Extract Seconds with SECOND

| Previous: [Chapter 168 - Get a Quarter Number with QUARTER](./168-get-quarter-number-with-quarter.md) | Next: [Chapter 169 - Extract Seconds with SECOND](./169-extract-seconds-with-second.md) |

## Core idea

SECOND(time_expression) returns the seconds component from 0 through 59. Fractional seconds are not included in the integer component.

## Syntax

~~~sql
SECOND(time_expression)
~~~

## Worked examples

~~~sql
SELECT SECOND('12:34:56') AS second_value;
~~~

**Result:** 56

~~~sql
SELECT SECOND('12:34:59.987654') AS second_value;
~~~

**Result:** 59

~~~sql
SELECT SECOND('2026-08-01 00:00:00') AS second_value;
~~~

**Result:** 0

~~~sql
SELECT SECOND('36:10:07') AS second_value;
~~~

**Result:** 7

~~~sql
SELECT SECOND(NULL) AS second_value;
~~~

**Result:** NULL

## Using it with stored values

Use a clear alias for the calculated temporal value. When the function only extracts one component, keep the original date or time column available if the full context matters.

~~~sql
SELECT record_id, SECOND(temporal_value) AS calculated_value
FROM temporal_records;
~~~

## Common mistakes

SECOND() returns the component, not total elapsed seconds. Use MICROSECOND() for the fractional part or TIME_TO_SEC() for the full duration in seconds.

## Questions with answers

1. **What does this function return?** SECOND(time_expression) returns the seconds component from 0 through 59.
2. **Which date/time rule matters most?** SECOND() returns the component, not total elapsed seconds. Use MICROSECOND() for the fractional part or TIME_TO_SEC() for the full duration in seconds.
3. **What should I do when parsing or extracting data yields an unexpected value?** Check the input type, format markers, interval units, time zone, and whether the value is a date, clock time, or duration.

## Exercises with solutions

1. **Try the function on a sample value.**

   ~~~sql
   SELECT SECOND('2026-09-20') AS result;
   ~~~

   **Solution:** The query evaluates the function and labels its result `result`.

2. **Use it with a table column.**

   ~~~sql
   SELECT record_id, SECOND(temporal_value) AS result
   FROM temporal_records;
   ~~~

   **Solution:** A calculated output is returned for each record.

3. **Handle a boundary case or missing value.**

   **Solution:** Preserve NULL and validate date/time ranges. Use a DATETIME when a calculation must preserve calendar-day changes.

## Coding challenge with solution

**Challenge:** Find events whose timestamp falls in the first five seconds of a minute.

~~~sql
SELECT event_id, occurred_at
FROM events
WHERE SECOND(occurred_at) BETWEEN 0 AND 4;
~~~

**Why it works:** The query applies the temporal operation to the correct kind of value and keeps the output meaning clear.

| Previous: [Chapter 168 - Get a Quarter Number with QUARTER](./168-get-quarter-number-with-quarter.md) | Next: [Chapter 170 - Convert Seconds with SEC_TO_TIME](./170-convert-seconds-to-time-with-sec-to-time.md) |
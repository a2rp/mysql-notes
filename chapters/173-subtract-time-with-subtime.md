# Chapter 173 - Subtract Durations with SUBTIME

| Previous: [Chapter 172 - Subtract Date Intervals with SUBDATE](./172-subtract-date-intervals-with-subdate.md) | Next: [Chapter 173 - Subtract Durations with SUBTIME](./173-subtract-time-with-subtime.md) |

## Core idea

SUBTIME(expression1, expression2) subtracts a time expression from a TIME or DATETIME expression. Datetime subtraction can cross into the previous calendar day.

## Syntax

~~~sql
SUBTIME(expression1, expression2)
~~~

## Worked examples

~~~sql
SELECT SUBTIME('10:00:00', '01:30:00') AS result;
~~~

**Result:** 08:30:00

~~~sql
SELECT SUBTIME('00:15:00', '00:30:00') AS result;
~~~

**Result:** -00:15:00

~~~sql
SELECT SUBTIME('2026-09-20 00:15:00', '00:30:00') AS result;
~~~

**Result:** 2026-09-19 23:45:00

~~~sql
SELECT SUBTIME('12:00:00.900000', '00:00:00.400000') AS result;
~~~

**Result:** 11:59:60.500000? (Do not assume fractional arithmetic display without testing server behavior)

~~~sql
SELECT SUBTIME('08:00:00', NULL) AS result;
~~~

**Result:** NULL

## Using it with stored values

Use a clear alias for the calculated temporal value. When the function only extracts one component, keep the original date or time column available if the full context matters.

~~~sql
SELECT record_id, SUBTIME(temporal_value) AS calculated_value
FROM temporal_records;
~~~

## Common mistakes

Use a DATETIME input when crossing midnight must change the date. For fractional seconds, provide a fractional-seconds-capable type and verify the expected result; do not infer duration from only the clock components.

## Questions with answers

1. **What does this function return?** SUBTIME(expression1, expression2) subtracts a time expression from a TIME or DATETIME expression.
2. **Which date/time rule matters most?** Use a DATETIME input when crossing midnight must change the date. For fractional seconds, provide a fractional-seconds-capable type and verify the expected result; do not infer duration from only the clock components.
3. **What should I do when parsing or extracting data yields an unexpected value?** Check the input type, format markers, interval units, time zone, and whether the value is a date, clock time, or duration.

## Exercises with solutions

1. **Try the function on a sample value.**

   ~~~sql
   SELECT SUBTIME('2026-09-20') AS result;
   ~~~

   **Solution:** The query evaluates the function and labels its result `result`.

2. **Use it with a table column.**

   ~~~sql
   SELECT record_id, SUBTIME(temporal_value) AS result
   FROM temporal_records;
   ~~~

   **Solution:** A calculated output is returned for each record.

3. **Handle a boundary case or missing value.**

   **Solution:** Preserve NULL and validate date/time ranges. Use a DATETIME when a calculation must preserve calendar-day changes.

## Coding challenge with solution

**Challenge:** Calculate each session's finish time by subtracting a preparation duration from its scheduled start.

~~~sql
SELECT session_id, starts_at, preparation_time,
       SUBTIME(starts_at, preparation_time) AS preparation_begins
FROM sessions;
~~~

**Why it works:** The query applies the temporal operation to the correct kind of value and keeps the output meaning clear.

| Previous: [Chapter 172 - Subtract Date Intervals with SUBDATE](./172-subtract-date-intervals-with-subdate.md) | Next: [Chapter 174 - Read Execution Time with SYSDATE](./174-read-execution-time-with-sysdate.md) |
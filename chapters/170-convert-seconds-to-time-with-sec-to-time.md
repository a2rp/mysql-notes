# Chapter 170 - Convert Seconds with SEC_TO_TIME

| Previous: [Chapter 169 - Extract Seconds with SECOND](./169-extract-seconds-with-second.md) | Next: [Chapter 170 - Convert Seconds with SEC_TO_TIME](./170-convert-seconds-to-time-with-sec-to-time.md) |

## Core idea

SEC_TO_TIME(seconds) converts a number of seconds into a TIME-formatted value. It is useful for displaying durations that were stored as numeric seconds.

## Syntax

~~~sql
SEC_TO_TIME(seconds)
~~~

## Worked examples

~~~sql
SELECT SEC_TO_TIME(90) AS duration;
~~~

**Result:** 00:01:30

~~~sql
SELECT SEC_TO_TIME(3661) AS duration;
~~~

**Result:** 01:01:01

~~~sql
SELECT SEC_TO_TIME(-75) AS duration;
~~~

**Result:** -00:01:15

~~~sql
SELECT SEC_TO_TIME(0) AS duration;
~~~

**Result:** 00:00:00

~~~sql
SELECT SEC_TO_TIME(NULL) AS duration;
~~~

**Result:** NULL

## Using it with stored values

Use a clear alias for the calculated temporal value. When the function only extracts one component, keep the original date or time column available if the full context matters.

~~~sql
SELECT record_id, SEC_TO_TIME(temporal_value) AS calculated_value
FROM temporal_records;
~~~

## Common mistakes

The output is a TIME duration, not a date or timestamp. MySQL TIME values have a supported range; values beyond that range can be clipped or otherwise constrained. Keep large durations as numeric seconds if the full range matters.

## Questions with answers

1. **What does this function return?** SEC_TO_TIME(seconds) converts a number of seconds into a TIME-formatted value.
2. **Which date/time rule matters most?** The output is a TIME duration, not a date or timestamp. MySQL TIME values have a supported range; values beyond that range can be clipped or otherwise constrained. Keep large durations as numeric seconds if the full range matters.
3. **What should I do when parsing or extracting data yields an unexpected value?** Check the input type, format markers, interval units, time zone, and whether the value is a date, clock time, or duration.

## Exercises with solutions

1. **Try the function on a sample value.**

   ~~~sql
   SELECT SEC_TO_TIME('2026-09-20') AS result;
   ~~~

   **Solution:** The query evaluates the function and labels its result `result`.

2. **Use it with a table column.**

   ~~~sql
   SELECT record_id, SEC_TO_TIME(temporal_value) AS result
   FROM temporal_records;
   ~~~

   **Solution:** A calculated output is returned for each record.

3. **Handle a boundary case or missing value.**

   **Solution:** Preserve NULL and validate date/time ranges. Use a DATETIME when a calculation must preserve calendar-day changes.

## Coding challenge with solution

**Challenge:** Display each job's runtime, stored in seconds, as a readable duration and keep its raw seconds.

~~~sql
SELECT job_id, runtime_seconds,
       SEC_TO_TIME(runtime_seconds) AS runtime_display
FROM jobs;
~~~

**Why it works:** The query applies the temporal operation to the correct kind of value and keeps the output meaning clear.

| Previous: [Chapter 169 - Extract Seconds with SECOND](./169-extract-seconds-with-second.md) | Next: [Chapter 171 - Parse Date Text with STR_TO_DATE](./171-parse-date-text-with-str-to-date.md) |
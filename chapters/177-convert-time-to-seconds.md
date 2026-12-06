# Chapter 177 - Convert Durations to Seconds with TIME_TO_SEC

| Previous: [Chapter 176 - Format Time Values with TIME_FORMAT](./176-format-time-with-time-format.md) | Next: [Chapter 177 - Convert Durations to Seconds with TIME_TO_SEC](./177-convert-time-to-seconds.md) |

## Core idea

TIME_TO_SEC(time) converts a TIME value to the total number of seconds. Fractional seconds are preserved when present.

## Syntax

~~~sql
TIME_TO_SEC(time)
~~~

## Worked examples

~~~sql
SELECT TIME_TO_SEC('00:01:30') AS total_seconds;
~~~

**Result:** 90

~~~sql
SELECT TIME_TO_SEC('01:01:01') AS total_seconds;
~~~

**Result:** 3661

~~~sql
SELECT TIME_TO_SEC('00:00:00.500000') AS total_seconds;
~~~

**Result:** 0.500000

~~~sql
SELECT TIME_TO_SEC('-00:02:00') AS total_seconds;
~~~

**Result:** -120

~~~sql
SELECT TIME_TO_SEC(NULL) AS total_seconds;
~~~

**Result:** NULL

## Using it in a query

Use the function with a literal while learning, then apply it to a column. When results are grouped by time, keep year and week/month parts together so different calendar years are not accidentally merged.

~~~sql
SELECT TIME_TO_SEC('01:02:03') AS total_seconds;
~~~

## Common mistakes

The result is total elapsed seconds, not just the SECOND() component. TIME values can be negative or exceed 24 hours. The TIME type has a finite supported range, so keep very long durations in a numeric column.

## Questions with answers

1. **What is this function for?** TIME_TO_SEC(time) converts a TIME value to the total number of seconds.
2. **Which format, unit, or calendar rule should I check?** The result is total elapsed seconds, not just the SECOND() component. TIME values can be negative or exceed 24 hours. The TIME type has a finite supported range, so keep very long durations in a numeric column.
3. **What happens when the input is NULL?** A required NULL argument returns NULL; do not interpret it as a valid date, time, or numeric zero.

## Exercises with solutions

1. **Run a basic example.**

   ~~~sql
   SELECT TIME_TO_SEC('01:02:03') AS total_seconds;
   ~~~

   **Solution:** The SELECT expression returns the value described in the worked example.

2. **Apply it to a stored temporal column.**

   ~~~sql
   SELECT record_id, TIME_TO_SEC(temporal_value) AS result
   FROM temporal_records;
   ~~~

   **Solution:** The query calculates a value for each returned row.

3. **Choose a clear handling rule for a boundary case.**

   **Solution:** Specify week modes and time zones explicitly, use complete valid values, and retain date context when a component alone could be ambiguous.

## Coding challenge with solution

**Challenge:** Calculate average runtime in seconds by job type from a duration column.

~~~sql
SELECT job_type,
       AVG(TIME_TO_SEC(runtime)) AS average_runtime_seconds
FROM jobs
GROUP BY job_type;
~~~

**Why it works:** The query uses the function with the correct temporal type and makes date/time boundaries and returned values explicit.

| Previous: [Chapter 176 - Format Time Values with TIME_FORMAT](./176-format-time-with-time-format.md) | Next: [Chapter 178 - Find Time Differences with TIMEDIFF](./178-find-time-difference-with-timediff.md) |
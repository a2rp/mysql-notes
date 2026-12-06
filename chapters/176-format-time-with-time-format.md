# Chapter 176 - Format Time Values with TIME_FORMAT

| Previous: [Chapter 175 - Extract Time with TIME](./175-extract-time-with-time.md) | Next: [Chapter 176 - Format Time Values with TIME_FORMAT](./176-format-time-with-time-format.md) |

## Core idea

TIME_FORMAT(time, format) converts a TIME value into text using format markers. It is useful for presenting durations or clock times consistently.

## Syntax

~~~sql
TIME_FORMAT(time, format_string)
~~~

## Worked examples

~~~sql
SELECT TIME_FORMAT('15:04:09', '%H:%i:%s') AS display_time;
~~~

**Result:** 15:04:09

~~~sql
SELECT TIME_FORMAT('15:04:09', '%h:%i %p') AS display_time;
~~~

**Result:** 03:04 PM

~~~sql
SELECT TIME_FORMAT('36:04:09', '%H hours %i minutes') AS duration;
~~~

**Result:** 36 hours 04 minutes

~~~sql
SELECT TIME_FORMAT('08:05:00', '%r') AS twelve_hour_time;
~~~

**Result:** 08:05:00 AM

~~~sql
SELECT TIME_FORMAT(NULL, '%H:%i') AS result;
~~~

**Result:** NULL

## Using it in a query

Use the function with a literal while learning, then apply it to a column. When results are grouped by time, keep year and week/month parts together so different calendar years are not accidentally merged.

~~~sql
SELECT TIME_FORMAT('15:04:09', '%H:%i') AS display_time;
~~~

## Common mistakes

TIME_FORMAT() returns text rather than a TIME value. Common markers include %H 24-hour, %h 12-hour, %i minutes, %s seconds, and %p AM/PM. For date parts, use DATE_FORMAT().

## Questions with answers

1. **What is this function for?** TIME_FORMAT(time, format) converts a TIME value into text using format markers.
2. **Which format, unit, or calendar rule should I check?** TIME_FORMAT() returns text rather than a TIME value. Common markers include %H 24-hour, %h 12-hour, %i minutes, %s seconds, and %p AM/PM. For date parts, use DATE_FORMAT().
3. **What happens when the input is NULL?** A required NULL argument returns NULL; do not interpret it as a valid date, time, or numeric zero.

## Exercises with solutions

1. **Run a basic example.**

   ~~~sql
   SELECT TIME_FORMAT('15:04:09', '%H:%i') AS display_time;
   ~~~

   **Solution:** The SELECT expression returns the value described in the worked example.

2. **Apply it to a stored temporal column.**

   ~~~sql
   SELECT record_id, TIME_FORMAT(temporal_value) AS result
   FROM temporal_records;
   ~~~

   **Solution:** The query calculates a value for each returned row.

3. **Choose a clear handling rule for a boundary case.**

   **Solution:** Specify week modes and time zones explicitly, use complete valid values, and retain date context when a component alone could be ambiguous.

## Coding challenge with solution

**Challenge:** Display each work session duration as hours and minutes while keeping the original TIME value.

~~~sql
SELECT session_id, duration,
       TIME_FORMAT(duration, '%H hours %i minutes') AS duration_label
FROM work_sessions;
~~~

**Why it works:** The query uses the function with the correct temporal type and makes date/time boundaries and returned values explicit.

| Previous: [Chapter 175 - Extract Time with TIME](./175-extract-time-with-time.md) | Next: [Chapter 177 - Convert Durations to Seconds with TIME_TO_SEC](./177-convert-time-to-seconds.md) |
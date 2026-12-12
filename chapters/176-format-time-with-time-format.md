# Chapter 176 - Format Time Values with TIME_FORMAT

| Previous: [Chapter 175 - Extract Time with TIME](./175-extract-time-with-time.md) | Next: [Chapter 177 - Convert Durations to Seconds with TIME_TO_SEC](./177-convert-time-to-seconds.md) |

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

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

TIME_FORMAT() returns text rather than a TIME value. Common markers include %H 24-hour, %h 12-hour, %i minutes, %s seconds, and %p AM/PM. For date parts, use DATE_FORMAT().

## Questions with answers

1. **What is this function for?** TIME_FORMAT(time, format) converts a TIME value into text using format markers.
2. **Which format, unit, or calendar rule should I check?** TIME_FORMAT() returns text rather than a TIME value. Common markers include %H 24-hour, %h 12-hour, %i minutes, %s seconds, and %p AM/PM. For date parts, use DATE_FORMAT().
3. **What happens when the input is NULL?** A required NULL argument returns NULL; do not interpret it as a valid date, time, or numeric zero.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT TIME_FORMAT('15:04:09', '%H:%i:%s') AS display_time;
   ~~~

   **Solution:** 15:04:09.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT TIME_FORMAT('15:04:09', '%h:%i %p') AS display_time;
   ~~~

   **Solution:** 03:04 PM.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** TIME_FORMAT() returns text rather than a TIME value. Common markers include %H 24-hour, %h 12-hour, %i minutes, %s seconds, and %p AM/PM. For date parts, use DATE_FORMAT(). Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Display each work session duration as hours and minutes while keeping the original TIME value.

~~~sql
SELECT session_id, duration,
       TIME_FORMAT(duration, '%H hours %i minutes') AS duration_label
FROM work_sessions;
~~~

**Why it works:** The query uses the function with the correct temporal type and makes date/time boundaries and returned values explicit.

| Previous: [Chapter 175 - Extract Time with TIME](./175-extract-time-with-time.md) | Next: [Chapter 177 - Convert Durations to Seconds with TIME_TO_SEC](./177-convert-time-to-seconds.md) |
## References

- [TIME_FORMAT() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_time-format)

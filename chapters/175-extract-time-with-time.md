# Chapter 175 - Extract Time with TIME

| Previous: [Chapter 174 - Read Execution Time with SYSDATE](./174-read-execution-time-with-sysdate.md) | Next: [Chapter 176 - Format Time Values with TIME_FORMAT](./176-format-time-with-time-format.md) |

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

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

TIME() drops the date, so two events on different days can yield the same time. Use DATETIME or TIMESTAMP when the date matters. It is also different from HOUR(), MINUTE(), and SECOND(), which extract one component.

## Questions with answers

1. **What does this function return?** TIME(expression) extracts the time portion of a datetime expression, or converts a supported time-like expression to a TIME value.
2. **Which date/time rule matters most?** TIME() drops the date, so two events on different days can yield the same time. Use DATETIME or TIMESTAMP when the date matters. It is also different from HOUR(), MINUTE(), and SECOND(), which extract one component.
3. **What should I do when parsing or extracting data yields an unexpected value?** Check the input type, format markers, interval units, time zone, and whether the value is a date, clock time, or duration.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT TIME('2026-10-03 14:25:36') AS clock_time;
   ~~~

   **Solution:** 14:25:36.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT TIME('14:25:36') AS clock_time;
   ~~~

   **Solution:** 14:25:36.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** TIME() drops the date, so two events on different days can yield the same time. Use DATETIME or TIMESTAMP when the date matters. It is also different from HOUR(), MINUTE(), and SECOND(), which extract one component. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Find appointments scheduled after 17:00, comparing only the clock time.

~~~sql
SELECT appointment_id, starts_at
FROM appointments
WHERE TIME(starts_at) >= '17:00:00';
~~~

**Why it works:** The query applies the temporal operation to the correct kind of value and keeps the output meaning clear.

| Previous: [Chapter 174 - Read Execution Time with SYSDATE](./174-read-execution-time-with-sysdate.md) | Next: [Chapter 176 - Format a Time with TIME_FORMAT](./176-format-time-with-time-format.md) |
## References

- [TIME() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_time)

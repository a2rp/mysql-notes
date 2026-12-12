# Chapter 155 - Get the Hour with HOUR

| Previous: [Chapter 154 - Convert Day Numbers with FROM_DAYS](./154-convert-day-number-to-date-with-from-days.md) | Next: [Chapter 156 - Find Month End with LAST_DAY](./156-find-month-end-with-last-day.md) |

## Core idea

HOUR(time_expression) extracts the hour component. For a TIME duration, it can return a value greater than 23; for a datetime, it returns the clock hour.

## Syntax

~~~sql
HOUR(time_expression)
~~~

## Worked examples

~~~sql
SELECT HOUR('15:42:09') AS hour_value;
~~~

**Result:** 15

~~~sql
SELECT HOUR('2026-11-24 08:15:00') AS hour_value;
~~~

**Result:** 8

~~~sql
SELECT HOUR('36:10:00') AS hour_value;
~~~

**Result:** 36 for a duration-style TIME

~~~sql
SELECT HOUR('00:59:59') AS hour_value;
~~~

**Result:** 0

~~~sql
SELECT HOUR(NULL) AS hour_value;
~~~

**Result:** NULL

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

HOUR() extracts a component; it does not convert the entire duration to hours. TIME values can represent elapsed durations with hours beyond 23. Use DATE_FORMAT() for display and TIME_TO_SEC() for total elapsed seconds.

## Questions with answers

1. **What does this function do?** HOUR(time_expression) extracts the hour component.
2. **Which input detail should I check?** HOUR() extracts a component; it does not convert the entire duration to hours. TIME values can represent elapsed durations with hours beyond 23. Use DATE_FORMAT() for display and TIME_TO_SEC() for total elapsed seconds.
3. **What happens for NULL input?** A required NULL argument normally gives a NULL result; keep that distinct from a genuine zero date or time.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT HOUR('15:42:09') AS hour_value;
   ~~~

   **Solution:** 15.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT HOUR('2026-11-24 08:15:00') AS hour_value;
   ~~~

   **Solution:** 8.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** HOUR() extracts a component; it does not convert the entire duration to hours. TIME values can represent elapsed durations with hours beyond 23. Use DATE_FORMAT() for display and TIME_TO_SEC() for total elapsed seconds. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Group events into clock-hour buckets and count them for a date range.

~~~sql
SELECT HOUR(event_at) AS hour_of_day,
       COUNT(*) AS event_count
FROM events
WHERE event_at >= '2026-11-01' AND event_at < '2026-12-01'
GROUP BY hour_of_day
ORDER BY hour_of_day;
~~~

**Why it works:** The query applies the function to the correct value, communicates the output with a clear alias, and respects calendar or clock semantics.

| Previous: [Chapter 154 - Convert Day Numbers with FROM_DAYS](./154-convert-day-number-to-date-with-from-days.md) | Next: [Chapter 156 - Find Month End with LAST_DAY](./156-find-month-end-with-last-day.md) |
## References

- [HOUR() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_hour)

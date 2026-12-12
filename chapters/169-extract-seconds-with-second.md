# Chapter 169 - Extract Seconds with SECOND

| Previous: [Chapter 168 - Get a Quarter Number with QUARTER](./168-get-quarter-number-with-quarter.md) | Next: [Chapter 170 - Convert Seconds with SEC_TO_TIME](./170-convert-seconds-to-time-with-sec-to-time.md) |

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

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

SECOND() returns the component, not total elapsed seconds. Use MICROSECOND() for the fractional part or TIME_TO_SEC() for the full duration in seconds.

## Questions with answers

1. **What does this function return?** SECOND(time_expression) returns the seconds component from 0 through 59.
2. **Which date/time rule matters most?** SECOND() returns the component, not total elapsed seconds. Use MICROSECOND() for the fractional part or TIME_TO_SEC() for the full duration in seconds.
3. **What should I do when parsing or extracting data yields an unexpected value?** Check the input type, format markers, interval units, time zone, and whether the value is a date, clock time, or duration.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT SECOND('12:34:56') AS second_value;
   ~~~

   **Solution:** 56.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT SECOND('12:34:59.987654') AS second_value;
   ~~~

   **Solution:** 59.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** SECOND() returns the component, not total elapsed seconds. Use MICROSECOND() for the fractional part or TIME_TO_SEC() for the full duration in seconds. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Find events whose timestamp falls in the first five seconds of a minute.

~~~sql
SELECT event_id, occurred_at
FROM events
WHERE SECOND(occurred_at) BETWEEN 0 AND 4;
~~~

**Why it works:** The query applies the temporal operation to the correct kind of value and keeps the output meaning clear.

| Previous: [Chapter 168 - Get a Quarter Number with QUARTER](./168-get-quarter-number-with-quarter.md) | Next: [Chapter 170 - Convert Seconds with SEC_TO_TIME](./170-convert-seconds-to-time-with-sec-to-time.md) |
## References

- [SECOND() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_second)

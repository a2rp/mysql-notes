# Chapter 162 - Extract Minutes with MINUTE

| Previous: [Chapter 161 - Extract Microseconds with MICROSECOND](./161-extract-microseconds-with-microsecond.md) | Next: [Chapter 163 - Extract a Month Number with MONTH](./163-extract-month-number-with-month.md) |

## Core idea

MINUTE(time_expression) returns the minute component, from 0 through 59. It works with TIME and datetime values.

## Syntax

~~~sql
MINUTE(time_expression)
~~~

## Worked examples

~~~sql
SELECT MINUTE('08:42:09') AS minute_value;
~~~

**Result:** 42

~~~sql
SELECT MINUTE('2026-05-01 08:05:00') AS minute_value;
~~~

**Result:** 5

~~~sql
SELECT MINUTE('36:10:00') AS minute_value;
~~~

**Result:** 10

~~~sql
SELECT MINUTE('00:00:00') AS minute_value;
~~~

**Result:** 0

~~~sql
SELECT MINUTE(NULL) AS minute_value;
~~~

**Result:** NULL

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

MINUTE() returns only the minute component, not total elapsed minutes. For total duration, convert with TIME_TO_SEC() and divide. For formatting, use TIME_FORMAT().

## Questions with answers

1. **What does this function return?** MINUTE(time_expression) returns the minute component, from 0 through 59.
2. **What calendar, clock, or output detail matters?** MINUTE() returns only the minute component, not total elapsed minutes. For total duration, convert with TIME_TO_SEC() and divide. For formatting, use TIME_FORMAT().
3. **How does it handle a missing argument?** A NULL temporal input generally produces NULL; keep that distinct from zero or an incomplete date.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT MINUTE('08:42:09') AS minute_value;
   ~~~

   **Solution:** 42.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT MINUTE('2026-05-01 08:05:00') AS minute_value;
   ~~~

   **Solution:** 5.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** MINUTE() returns only the minute component, not total elapsed minutes. For total duration, convert with TIME_TO_SEC() and divide. For formatting, use TIME_FORMAT(). Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Find meetings that start in the first 10 minutes of any hour.

~~~sql
SELECT meeting_id, starts_at
FROM meetings
WHERE MINUTE(starts_at) < 10;
~~~

**Why it works:** The query applies the temporal function to the right input and makes the returned component or timestamp clear.

| Previous: [Chapter 161 - Extract Microseconds with MICROSECOND](./161-extract-microseconds-with-microsecond.md) | Next: [Chapter 163 - Extract a Month Number with MONTH](./163-extract-month-number-with-month.md) |
## References

- [MINUTE() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_minute)

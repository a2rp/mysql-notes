# Chapter 140 - Get the Current Time with CURRENT_TIME

| Previous: [Chapter 139 - Use CURRENT_DATE as a Date Alias](./139-use-current-date-alias.md) | Next: [Chapter 141 - Get the Current Timestamp with CURRENT_TIMESTAMP](./141-get-current-timestamp-with-current-timestamp.md) |

## Core idea

CURRENT_TIME and CURRENT_TIME() are synonyms for CURTIME(). They return the current session time, optionally with a requested fractional-second precision.

## Syntax

~~~sql
CURRENT_TIME | CURRENT_TIME(fractional_seconds_precision)
~~~

## Worked examples

~~~sql
SELECT CURRENT_TIME AS time_now;
~~~

**Result:** Current time in the session time zone

~~~sql
SELECT CURRENT_TIME() AS time_now;
~~~

**Result:** Same value as CURRENT_TIME

~~~sql
SELECT CURRENT_TIME(3) AS time_with_milliseconds;
~~~

**Result:** Current time with three fractional-second digits

~~~sql
SELECT CURRENT_TIME(6) AS time_with_microseconds;
~~~

**Result:** Current time with up to six fractional-second digits

~~~sql
SELECT CURRENT_TIME + 0 AS numeric_time;
~~~

**Result:** Numeric time representation such as 153045

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

CURRENT_TIME is the same function family as CURTIME(). Use precision from 0 through 6 when fractional seconds are needed. It returns a TIME, not a date; use CURRENT_TIMESTAMP for both.

## Questions with answers

1. **What does this function return?** CURRENT_TIME and CURRENT_TIME() are synonyms for CURTIME().
2. **What unit, argument order, or time-zone detail should I remember?** CURRENT_TIME is the same function family as CURTIME(). Use precision from 0 through 6 when fractional seconds are needed. It returns a TIME, not a date; use CURRENT_TIMESTAMP for both.
3. **What happens to NULL input?** Date and time functions generally return NULL when a required argument is NULL; check the examples for the specific signature.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT CURRENT_TIME AS time_now;
   ~~~

   **Solution:** Current time in the session time zone.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT CURRENT_TIME() AS time_now;
   ~~~

   **Solution:** Same value as CURRENT_TIME.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** CURRENT_TIME is the same function family as CURTIME(). Use precision from 0 through 6 when fractional seconds are needed. It returns a TIME, not a date; use CURRENT_TIMESTAMP for both. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Create a query that returns the current time and whether it is before noon.

~~~sql
SELECT CURRENT_TIME AS time_now,
       CASE WHEN CURRENT_TIME < '12:00:00' THEN 'morning' ELSE 'afternoon or later' END AS day_part;
~~~

**Why it works:** The query names the result clearly and uses the correct date/time units, boundaries, and NULL behavior.

| Previous: [Chapter 139 - Use CURRENT_DATE as a Date Alias](./139-use-current-date-alias.md) | Next: [Chapter 141 - Get the Current Timestamp with CURRENT_TIMESTAMP](./141-get-current-timestamp-with-current-timestamp.md) |
## References

- [CURRENT_TIME() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_current-time)

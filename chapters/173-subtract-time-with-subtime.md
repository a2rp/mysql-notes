# Chapter 173 - Subtract Durations with SUBTIME

| Previous: [Chapter 172 - Subtract Date Intervals with SUBDATE](./172-subtract-date-intervals-with-subdate.md) | Next: [Chapter 174 - Read Execution Time with SYSDATE](./174-read-execution-time-with-sysdate.md) |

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

**Result:** 12:00:00.500000

~~~sql
SELECT SUBTIME('08:00:00', NULL) AS result;
~~~

**Result:** NULL

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

Use a DATETIME input when crossing midnight must change the date. For fractional seconds, provide a fractional-seconds-capable type and verify the expected result; do not infer duration from only the clock components.

## Questions with answers

1. **What does this function return?** SUBTIME(expression1, expression2) subtracts a time expression from a TIME or DATETIME expression.
2. **Which date/time rule matters most?** Use a DATETIME input when crossing midnight must change the date. For fractional seconds, provide a fractional-seconds-capable type and verify the expected result; do not infer duration from only the clock components.
3. **What should I do when parsing or extracting data yields an unexpected value?** Check the input type, format markers, interval units, time zone, and whether the value is a date, clock time, or duration.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT SUBTIME('10:00:00', '01:30:00') AS result;
   ~~~

   **Solution:** 08:30:00.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT SUBTIME('00:15:00', '00:30:00') AS result;
   ~~~

   **Solution:** -00:15:00.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** Use a DATETIME input when crossing midnight must change the date. For fractional seconds, provide a fractional-seconds-capable type and verify the expected result; do not infer duration from only the clock components. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Calculate each session's finish time by subtracting a preparation duration from its scheduled start.

~~~sql
SELECT session_id, starts_at, preparation_time,
       SUBTIME(starts_at, preparation_time) AS preparation_begins
FROM sessions;
~~~

**Why it works:** The query applies the temporal operation to the correct kind of value and keeps the output meaning clear.

| Previous: [Chapter 172 - Subtract Date Intervals with SUBDATE](./172-subtract-date-intervals-with-subdate.md) | Next: [Chapter 174 - Read Execution Time with SYSDATE](./174-read-execution-time-with-sysdate.md) |
## References

- [SUBTIME() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_subtime)

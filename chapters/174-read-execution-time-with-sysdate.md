# Chapter 174 - Read Execution Time with SYSDATE

| Previous: [Chapter 173 - Subtract Durations with SUBTIME](./173-subtract-time-with-subtime.md) | Next: [Chapter 175 - Extract Time with TIME](./175-extract-time-with-time.md) |

## Core idea

SYSDATE() returns the date and time at which the function executes. Unlike NOW(), which is fixed at the start of a statement, SYSDATE() can change during a long-running statement.

## Syntax

~~~sql
SYSDATE() | SYSDATE(fractional_seconds_precision)
~~~

## Worked examples

~~~sql
SELECT SYSDATE() AS execution_time;
~~~

**Result:** Current execution time

~~~sql
SELECT SYSDATE(3) AS precise_execution_time;
~~~

**Result:** Execution time with millisecond precision

~~~sql
SELECT NOW() AS statement_start, SYSDATE() AS execution_time;
~~~

**Result:** Values can differ depending on when each is evaluated

~~~sql
SELECT DATE(SYSDATE()) AS today;
~~~

**Result:** Date portion of the execution time

~~~sql
SELECT SYSDATE(6) AS microsecond_time;
~~~

**Result:** Execution time with up to six fractional digits

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

SYSDATE() is not constant within a statement and can behave differently from NOW() in replication and deterministic contexts. Use NOW() for one consistent statement timestamp; use SYSDATE() only when actual execution-time behavior is intended.

## Questions with answers

1. **What does this function return?** SYSDATE() returns the date and time at which the function executes.
2. **Which date/time rule matters most?** SYSDATE() is not constant within a statement and can behave differently from NOW() in replication and deterministic contexts. Use NOW() for one consistent statement timestamp; use SYSDATE() only when actual execution-time behavior is intended.
3. **What should I do when parsing or extracting data yields an unexpected value?** Check the input type, format markers, interval units, time zone, and whether the value is a date, clock time, or duration.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT SYSDATE() AS execution_time;
   ~~~

   **Solution:** Current execution time.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT SYSDATE(3) AS precise_execution_time;
   ~~~

   **Solution:** Execution time with millisecond precision.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** SYSDATE() is not constant within a statement and can behave differently from NOW() in replication and deterministic contexts. Use NOW() for one consistent statement timestamp; use SYSDATE() only when actual execution-time behavior is intended. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Record a processing marker using the execution timestamp with millisecond precision.

~~~sql
INSERT INTO process_markers (marker_name, recorded_at)
VALUES ('batch_stage_finished', SYSDATE(3));
~~~

**Why it works:** The query applies the temporal operation to the correct kind of value and keeps the output meaning clear.

| Previous: [Chapter 173 - Subtract Durations with SUBTIME](./173-subtract-time-with-subtime.md) | Next: [Chapter 175 - Extract Time with TIME](./175-extract-time-with-time.md) |
## References

- [SYSDATE() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_sysdate)

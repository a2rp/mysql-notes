# Chapter 178 - Find Time Differences with TIMEDIFF

| Previous: [Chapter 177 - Convert Durations to Seconds with TIME_TO_SEC](./177-convert-time-to-seconds.md) | Next: [Chapter 178 - Find Time Differences with TIMEDIFF](./178-find-time-difference-with-timediff.md) |

## Core idea

TIMEDIFF(first, second) subtracts the second temporal value from the first and returns a TIME difference. It accepts TIME or DATETIME expressions.

## Syntax

~~~sql
TIMEDIFF(expression1, expression2)
~~~

## Worked examples

~~~sql
SELECT TIMEDIFF('12:00:00', '10:30:00') AS elapsed;
~~~

**Result:** 01:30:00

~~~sql
SELECT TIMEDIFF('10:00:00', '12:00:00') AS elapsed;
~~~

**Result:** -02:00:00

~~~sql
SELECT TIMEDIFF('2026-05-02 10:00:00', '2026-05-01 09:00:00') AS elapsed;
~~~

**Result:** 25:00:00

~~~sql
SELECT TIMEDIFF('08:00:00.750000', '08:00:00.250000') AS elapsed;
~~~

**Result:** 00:00:00.500000

~~~sql
SELECT TIMEDIFF(NULL, '01:00:00') AS elapsed;
~~~

**Result:** NULL

## Using it in a query

Use the function with a literal while learning, then apply it to a column. When results are grouped by time, keep year and week/month parts together so different calendar years are not accidentally merged.

~~~sql
SELECT TIMEDIFF('12:00:00', '10:30:00') AS elapsed;
~~~

## Common mistakes

Argument order determines the sign. TIMEDIFF() returns a TIME and its result is constrained by the TIME range; it is not appropriate for arbitrarily large date spans. Use TIMESTAMPDIFF(unit, start, end) when a specific whole unit is needed.

## Questions with answers

1. **What is this function for?** TIMEDIFF(first, second) subtracts the second temporal value from the first and returns a TIME difference.
2. **Which format, unit, or calendar rule should I check?** Argument order determines the sign. TIMEDIFF() returns a TIME and its result is constrained by the TIME range; it is not appropriate for arbitrarily large date spans. Use TIMESTAMPDIFF(unit, start, end) when a specific whole unit is needed.
3. **What happens when the input is NULL?** A required NULL argument returns NULL; do not interpret it as a valid date, time, or numeric zero.

## Exercises with solutions

1. **Run a basic example.**

   ~~~sql
   SELECT TIMEDIFF('12:00:00', '10:30:00') AS elapsed;
   ~~~

   **Solution:** The SELECT expression returns the value described in the worked example.

2. **Apply it to a stored temporal column.**

   ~~~sql
   SELECT record_id, TIMEDIFF(temporal_value) AS result
   FROM temporal_records;
   ~~~

   **Solution:** The query calculates a value for each returned row.

3. **Choose a clear handling rule for a boundary case.**

   **Solution:** Specify week modes and time zones explicitly, use complete valid values, and retain date context when a component alone could be ambiguous.

## Coding challenge with solution

**Challenge:** Calculate the duration of each same-day service appointment from start and end times.

~~~sql
SELECT appointment_id,
       TIMEDIFF(ended_at, started_at) AS service_duration
FROM service_appointments;
~~~

**Why it works:** The query uses the function with the correct temporal type and makes date/time boundaries and returned values explicit.

| Previous: [Chapter 177 - Convert Durations to Seconds with TIME_TO_SEC](./177-convert-time-to-seconds.md) | Next: [Chapter 179 - Combine Date and Time with TIMESTAMP](./179-combine-date-and-time-with-timestamp.md) |
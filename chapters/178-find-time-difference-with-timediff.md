# Chapter 178 - Find Time Differences with TIMEDIFF

| Previous: [Chapter 177 - Convert Durations to Seconds with TIME_TO_SEC](./177-convert-time-to-seconds.md) | Next: [Chapter 179 - Combine Date and Time with TIMESTAMP](./179-combine-date-and-time-with-timestamp.md) |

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

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

Argument order determines the sign. TIMEDIFF() returns a TIME and its result is constrained by the TIME range; it is not appropriate for arbitrarily large date spans. Use TIMESTAMPDIFF(unit, start, end) when a specific whole unit is needed.

## Questions with answers

1. **What is this function for?** TIMEDIFF(first, second) subtracts the second temporal value from the first and returns a TIME difference.
2. **Which format, unit, or calendar rule should I check?** Argument order determines the sign. TIMEDIFF() returns a TIME and its result is constrained by the TIME range; it is not appropriate for arbitrarily large date spans. Use TIMESTAMPDIFF(unit, start, end) when a specific whole unit is needed.
3. **What happens when the input is NULL?** A required NULL argument returns NULL; do not interpret it as a valid date, time, or numeric zero.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT TIMEDIFF('12:00:00', '10:30:00') AS elapsed;
   ~~~

   **Solution:** 01:30:00.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT TIMEDIFF('10:00:00', '12:00:00') AS elapsed;
   ~~~

   **Solution:** -02:00:00.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** Argument order determines the sign. TIMEDIFF() returns a TIME and its result is constrained by the TIME range; it is not appropriate for arbitrarily large date spans. Use TIMESTAMPDIFF(unit, start, end) when a specific whole unit is needed. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Calculate the duration of each same-day service appointment from start and end times.

~~~sql
SELECT appointment_id,
       TIMEDIFF(ended_at, started_at) AS service_duration
FROM service_appointments;
~~~

**Why it works:** The query uses the function with the correct temporal type and makes date/time boundaries and returned values explicit.

| Previous: [Chapter 177 - Convert Durations to Seconds with TIME_TO_SEC](./177-convert-time-to-seconds.md) | Next: [Chapter 179 - Combine Date and Time with TIMESTAMP](./179-combine-date-and-time-with-timestamp.md) |
## References

- [TIMEDIFF() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_timediff)

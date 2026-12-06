# Chapter 179 - Combine Date and Time with TIMESTAMP

| Previous: [Chapter 178 - Find Time Differences with TIMEDIFF](./178-find-time-difference-with-timediff.md) | Next: [Chapter 179 - Combine Date and Time with TIMESTAMP](./179-combine-date-and-time-with-timestamp.md) |

## Core idea

TIMESTAMP(date_or_datetime) returns its temporal input as a datetime value. With two arguments, TIMESTAMP(date, time) adds the time expression to the date/datetime.

## Syntax

~~~sql
TIMESTAMP(expression) | TIMESTAMP(date, time)
~~~

## Worked examples

~~~sql
SELECT TIMESTAMP('2026-07-01') AS value;
~~~

**Result:** 2026-07-01 00:00:00

~~~sql
SELECT TIMESTAMP('2026-07-01', '09:30:00') AS scheduled_at;
~~~

**Result:** 2026-07-01 09:30:00

~~~sql
SELECT TIMESTAMP('2026-07-01 23:00:00', '02:00:00') AS later;
~~~

**Result:** 2026-07-02 01:00:00

~~~sql
SELECT TIMESTAMP('2026-07-01', '12:15:30.123456') AS precise_at;
~~~

**Result:** 2026-07-01 12:15:30.123456

~~~sql
SELECT TIMESTAMP(NULL, '09:00:00') AS result;
~~~

**Result:** NULL

## Using it in a query

Use the function with a literal while learning, then apply it to a column. When results are grouped by time, keep year and week/month parts together so different calendar years are not accidentally merged.

~~~sql
SELECT TIMESTAMP('2026-07-01', '09:30:00') AS scheduled_at;
~~~

## Common mistakes

TIMESTAMP(date, time) combines by adding the second value to the first. It does not automatically apply a time-zone conversion. Use timezone-aware application rules when values represent locations with different zones.

## Questions with answers

1. **What is this function for?** TIMESTAMP(date_or_datetime) returns its temporal input as a datetime value.
2. **Which format, unit, or calendar rule should I check?** TIMESTAMP(date, time) combines by adding the second value to the first. It does not automatically apply a time-zone conversion. Use timezone-aware application rules when values represent locations with different zones.
3. **What happens when the input is NULL?** A required NULL argument returns NULL; do not interpret it as a valid date, time, or numeric zero.

## Exercises with solutions

1. **Run a basic example.**

   ~~~sql
   SELECT TIMESTAMP('2026-07-01', '09:30:00') AS scheduled_at;
   ~~~

   **Solution:** The SELECT expression returns the value described in the worked example.

2. **Apply it to a stored temporal column.**

   ~~~sql
   SELECT record_id, TIMESTAMP(temporal_value) AS result
   FROM temporal_records;
   ~~~

   **Solution:** The query calculates a value for each returned row.

3. **Choose a clear handling rule for a boundary case.**

   **Solution:** Specify week modes and time zones explicitly, use complete valid values, and retain date context when a component alone could be ambiguous.

## Coding challenge with solution

**Challenge:** Combine separate service date and opening time columns into one appointment datetime.

~~~sql
SELECT service_id,
       TIMESTAMP(service_date, opening_time) AS opens_at
FROM service_schedule;
~~~

**Why it works:** The query uses the function with the correct temporal type and makes date/time boundaries and returned values explicit.

| Previous: [Chapter 178 - Find Time Differences with TIMEDIFF](./178-find-time-difference-with-timediff.md) | Next: [Chapter 180 - Convert Dates to Day Numbers with TO_DAYS](./180-convert-dates-to-day-numbers-with-to-days.md) |
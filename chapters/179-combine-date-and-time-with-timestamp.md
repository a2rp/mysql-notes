# Chapter 179 - Combine Date and Time with TIMESTAMP

| Previous: [Chapter 178 - Find Time Differences with TIMEDIFF](./178-find-time-difference-with-timediff.md) | Next: [Chapter 180 - Convert Dates to Day Numbers with TO_DAYS](./180-convert-dates-to-day-numbers-with-to-days.md) |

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

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

TIMESTAMP(date, time) combines by adding the second value to the first. It does not automatically apply a time-zone conversion. Use timezone-aware application rules when values represent locations with different zones.

## Questions with answers

1. **What is this function for?** TIMESTAMP(date_or_datetime) returns its temporal input as a datetime value.
2. **Which format, unit, or calendar rule should I check?** TIMESTAMP(date, time) combines by adding the second value to the first. It does not automatically apply a time-zone conversion. Use timezone-aware application rules when values represent locations with different zones.
3. **What happens when the input is NULL?** A required NULL argument returns NULL; do not interpret it as a valid date, time, or numeric zero.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT TIMESTAMP('2026-07-01') AS value;
   ~~~

   **Solution:** 2026-07-01 00:00:00.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT TIMESTAMP('2026-07-01', '09:30:00') AS scheduled_at;
   ~~~

   **Solution:** 2026-07-01 09:30:00.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** TIMESTAMP(date, time) combines by adding the second value to the first. It does not automatically apply a time-zone conversion. Use timezone-aware application rules when values represent locations with different zones. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Combine separate service date and opening time columns into one appointment datetime.

~~~sql
SELECT service_id,
       TIMESTAMP(service_date, opening_time) AS opens_at
FROM service_schedule;
~~~

**Why it works:** The query uses the function with the correct temporal type and makes date/time boundaries and returned values explicit.

| Previous: [Chapter 178 - Find Time Differences with TIMEDIFF](./178-find-time-difference-with-timediff.md) | Next: [Chapter 180 - Convert Dates to Day Numbers with TO_DAYS](./180-convert-dates-to-day-numbers-with-to-days.md) |
## References

- [TIMESTAMP() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_timestamp)

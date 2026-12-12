# Chapter 160 - Build a Time with MAKETIME

| Previous: [Chapter 159 - Build a Date with MAKEDATE](./159-build-date-from-year-and-day-with-makedate.md) | Next: [Chapter 161 - Extract Microseconds with MICROSECOND](./161-extract-microseconds-with-microsecond.md) |

## Core idea

MAKETIME(hour, minute, second) constructs a TIME value. The seconds argument can include a fractional part for fractional-second precision.

## Syntax

~~~sql
MAKETIME(hour, minute, second)
~~~

## Worked examples

~~~sql
SELECT MAKETIME(8, 5, 0) AS result;
~~~

**Result:** 08:05:00

~~~sql
SELECT MAKETIME(17, 45, 30) AS result;
~~~

**Result:** 17:45:30

~~~sql
SELECT MAKETIME(1, 2, 3.456) AS result;
~~~

**Result:** 01:02:03.456000

~~~sql
SELECT MAKETIME(25, 0, 0) AS result;
~~~

**Result:** 25:00:00 as an elapsed-time style value

~~~sql
SELECT MAKETIME(8, 5, 0.25) AS result;
~~~

**Result:** 08:05:00.250000; fractional seconds are preserved

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

TIME can represent durations beyond a daily clock range. If the values describe a time of day, validate hours, minutes, and seconds against your business rules before constructing it.

## Questions with answers

1. **What does this function return?** MAKETIME(hour, minute, second) constructs a TIME value.
2. **What calendar, clock, or output detail matters?** TIME can represent durations beyond a daily clock range. If the values describe a time of day, validate hours, minutes, and seconds against your business rules before constructing it.
3. **How does it handle a missing argument?** A NULL temporal input generally produces NULL; keep that distinct from zero or an incomplete date.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT MAKETIME(8, 5, 0) AS result;
   ~~~

   **Solution:** 08:05:00.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT MAKETIME(17, 45, 30) AS result;
   ~~~

   **Solution:** 17:45:30.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** TIME can represent durations beyond a daily clock range. If the values describe a time of day, validate hours, minutes, and seconds against your business rules before constructing it. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Build a schedule TIME from separate hour and minute columns and return rows with valid clock components.

~~~sql
SELECT shift_id, MAKETIME(start_hour, start_minute, 0) AS start_time
FROM shifts
WHERE start_hour BETWEEN 0 AND 23
  AND start_minute BETWEEN 0 AND 59;
~~~

**Why it works:** The query applies the temporal function to the right input and makes the returned component or timestamp clear.

| Previous: [Chapter 159 - Build a Date with MAKEDATE](./159-build-date-from-year-and-day-with-makedate.md) | Next: [Chapter 161 - Extract Microseconds with MICROSECOND](./161-extract-microseconds-with-microsecond.md) |
## References

- [MAKETIME() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_maketime)

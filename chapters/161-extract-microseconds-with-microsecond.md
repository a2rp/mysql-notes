# Chapter 161 - Extract Microseconds with MICROSECOND

| Previous: [Chapter 160 - Build a Time with MAKETIME](./160-build-time-with-maketime.md) | Next: [Chapter 162 - Extract Minutes with MINUTE](./162-extract-minute-with-minute.md) |

## Core idea

MICROSECOND(time_expression) returns the fractional-second component as an integer from 0 through 999999. It returns zero when the value has no fractional seconds.

## Syntax

~~~sql
MICROSECOND(time_expression)
~~~

## Worked examples

~~~sql
SELECT MICROSECOND('12:30:45.123456') AS fraction;
~~~

**Result:** 123456

~~~sql
SELECT MICROSECOND('12:30:45.500000') AS fraction;
~~~

**Result:** 500000

~~~sql
SELECT MICROSECOND('12:30:45') AS fraction;
~~~

**Result:** 0

~~~sql
SELECT MICROSECOND('2026-05-01 12:30:45.000007') AS fraction;
~~~

**Result:** 7

~~~sql
SELECT MICROSECOND(NULL) AS fraction;
~~~

**Result:** NULL

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

The result is the six-digit microsecond component as an integer; it is not a decimal number of seconds. Store fractional seconds in a temporal column declared with an appropriate precision.

## Questions with answers

1. **What does this function return?** MICROSECOND(time_expression) returns the fractional-second component as an integer from 0 through 999999.
2. **What calendar, clock, or output detail matters?** The result is the six-digit microsecond component as an integer; it is not a decimal number of seconds. Store fractional seconds in a temporal column declared with an appropriate precision.
3. **How does it handle a missing argument?** A NULL temporal input generally produces NULL; keep that distinct from zero or an incomplete date.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT MICROSECOND('12:30:45.123456') AS fraction;
   ~~~

   **Solution:** 123456.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT MICROSECOND('12:30:45.500000') AS fraction;
   ~~~

   **Solution:** 500000.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** The result is the six-digit microsecond component as an integer; it is not a decimal number of seconds. Store fractional seconds in a temporal column declared with an appropriate precision. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Find sensor samples whose timestamp has a non-zero fractional-second component.

~~~sql
SELECT sample_id, captured_at,
       MICROSECOND(captured_at) AS microsecond_part
FROM sensor_samples
WHERE MICROSECOND(captured_at) > 0;
~~~

**Why it works:** The query applies the temporal function to the right input and makes the returned component or timestamp clear.

| Previous: [Chapter 160 - Build a Time with MAKETIME](./160-build-time-with-maketime.md) | Next: [Chapter 162 - Extract Minutes with MINUTE](./162-extract-minute-with-minute.md) |
## References

- [MICROSECOND() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_microsecond)

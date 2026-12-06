# Chapter 161 - Extract Microseconds with MICROSECOND

| Previous: [Chapter 160 - Build a Time with MAKETIME](./160-build-time-with-maketime.md) | Next: [Chapter 161 - Extract Microseconds with MICROSECOND](./161-extract-microseconds-with-microsecond.md) |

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

## Using it with stored values

Apply the function to a temporal column to calculate a result for each row. Use aliases that distinguish numeric parts, display strings, dates, and times.

~~~sql
SELECT record_id, MICROSECOND(date_value) AS calculated_value
FROM date_records;
~~~

## Common mistakes

The result is the six-digit microsecond component as an integer; it is not a decimal number of seconds. Store fractional seconds in a temporal column declared with an appropriate precision.

## Questions with answers

1. **What does this function return?** MICROSECOND(time_expression) returns the fractional-second component as an integer from 0 through 999999.
2. **What calendar, clock, or output detail matters?** The result is the six-digit microsecond component as an integer; it is not a decimal number of seconds. Store fractional seconds in a temporal column declared with an appropriate precision.
3. **How does it handle a missing argument?** A NULL temporal input generally produces NULL; keep that distinct from zero or an incomplete date.

## Exercises with solutions

1. **Try a literal value.**

   ~~~sql
   SELECT MICROSECOND('2026-05-15') AS result;
   ~~~

   **Solution:** The output column `result` contains the function's calculated value.

2. **Apply it to a table.**

   ~~~sql
   SELECT record_id, MICROSECOND(date_value) AS result
   FROM date_records;
   ~~~

   **Solution:** Each row's value is calculated independently.

3. **Explain one boundary case.**

   **Solution:** Apply the valid range, locale, precision, time-zone, or alias rule stated above; do not assume date and time functions all interpret values identically.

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
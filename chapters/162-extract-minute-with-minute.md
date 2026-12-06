# Chapter 162 - Extract Minutes with MINUTE

| Previous: [Chapter 161 - Extract Microseconds with MICROSECOND](./161-extract-microseconds-with-microsecond.md) | Next: [Chapter 162 - Extract Minutes with MINUTE](./162-extract-minute-with-minute.md) |

## Core idea

MINUTE(time_expression) returns the minute component, from 0 through 59. It works with TIME and datetime values.

## Syntax

~~~sql
MINUTE(time_expression)
~~~

## Worked examples

~~~sql
SELECT MINUTE('08:42:09') AS minute_value;
~~~

**Result:** 42

~~~sql
SELECT MINUTE('2026-05-01 08:05:00') AS minute_value;
~~~

**Result:** 5

~~~sql
SELECT MINUTE('36:10:00') AS minute_value;
~~~

**Result:** 10

~~~sql
SELECT MINUTE('00:00:00') AS minute_value;
~~~

**Result:** 0

~~~sql
SELECT MINUTE(NULL) AS minute_value;
~~~

**Result:** NULL

## Using it with stored values

Apply the function to a temporal column to calculate a result for each row. Use aliases that distinguish numeric parts, display strings, dates, and times.

~~~sql
SELECT record_id, MINUTE(date_value) AS calculated_value
FROM date_records;
~~~

## Common mistakes

MINUTE() returns only the minute component, not total elapsed minutes. For total duration, convert with TIME_TO_SEC() and divide. For formatting, use TIME_FORMAT().

## Questions with answers

1. **What does this function return?** MINUTE(time_expression) returns the minute component, from 0 through 59.
2. **What calendar, clock, or output detail matters?** MINUTE() returns only the minute component, not total elapsed minutes. For total duration, convert with TIME_TO_SEC() and divide. For formatting, use TIME_FORMAT().
3. **How does it handle a missing argument?** A NULL temporal input generally produces NULL; keep that distinct from zero or an incomplete date.

## Exercises with solutions

1. **Try a literal value.**

   ~~~sql
   SELECT MINUTE('2026-05-15') AS result;
   ~~~

   **Solution:** The output column `result` contains the function's calculated value.

2. **Apply it to a table.**

   ~~~sql
   SELECT record_id, MINUTE(date_value) AS result
   FROM date_records;
   ~~~

   **Solution:** Each row's value is calculated independently.

3. **Explain one boundary case.**

   **Solution:** Apply the valid range, locale, precision, time-zone, or alias rule stated above; do not assume date and time functions all interpret values identically.

## Coding challenge with solution

**Challenge:** Find meetings that start in the first 10 minutes of any hour.

~~~sql
SELECT meeting_id, starts_at
FROM meetings
WHERE MINUTE(starts_at) < 10;
~~~

**Why it works:** The query applies the temporal function to the right input and makes the returned component or timestamp clear.

| Previous: [Chapter 161 - Extract Microseconds with MICROSECOND](./161-extract-microseconds-with-microsecond.md) | Next: [Chapter 163 - Extract a Month Number with MONTH](./163-extract-month-number-with-month.md) |
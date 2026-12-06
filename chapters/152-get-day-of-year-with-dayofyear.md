# Chapter 152 - Get the Day of the Year

| Previous: [Chapter 151 - Get a Sunday-First Weekday Number](./151-get-sunday-first-weekday-number.md) | Next: [Chapter 152 - Get the Day of the Year](./152-get-day-of-year-with-dayofyear.md) |

## Core idea

DAYOFYEAR(date) returns the ordinal day within a calendar year, from 1 through 365 or 366 in a leap year.

## Syntax

~~~sql
DAYOFYEAR(date)
~~~

## Worked examples

~~~sql
SELECT DAYOFYEAR('2026-01-01') AS ordinal_day;
~~~

**Result:** 1

~~~sql
SELECT DAYOFYEAR('2026-12-31') AS ordinal_day;
~~~

**Result:** 365

~~~sql
SELECT DAYOFYEAR('2024-12-31') AS ordinal_day;
~~~

**Result:** 366 because 2024 is a leap year

~~~sql
SELECT DAYOFYEAR(event_date) AS ordinal_day FROM events;
~~~

**Result:** Ordinal day per event

~~~sql
SELECT DAYOFYEAR(NULL) AS ordinal_day;
~~~

**Result:** NULL

## Using it with stored values

A date or time function can be applied to a literal or a column. Name computed outputs by their purpose so a report is readable.

~~~sql
SELECT record_id, DAYOFYEAR(date_value) AS computed_value
FROM date_records;
~~~

## Common mistakes

This is a one-based day count within the year. Leap years have 366 days. It is different from a week number and from a day-of-month value.

## Questions with answers

1. **What does this function do?** DAYOFYEAR(date) returns the ordinal day within a calendar year, from 1 through 365 or 366 in a leap year.
2. **Which input detail should I check?** This is a one-based day count within the year. Leap years have 366 days. It is different from a week number and from a day-of-month value.
3. **What happens for NULL input?** A required NULL argument normally gives a NULL result; keep that distinct from a genuine zero date or time.

## Exercises with solutions

1. **Try the function on one literal.**

   ~~~sql
   SELECT DAYOFYEAR('2026-05-20') AS result;
   ~~~

   **Solution:** The query returns the computed value in a column named `result`.

2. **Apply it to a column.**

   ~~~sql
   SELECT record_id, DAYOFYEAR(date_value) AS result
   FROM date_records;
   ~~~

   **Solution:** Each row gets an output calculated from its own stored value.

3. **Use the function safely around boundaries or missing data.**

   **Solution:** Preserve NULLs unless a fallback is intentional, and use complete valid date/time values for calculations that require them.

## Coding challenge with solution

**Challenge:** Return the elapsed day number for each observation and identify observations from the year's final day.

~~~sql
SELECT observation_id, observed_on,
       DAYOFYEAR(observed_on) AS ordinal_day,
       CASE WHEN DAYOFYEAR(observed_on) = 366 OR
                 (DAYOFYEAR(observed_on) = 365 AND MONTH(observed_on) = 12 AND DAY(observed_on) = 31)
            THEN 'year end' ELSE 'in year' END AS position
FROM observations;
~~~

**Why it works:** The query applies the function to the correct value, communicates the output with a clear alias, and respects calendar or clock semantics.

| Previous: [Chapter 151 - Get a Sunday-First Weekday Number](./151-get-sunday-first-weekday-number.md) | Next: [Chapter 153 - Extract Date Parts with EXTRACT](./153-extract-date-parts-with-extract.md) |
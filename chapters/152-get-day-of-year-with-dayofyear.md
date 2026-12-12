# Chapter 152 - Get the Day of the Year

| Previous: [Chapter 151 - Get a Sunday-First Weekday Number](./151-get-sunday-first-weekday-number.md) | Next: [Chapter 153 - Extract Date Parts with EXTRACT](./153-extract-date-parts-with-extract.md) |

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

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

This is a one-based day count within the year. Leap years have 366 days. It is different from a week number and from a day-of-month value.

## Questions with answers

1. **What does this function do?** DAYOFYEAR(date) returns the ordinal day within a calendar year, from 1 through 365 or 366 in a leap year.
2. **Which input detail should I check?** This is a one-based day count within the year. Leap years have 366 days. It is different from a week number and from a day-of-month value.
3. **What happens for NULL input?** A required NULL argument normally gives a NULL result; keep that distinct from a genuine zero date or time.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT DAYOFYEAR('2026-01-01') AS ordinal_day;
   ~~~

   **Solution:** 1.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT DAYOFYEAR('2026-12-31') AS ordinal_day;
   ~~~

   **Solution:** 365.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** This is a one-based day count within the year. Leap years have 366 days. It is different from a week number and from a day-of-month value. Keep NULL and invalid values distinct from valid zero values.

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
## References

- [DAYOFYEAR() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_dayofyear)

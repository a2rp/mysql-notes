# Chapter 159 - Build a Date with MAKEDATE

| Previous: [Chapter 158 - Use LOCALTIMESTAMP as a Current Time Alias](./158-use-localtimestamp-as-current-timestamp-alias.md) | Next: [Chapter 159 - Build a Date with MAKEDATE](./159-build-date-from-year-and-day-with-makedate.md) |

## Core idea

MAKEDATE(year, day_of_year) constructs a date from a year and a one-based day number within that year. Leap years allow day 366.

## Syntax

~~~sql
MAKEDATE(year, day_of_year)
~~~

## Worked examples

~~~sql
SELECT MAKEDATE(2026, 1) AS result;
~~~

**Result:** 2026-01-01

~~~sql
SELECT MAKEDATE(2026, 60) AS result;
~~~

**Result:** 2026-03-01 because 2026 is not a leap year

~~~sql
SELECT MAKEDATE(2024, 60) AS result;
~~~

**Result:** 2024-02-29 because 2024 is a leap year

~~~sql
SELECT MAKEDATE(2024, 366) AS result;
~~~

**Result:** 2024-12-31

~~~sql
SELECT MAKEDATE(2026, 0) AS result;
~~~

**Result:** NULL or an invalid result; day-of-year should start at 1

## Using it with stored values

Apply the function to a temporal column to calculate a result for each row. Use aliases that distinguish numeric parts, display strings, dates, and times.

~~~sql
SELECT record_id, MAKEDATE(date_value) AS calculated_value
FROM date_records;
~~~

## Common mistakes

The day number starts at 1, not 0. Day 366 is valid only in a leap year. Validate imported year/day values before constructing dates.

## Questions with answers

1. **What does this function return?** MAKEDATE(year, day_of_year) constructs a date from a year and a one-based day number within that year.
2. **What calendar, clock, or output detail matters?** The day number starts at 1, not 0. Day 366 is valid only in a leap year. Validate imported year/day values before constructing dates.
3. **How does it handle a missing argument?** A NULL temporal input generally produces NULL; keep that distinct from zero or an incomplete date.

## Exercises with solutions

1. **Try a literal value.**

   ~~~sql
   SELECT MAKEDATE('2026-05-15') AS result;
   ~~~

   **Solution:** The output column `result` contains the function's calculated value.

2. **Apply it to a table.**

   ~~~sql
   SELECT record_id, MAKEDATE(date_value) AS result
   FROM date_records;
   ~~~

   **Solution:** Each row's value is calculated independently.

3. **Explain one boundary case.**

   **Solution:** Apply the valid range, locale, precision, time-zone, or alias rule stated above; do not assume date and time functions all interpret values identically.

## Coding challenge with solution

**Challenge:** Convert each record's year and ordinal day into a calendar date, keeping only valid day numbers.

~~~sql
SELECT record_id, MAKEDATE(year_number, ordinal_day) AS calendar_date
FROM ordinal_dates
WHERE ordinal_day BETWEEN 1 AND 366;
~~~

**Why it works:** The query applies the temporal function to the right input and makes the returned component or timestamp clear.

| Previous: [Chapter 158 - Use LOCALTIMESTAMP as a Current Time Alias](./158-use-localtimestamp-as-current-timestamp-alias.md) | Next: [Chapter 160 - Build a Time with MAKETIME](./160-build-time-with-maketime.md) |
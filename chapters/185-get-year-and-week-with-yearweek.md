# Chapter 185 - Get Week-Year with YEARWEEK

| Previous: [Chapter 184 - Extract a Year with YEAR](./184-extract-year-with-year.md) | Next: [All chapters](./) |

## Core idea

YEARWEEK(date, mode) returns a combined year and week number. The mode determines week boundaries and can assign dates near New Year to the preceding or following week-year.

## Syntax

~~~sql
YEARWEEK(date [, mode])
~~~

## Worked examples

~~~sql
SELECT YEARWEEK('2026-01-01', 3) AS week_year;
~~~

**Result:** 202601

~~~sql
SELECT YEARWEEK('2026-12-31', 3) AS week_year;
~~~

**Result:** 202653

~~~sql
SELECT YEARWEEK('2025-12-29', 3) AS week_year;
~~~

**Result:** 202601 under Monday-first ISO-style rules

~~~sql
SELECT YEARWEEK('2026-01-01', 0) AS mode_zero;
~~~

**Result:** Combined year/week using mode 0

~~~sql
SELECT YEARWEEK(NULL, 3) AS week_year;
~~~

**Result:** NULL

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

Specify a mode to make the first weekday and week-1 rule explicit. YEARWEEK() is preferable to concatenating YEAR(date) with WEEK(date) because the week-year can differ from the calendar year around New Year.

## Questions with answers

1. **What is this function for?** YEARWEEK(date, mode) returns a combined year and week number.
2. **Which format, unit, or calendar rule should I check?** Specify a mode to make the first weekday and week-1 rule explicit. YEARWEEK() is preferable to concatenating YEAR(date) with WEEK(date) because the week-year can differ from the calendar year around New Year.
3. **What happens when the input is NULL?** A required NULL argument returns NULL; do not interpret it as a valid date, time, or numeric zero.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT YEARWEEK('2026-01-01', 3) AS week_year;
   ~~~

   **Solution:** 202601.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT YEARWEEK('2026-12-31', 3) AS week_year;
   ~~~

   **Solution:** 202653.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** Specify a mode to make the first weekday and week-1 rule explicit. YEARWEEK() is preferable to concatenating YEAR(date) with WEEK(date) because the week-year can differ from the calendar year around New Year. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Count shipments by ISO-style week-year.

~~~sql
SELECT YEARWEEK(shipped_at, 3) AS week_year,
       COUNT(*) AS shipments
FROM shipments
WHERE shipped_at IS NOT NULL
GROUP BY YEARWEEK(shipped_at, 3)
ORDER BY week_year;
~~~

**Why it works:** The query uses the function with the correct temporal type and makes date/time boundaries and returned values explicit.

| Previous: [Chapter 184 - Extract a Year with YEAR](./184-extract-year-with-year.md) | Next: [All chapters](./) |
## References

- [YEARWEEK() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_yearweek)

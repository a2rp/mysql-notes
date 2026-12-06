# Chapter 185 - Get Week-Year with YEARWEEK

| Previous: [Chapter 184 - Extract a Year with YEAR](./184-extract-year-with-year.md) | Next: [Chapter 185 - Get Week-Year with YEARWEEK](./185-get-year-and-week-with-yearweek.md) |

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

## Using it in a query

Use the function with a literal while learning, then apply it to a column. When results are grouped by time, keep year and week/month parts together so different calendar years are not accidentally merged.

~~~sql
SELECT YEARWEEK('2026-01-01', 3) AS week_year;
~~~

## Common mistakes

Specify a mode to make the first weekday and week-1 rule explicit. YEARWEEK() is preferable to concatenating YEAR(date) with WEEK(date) because the week-year can differ from the calendar year around New Year.

## Questions with answers

1. **What is this function for?** YEARWEEK(date, mode) returns a combined year and week number.
2. **Which format, unit, or calendar rule should I check?** Specify a mode to make the first weekday and week-1 rule explicit. YEARWEEK() is preferable to concatenating YEAR(date) with WEEK(date) because the week-year can differ from the calendar year around New Year.
3. **What happens when the input is NULL?** A required NULL argument returns NULL; do not interpret it as a valid date, time, or numeric zero.

## Exercises with solutions

1. **Run a basic example.**

   ~~~sql
   SELECT YEARWEEK('2026-01-01', 3) AS week_year;
   ~~~

   **Solution:** The SELECT expression returns the value described in the worked example.

2. **Apply it to a stored temporal column.**

   ~~~sql
   SELECT record_id, YEARWEEK(temporal_value) AS result
   FROM temporal_records;
   ~~~

   **Solution:** The query calculates a value for each returned row.

3. **Choose a clear handling rule for a boundary case.**

   **Solution:** Specify week modes and time zones explicitly, use complete valid values, and retain date context when a component alone could be ambiguous.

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
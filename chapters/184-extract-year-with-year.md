# Chapter 184 - Extract a Year with YEAR

| Previous: [Chapter 183 - Get a Calendar Week with WEEKOFYEAR](./183-get-week-number-with-weekofyear.md) | Next: [Chapter 184 - Extract a Year with YEAR](./184-extract-year-with-year.md) |

## Core idea

YEAR(date) returns the year component as a number. It is often used to filter or group records by calendar year.

## Syntax

~~~sql
YEAR(date)
~~~

## Worked examples

~~~sql
SELECT YEAR('2026-07-15') AS year_number;
~~~

**Result:** 2026

~~~sql
SELECT YEAR(CURRENT_DATE) AS this_year;
~~~

**Result:** Current session year

~~~sql
SELECT YEAR(created_at) AS year_number, COUNT(*) AS record_count FROM records GROUP BY YEAR(created_at);
~~~

**Result:** Counts per calendar year

~~~sql
SELECT YEAR('2026-07-15 18:30:00') AS year_number;
~~~

**Result:** 2026

~~~sql
SELECT YEAR(NULL) AS year_number;
~~~

**Result:** NULL

## Using it in a query

Use the function with a literal while learning, then apply it to a column. When results are grouped by time, keep year and week/month parts together so different calendar years are not accidentally merged.

~~~sql
SELECT YEAR('2026-07-15') AS year_number;
~~~

## Common mistakes

YEAR() returns the calendar year, not a fiscal year or week-year. Use YEARWEEK() for week-based reporting and explicit calendar logic for fiscal years.

## Questions with answers

1. **What is this function for?** YEAR(date) returns the year component as a number.
2. **Which format, unit, or calendar rule should I check?** YEAR() returns the calendar year, not a fiscal year or week-year. Use YEARWEEK() for week-based reporting and explicit calendar logic for fiscal years.
3. **What happens when the input is NULL?** A required NULL argument returns NULL; do not interpret it as a valid date, time, or numeric zero.

## Exercises with solutions

1. **Run a basic example.**

   ~~~sql
   SELECT YEAR('2026-07-15') AS year_number;
   ~~~

   **Solution:** The SELECT expression returns the value described in the worked example.

2. **Apply it to a stored temporal column.**

   ~~~sql
   SELECT record_id, YEAR(temporal_value) AS result
   FROM temporal_records;
   ~~~

   **Solution:** The query calculates a value for each returned row.

3. **Choose a clear handling rule for a boundary case.**

   **Solution:** Specify week modes and time zones explicitly, use complete valid values, and retain date context when a component alone could be ambiguous.

## Coding challenge with solution

**Challenge:** Return all purchases made in the previous calendar year.

~~~sql
SELECT purchase_id, purchased_at, total
FROM purchases
WHERE purchased_at >= MAKEDATE(YEAR(CURRENT_DATE) - 1, 1)
  AND purchased_at < MAKEDATE(YEAR(CURRENT_DATE), 1);
~~~

**Why it works:** The query uses the function with the correct temporal type and makes date/time boundaries and returned values explicit.

| Previous: [Chapter 183 - Get a Calendar Week with WEEKOFYEAR](./183-get-week-number-with-weekofyear.md) | Next: [Chapter 185 - Get Week-Year with YEARWEEK](./185-get-year-and-week-with-yearweek.md) |
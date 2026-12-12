# Chapter 183 - Get a Calendar Week with WEEKOFYEAR

| Previous: [Chapter 182 - Get a Monday-First Weekday Index with WEEKDAY](./182-get-monday-first-weekday-index.md) | Next: [Chapter 184 - Extract a Year with YEAR](./184-extract-year-with-year.md) |

## Core idea

WEEKOFYEAR(date) returns a week number from 1 through 53 using Monday as the first day of the week. It is equivalent to WEEK(date, 3).

## Syntax

~~~sql
WEEKOFYEAR(date)
~~~

## Worked examples

~~~sql
SELECT WEEKOFYEAR('2026-01-01') AS week_number;
~~~

**Result:** 1

~~~sql
SELECT WEEKOFYEAR('2026-06-08') AS week_number;
~~~

**Result:** 24

~~~sql
SELECT WEEKOFYEAR('2026-12-31') AS week_number;
~~~

**Result:** 53

~~~sql
SELECT WEEKOFYEAR('2025-01-01') AS week_number;
~~~

**Result:** 1

~~~sql
SELECT WEEKOFYEAR(NULL) AS week_number;
~~~

**Result:** NULL

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

A week number alone does not identify a year. Dates near New Year may belong to the adjacent week-year, so pair this value with YEARWEEK(date, 3) when grouping across years.

## Questions with answers

1. **What is this function for?** WEEKOFYEAR(date) returns a week number from 1 through 53 using Monday as the first day of the week.
2. **Which format, unit, or calendar rule should I check?** A week number alone does not identify a year. Dates near New Year may belong to the adjacent week-year, so pair this value with YEARWEEK(date, 3) when grouping across years.
3. **What happens when the input is NULL?** A required NULL argument returns NULL; do not interpret it as a valid date, time, or numeric zero.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT WEEKOFYEAR('2026-01-01') AS week_number;
   ~~~

   **Solution:** 1.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT WEEKOFYEAR('2026-06-08') AS week_number;
   ~~~

   **Solution:** 24.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** A week number alone does not identify a year. Dates near New Year may belong to the adjacent week-year, so pair this value with YEARWEEK(date, 3) when grouping across years. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Count completed tasks by Monday-first calendar week and week-year.

~~~sql
SELECT YEARWEEK(completed_at, 3) AS week_year,
       COUNT(*) AS completed_count
FROM tasks
WHERE completed_at IS NOT NULL
GROUP BY YEARWEEK(completed_at, 3)
ORDER BY week_year;
~~~

**Why it works:** The query uses the function with the correct temporal type and makes date/time boundaries and returned values explicit.

| Previous: [Chapter 182 - Get a Monday-First Weekday Index with WEEKDAY](./182-get-monday-first-weekday-index.md) | Next: [Chapter 184 - Extract a Year with YEAR](./184-extract-year-with-year.md) |
## References

- [WEEKOFYEAR() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_weekofyear)

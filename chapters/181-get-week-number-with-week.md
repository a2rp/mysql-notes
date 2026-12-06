# Chapter 181 - Get a Week Number with WEEK

| Previous: [Chapter 180 - Convert Dates to Day Numbers with TO_DAYS](./180-convert-dates-to-day-numbers-with-to-days.md) | Next: [Chapter 181 - Get a Week Number with WEEK](./181-get-week-number-with-week.md) |

## Core idea

WEEK(date, mode) returns a week number. Its mode controls the first weekday and whether week numbering can start at 0 or follows the rule that week 1 has a minimum number of days.

## Syntax

~~~sql
WEEK(date [, mode])
~~~

## Worked examples

~~~sql
SELECT WEEK('2026-01-01', 3) AS week_number;
~~~

**Result:** 1 under Monday-first mode 3

~~~sql
SELECT WEEK('2026-01-04', 3) AS week_number;
~~~

**Result:** 1

~~~sql
SELECT WEEK('2026-01-05', 3) AS week_number;
~~~

**Result:** 2

~~~sql
SELECT WEEK('2026-01-01', 0) AS mode_zero_week;
~~~

**Result:** Week number using mode 0 rules

~~~sql
SELECT WEEK(NULL, 3) AS week_number;
~~~

**Result:** NULL

## Using it in a query

Use the function with a literal while learning, then apply it to a column. When results are grouped by time, keep year and week/month parts together so different calendar years are not accidentally merged.

~~~sql
SELECT WEEK('2026-01-01', 3) AS week_number;
~~~

## Common mistakes

Always choose a mode explicitly for predictable reports. Different modes define Sunday/Monday starts and week 1 differently. Pair the week number with YEARWEEK() or the correct week-year so dates near New Year are not assigned to the wrong year.

## Questions with answers

1. **What is this function for?** WEEK(date, mode) returns a week number.
2. **Which format, unit, or calendar rule should I check?** Always choose a mode explicitly for predictable reports. Different modes define Sunday/Monday starts and week 1 differently. Pair the week number with YEARWEEK() or the correct week-year so dates near New Year are not assigned to the wrong year.
3. **What happens when the input is NULL?** A required NULL argument returns NULL; do not interpret it as a valid date, time, or numeric zero.

## Exercises with solutions

1. **Run a basic example.**

   ~~~sql
   SELECT WEEK('2026-01-01', 3) AS week_number;
   ~~~

   **Solution:** The SELECT expression returns the value described in the worked example.

2. **Apply it to a stored temporal column.**

   ~~~sql
   SELECT record_id, WEEK(temporal_value) AS result
   FROM temporal_records;
   ~~~

   **Solution:** The query calculates a value for each returned row.

3. **Choose a clear handling rule for a boundary case.**

   **Solution:** Specify week modes and time zones explicitly, use complete valid values, and retain date context when a component alone could be ambiguous.

## Coding challenge with solution

**Challenge:** Count orders per ISO-style Monday-first week, including the week-year in the grouping.

~~~sql
SELECT YEARWEEK(ordered_at, 3) AS week_year,
       COUNT(*) AS order_count
FROM orders
GROUP BY YEARWEEK(ordered_at, 3)
ORDER BY week_year;
~~~

**Why it works:** The query uses the function with the correct temporal type and makes date/time boundaries and returned values explicit.

| Previous: [Chapter 180 - Convert Dates to Day Numbers with TO_DAYS](./180-convert-dates-to-day-numbers-with-to-days.md) | Next: [Chapter 182 - Get a Monday-First Weekday Index with WEEKDAY](./182-get-monday-first-weekday-index.md) |
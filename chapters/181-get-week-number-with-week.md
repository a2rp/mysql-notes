# Chapter 181 - Get a Week Number with WEEK

| Previous: [Chapter 180 - Convert Dates to Day Numbers with TO_DAYS](./180-convert-dates-to-day-numbers-with-to-days.md) | Next: [Chapter 182 - Get a Monday-First Weekday Index with WEEKDAY](./182-get-monday-first-weekday-index.md) |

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

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

Always choose a mode explicitly for predictable reports. Different modes define Sunday/Monday starts and week 1 differently. Pair the week number with YEARWEEK() or the correct week-year so dates near New Year are not assigned to the wrong year.

## Questions with answers

1. **What is this function for?** WEEK(date, mode) returns a week number.
2. **Which format, unit, or calendar rule should I check?** Always choose a mode explicitly for predictable reports. Different modes define Sunday/Monday starts and week 1 differently. Pair the week number with YEARWEEK() or the correct week-year so dates near New Year are not assigned to the wrong year.
3. **What happens when the input is NULL?** A required NULL argument returns NULL; do not interpret it as a valid date, time, or numeric zero.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT WEEK('2026-01-01', 3) AS week_number;
   ~~~

   **Solution:** 1 under Monday-first mode 3.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT WEEK('2026-01-04', 3) AS week_number;
   ~~~

   **Solution:** 1.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** Always choose a mode explicitly for predictable reports. Different modes define Sunday/Monday starts and week 1 differently. Pair the week number with YEARWEEK() or the correct week-year so dates near New Year are not assigned to the wrong year. Keep NULL and invalid values distinct from valid zero values.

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
## References

- [WEEK() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_week)

# Chapter 184 - Extract a Year with YEAR

| Previous: [Chapter 183 - Get a Calendar Week with WEEKOFYEAR](./183-get-week-number-with-weekofyear.md) | Next: [Chapter 185 - Get Week-Year with YEARWEEK](./185-get-year-and-week-with-yearweek.md) |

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

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

YEAR() returns the calendar year, not a fiscal year or week-year. Use YEARWEEK() for week-based reporting and explicit calendar logic for fiscal years.

## Questions with answers

1. **What is this function for?** YEAR(date) returns the year component as a number.
2. **Which format, unit, or calendar rule should I check?** YEAR() returns the calendar year, not a fiscal year or week-year. Use YEARWEEK() for week-based reporting and explicit calendar logic for fiscal years.
3. **What happens when the input is NULL?** A required NULL argument returns NULL; do not interpret it as a valid date, time, or numeric zero.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT YEAR('2026-07-15') AS year_number;
   ~~~

   **Solution:** 2026.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT YEAR(CURRENT_DATE) AS this_year;
   ~~~

   **Solution:** Current session year.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** YEAR() returns the calendar year, not a fiscal year or week-year. Use YEARWEEK() for week-based reporting and explicit calendar logic for fiscal years. Keep NULL and invalid values distinct from valid zero values.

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
## References

- [YEAR() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_year)

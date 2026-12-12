# Chapter 145 - Add Date Intervals with DATE_ADD

| Previous: [Chapter 144 - Calculate Day Differences with DATEDIFF](./144-calculate-day-differences-with-datediff.md) | Next: [Chapter 146 - Format Dates for Display with DATE_FORMAT](./146-format-dates-with-date-format.md) |

## Core idea

DATE_ADD(date, INTERVAL amount unit) adds a calendar interval to a date or datetime. The unit is written as an SQL keyword such as DAY, MONTH, YEAR, HOUR, or a supported compound unit.

## Syntax

~~~sql
DATE_ADD(date, INTERVAL amount unit)
~~~

## Worked examples

~~~sql
SELECT DATE_ADD('2026-04-10', INTERVAL 5 DAY) AS result;
~~~

**Result:** 2026-04-15

~~~sql
SELECT DATE_ADD('2026-04-10', INTERVAL 2 MONTH) AS result;
~~~

**Result:** 2026-06-10

~~~sql
SELECT DATE_ADD('2026-01-31', INTERVAL 1 MONTH) AS result;
~~~

**Result:** 2026-02-28

~~~sql
SELECT DATE_ADD('2026-04-10 23:30:00', INTERVAL 2 HOUR) AS result;
~~~

**Result:** 2026-04-11 01:30:00

~~~sql
SELECT DATE_ADD('2026-04-10', INTERVAL -3 DAY) AS result;
~~~

**Result:** 2026-04-07

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

Use INTERVAL with an explicit unit. Adding months near the end of a month adjusts to the destination month's last valid day. Date arithmetic on incomplete or invalid dates may return NULL; store complete dates.

## Questions with answers

1. **What does this function return?** DATE_ADD(date, INTERVAL amount unit) adds a calendar interval to a date or datetime.
2. **What unit, argument order, or time-zone detail should I remember?** Use INTERVAL with an explicit unit. Adding months near the end of a month adjusts to the destination month's last valid day. Date arithmetic on incomplete or invalid dates may return NULL; store complete dates.
3. **What happens to NULL input?** Date and time functions generally return NULL when a required argument is NULL; check the examples for the specific signature.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT DATE_ADD('2026-04-10', INTERVAL 5 DAY) AS result;
   ~~~

   **Solution:** 2026-04-15.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT DATE_ADD('2026-04-10', INTERVAL 2 MONTH) AS result;
   ~~~

   **Solution:** 2026-06-10.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** Use INTERVAL with an explicit unit. Adding months near the end of a month adjusts to the destination month's last valid day. Date arithmetic on incomplete or invalid dates may return NULL; store complete dates. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Calculate each trial's end date from its start date and duration in days, then show trials ending within the next 30 days.

~~~sql
SELECT trial_id, start_date,
       DATE_ADD(start_date, INTERVAL duration_days DAY) AS end_date
FROM trials
WHERE DATE_ADD(start_date, INTERVAL duration_days DAY)
      BETWEEN CURDATE() AND DATE_ADD(CURDATE(), INTERVAL 30 DAY);
~~~

**Why it works:** The query names the result clearly and uses the correct date/time units, boundaries, and NULL behavior.

| Previous: [Chapter 144 - Calculate Day Differences with DATEDIFF](./144-calculate-day-differences-with-datediff.md) | Next: [Chapter 146 - Format Dates for Display with DATE_FORMAT](./146-format-dates-with-date-format.md) |
## References

- [DATE_ADD() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_date-add)

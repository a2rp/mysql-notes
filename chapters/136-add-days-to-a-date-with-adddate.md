# Chapter 136 - Add Days and Intervals with ADDDATE

| Previous: [Chapter 135 - Truncate Values with TRUNCATE](./135-truncate-values-with-truncate.md) | Next: [Chapter 137 - Add Durations with ADDTIME](./137-add-time-with-addtime.md) |

## Core idea

ADDDATE() adds a number of days or an INTERVAL to a date or datetime. In its two-argument numeric form, the second value means days; with INTERVAL it works like DATE_ADD().

## Syntax

~~~sql
ADDDATE(date, days) | ADDDATE(date, INTERVAL amount unit)
~~~

## Worked examples

~~~sql
SELECT ADDDATE('2026-03-10', 5) AS due_date;
~~~

**Result:** 2026-03-15

~~~sql
SELECT ADDDATE('2026-03-10', INTERVAL 2 WEEK) AS due_date;
~~~

**Result:** 2026-03-24

~~~sql
SELECT ADDDATE('2026-01-31', INTERVAL 1 MONTH) AS next_month;
~~~

**Result:** 2026-02-28

~~~sql
SELECT ADDDATE('2026-03-10 09:30:00', INTERVAL 3 HOUR) AS later;
~~~

**Result:** 2026-03-10 12:30:00

~~~sql
SELECT ADDDATE(NULL, 4) AS result;
~~~

**Result:** NULL

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

The integer form adds days only. The INTERVAL form states its unit explicitly and can add months, hours, or composite intervals. Month arithmetic adjusts to the last valid day when the destination month is shorter.

## Questions with answers

1. **What does this function return?** ADDDATE() adds a number of days or an INTERVAL to a date or datetime.
2. **What unit, argument order, or time-zone detail should I remember?** The integer form adds days only. The INTERVAL form states its unit explicitly and can add months, hours, or composite intervals. Month arithmetic adjusts to the last valid day when the destination month is shorter.
3. **What happens to NULL input?** Date and time functions generally return NULL when a required argument is NULL; check the examples for the specific signature.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT ADDDATE('2026-03-10', 5) AS due_date;
   ~~~

   **Solution:** 2026-03-15.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT ADDDATE('2026-03-10', INTERVAL 2 WEEK) AS due_date;
   ~~~

   **Solution:** 2026-03-24.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** The integer form adds days only. The INTERVAL form states its unit explicitly and can add months, hours, or composite intervals. Month arithmetic adjusts to the last valid day when the destination month is shorter. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Calculate a subscription's renewal date 30 days after its start date.

~~~sql
SELECT subscription_id, start_date,
       ADDDATE(start_date, 30) AS renewal_date
FROM subscriptions;
~~~

**Why it works:** The query names the result clearly and uses the correct date/time units, boundaries, and NULL behavior.

| Previous: [Chapter 135 - Truncate Values with TRUNCATE](./135-truncate-values-with-truncate.md) | Next: [Chapter 137 - Add Durations with ADDTIME](./137-add-time-with-addtime.md) |
## References

- [ADDDATE() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_adddate)

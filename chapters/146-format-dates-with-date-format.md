# Chapter 146 - Format Dates for Display with DATE_FORMAT

| Previous: [Chapter 145 - Add Date Intervals with DATE_ADD](./145-add-intervals-with-date-add.md) | Next: [Chapter 147 - Subtract Date Intervals with DATE_SUB](./147-subtract-intervals-with-date-sub.md) |

## Core idea

DATE_FORMAT(date, format) turns a date or datetime into a formatted string. Percent markers select pieces such as year, month, day, weekday name, and time.

## Syntax

~~~sql
DATE_FORMAT(date, format_string)
~~~

## Worked examples

~~~sql
SELECT DATE_FORMAT('2026-07-09', '%Y-%m-%d') AS formatted;
~~~

**Result:** 2026-07-09

~~~sql
SELECT DATE_FORMAT('2026-07-09', '%M %e, %Y') AS formatted;
~~~

**Result:** July 9, 2026

~~~sql
SELECT DATE_FORMAT('2026-07-09 16:05:08', '%H:%i:%s') AS clock_time;
~~~

**Result:** 16:05:08

~~~sql
SELECT DATE_FORMAT('2026-07-09', '%a, %b %e') AS short_date;
~~~

**Result:** Thu, Jul 9

~~~sql
SELECT DATE_FORMAT(NULL, '%Y') AS result;
~~~

**Result:** NULL

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

DATE_FORMAT() returns text, not a DATE value. Common markers include %Y four-digit year, %m month number, %d day, %M month name, %H 24-hour, %i minute, and %s second. Names depend on the session locale settings.

## Questions with answers

1. **What does this function do?** DATE_FORMAT(date, format) turns a date or datetime into a formatted string.
2. **Which input detail should I check?** DATE_FORMAT() returns text, not a DATE value. Common markers include %Y four-digit year, %m month number, %d day, %M month name, %H 24-hour, %i minute, and %s second. Names depend on the session locale settings.
3. **What happens for NULL input?** A required NULL argument normally gives a NULL result; keep that distinct from a genuine zero date or time.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT DATE_FORMAT('2026-07-09', '%Y-%m-%d') AS formatted;
   ~~~

   **Solution:** 2026-07-09.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT DATE_FORMAT('2026-07-09', '%M %e, %Y') AS formatted;
   ~~~

   **Solution:** July 9, 2026.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** DATE_FORMAT() returns text, not a DATE value. Common markers include %Y four-digit year, %m month number, %d day, %M month name, %H 24-hour, %i minute, and %s second. Names depend on the session locale settings. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Show each order date as `weekday, month day, year` for display, while retaining the original date.

~~~sql
SELECT order_id, order_date,
       DATE_FORMAT(order_date, '%W, %M %e, %Y') AS display_date
FROM orders;
~~~

**Why it works:** The query applies the function to the correct value, communicates the output with a clear alias, and respects calendar or clock semantics.

| Previous: [Chapter 145 - Add Date Intervals with DATE_ADD](./145-add-intervals-with-date-add.md) | Next: [Chapter 147 - Subtract Date Intervals with DATE_SUB](./147-subtract-intervals-with-date-sub.md) |
## References

- [DATE_FORMAT() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_date-format)

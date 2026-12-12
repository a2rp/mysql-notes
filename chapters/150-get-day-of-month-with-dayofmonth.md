# Chapter 150 - Get the Day of the Month

| Previous: [Chapter 149 - Get a Weekday Name with DAYNAME](./149-get-weekday-name-with-dayname.md) | Next: [Chapter 151 - Get a Sunday-First Weekday Number](./151-get-sunday-first-weekday-number.md) |

## Core idea

DAYOFMONTH(date) returns the date's day number, from 1 to 31 for a complete date. It is synonymous with DAY().

## Syntax

~~~sql
DAYOFMONTH(date)
~~~

## Worked examples

~~~sql
SELECT DAYOFMONTH('2026-01-01') AS day_number;
~~~

**Result:** 1

~~~sql
SELECT DAYOFMONTH('2026-01-31') AS day_number;
~~~

**Result:** 31

~~~sql
SELECT DAYOFMONTH('2026-04-00') AS day_number;
~~~

**Result:** 0 if the incomplete value is accepted

~~~sql
SELECT DAYOFMONTH(created_at) AS created_day FROM records;
~~~

**Result:** Day number for each row

~~~sql
SELECT DAYOFMONTH(NULL) AS day_number;
~~~

**Result:** NULL

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

This is the numeric day within a month, not a weekday index. DAY() is an alias. For weekday numbering, choose DAYOFWEEK() or WEEKDAY() and pay attention to their different starting conventions.

## Questions with answers

1. **What does this function do?** DAYOFMONTH(date) returns the date's day number, from 1 to 31 for a complete date.
2. **Which input detail should I check?** This is the numeric day within a month, not a weekday index. DAY() is an alias. For weekday numbering, choose DAYOFWEEK() or WEEKDAY() and pay attention to their different starting conventions.
3. **What happens for NULL input?** A required NULL argument normally gives a NULL result; keep that distinct from a genuine zero date or time.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT DAYOFMONTH('2026-01-01') AS day_number;
   ~~~

   **Solution:** 1.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT DAYOFMONTH('2026-01-31') AS day_number;
   ~~~

   **Solution:** 31.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** This is the numeric day within a month, not a weekday index. DAY() is an alias. For weekday numbering, choose DAYOFWEEK() or WEEKDAY() and pay attention to their different starting conventions. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Return all invoices issued on day 15 of a month.

~~~sql
SELECT invoice_id, issued_on
FROM invoices
WHERE DAYOFMONTH(issued_on) = 15;
~~~

**Why it works:** The query applies the function to the correct value, communicates the output with a clear alias, and respects calendar or clock semantics.

| Previous: [Chapter 149 - Get a Weekday Name with DAYNAME](./149-get-weekday-name-with-dayname.md) | Next: [Chapter 151 - Get a Sunday-First Weekday Number](./151-get-sunday-first-weekday-number.md) |
## References

- [DAYOFMONTH() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_dayofmonth)

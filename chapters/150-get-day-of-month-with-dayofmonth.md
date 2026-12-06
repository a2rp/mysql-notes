# Chapter 150 - Get the Day of the Month

| Previous: [Chapter 149 - Get a Weekday Name with DAYNAME](./149-get-weekday-name-with-dayname.md) | Next: [Chapter 150 - Get the Day of the Month](./150-get-day-of-month-with-dayofmonth.md) |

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

## Using it with stored values

A date or time function can be applied to a literal or a column. Name computed outputs by their purpose so a report is readable.

~~~sql
SELECT record_id, DAYOFMONTH(date_value) AS computed_value
FROM date_records;
~~~

## Common mistakes

This is the numeric day within a month, not a weekday index. DAY() is an alias. For weekday numbering, choose DAYOFWEEK() or WEEKDAY() and pay attention to their different starting conventions.

## Questions with answers

1. **What does this function do?** DAYOFMONTH(date) returns the date's day number, from 1 to 31 for a complete date.
2. **Which input detail should I check?** This is the numeric day within a month, not a weekday index. DAY() is an alias. For weekday numbering, choose DAYOFWEEK() or WEEKDAY() and pay attention to their different starting conventions.
3. **What happens for NULL input?** A required NULL argument normally gives a NULL result; keep that distinct from a genuine zero date or time.

## Exercises with solutions

1. **Try the function on one literal.**

   ~~~sql
   SELECT DAYOFMONTH('2026-05-20') AS result;
   ~~~

   **Solution:** The query returns the computed value in a column named `result`.

2. **Apply it to a column.**

   ~~~sql
   SELECT record_id, DAYOFMONTH(date_value) AS result
   FROM date_records;
   ~~~

   **Solution:** Each row gets an output calculated from its own stored value.

3. **Use the function safely around boundaries or missing data.**

   **Solution:** Preserve NULLs unless a fallback is intentional, and use complete valid date/time values for calculations that require them.

## Coding challenge with solution

**Challenge:** Return all invoices issued on day 15 of a month.

~~~sql
SELECT invoice_id, issued_on
FROM invoices
WHERE DAYOFMONTH(issued_on) = 15;
~~~

**Why it works:** The query applies the function to the correct value, communicates the output with a clear alias, and respects calendar or clock semantics.

| Previous: [Chapter 149 - Get a Weekday Name with DAYNAME](./149-get-weekday-name-with-dayname.md) | Next: [Chapter 151 - Get a Sunday-First Weekday Number](./151-get-sunday-first-weekday-number.md) |
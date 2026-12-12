# Chapter 180 - Convert Dates to Day Numbers with TO_DAYS

| Previous: [Chapter 179 - Combine Date and Time with TIMESTAMP](./179-combine-date-and-time-with-timestamp.md) | Next: [Chapter 181 - Get a Week Number with WEEK](./181-get-week-number-with-week.md) |

## Core idea

TO_DAYS(date) maps a date to a day number in MySQL's calendar system. FROM_DAYS() reverses that mapping for supported values.

## Syntax

~~~sql
TO_DAYS(date)
~~~

## Worked examples

~~~sql
SELECT TO_DAYS('2026-01-01') AS day_number;
~~~

**Result:** A day count corresponding to the date

~~~sql
SELECT FROM_DAYS(TO_DAYS('2026-08-14')) AS restored_date;
~~~

**Result:** 2026-08-14

~~~sql
SELECT TO_DAYS('2026-08-14') - TO_DAYS('2026-08-01') AS day_gap;
~~~

**Result:** 13

~~~sql
SELECT TO_DAYS(NULL) AS day_number;
~~~

**Result:** NULL

~~~sql
SELECT TO_DAYS('0000-00-00') AS day_number;
~~~

**Result:** Do not rely on zero dates; behavior depends on SQL mode and valid-date rules

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

TO_DAYS() uses MySQL's day-number mapping, not a Unix timestamp. It is convenient for calculations with valid modern dates, but should not be used for historical dates before the Gregorian calendar or incomplete zero dates.

## Questions with answers

1. **What is this function for?** TO_DAYS(date) maps a date to a day number in MySQL's calendar system.
2. **Which format, unit, or calendar rule should I check?** TO_DAYS() uses MySQL's day-number mapping, not a Unix timestamp. It is convenient for calculations with valid modern dates, but should not be used for historical dates before the Gregorian calendar or incomplete zero dates.
3. **What happens when the input is NULL?** A required NULL argument returns NULL; do not interpret it as a valid date, time, or numeric zero.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT TO_DAYS('2026-01-01') AS day_number;
   ~~~

   **Solution:** A day count corresponding to the date.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT FROM_DAYS(TO_DAYS('2026-08-14')) AS restored_date;
   ~~~

   **Solution:** 2026-08-14.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** TO_DAYS() uses MySQL's day-number mapping, not a Unix timestamp. It is convenient for calculations with valid modern dates, but should not be used for historical dates before the Gregorian calendar or incomplete zero dates. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Calculate the elapsed calendar-day count between each trip's end date and start date.

~~~sql
SELECT trip_id,
       TO_DAYS(end_date) - TO_DAYS(start_date) AS calendar_days
FROM trips;
~~~

**Why it works:** The query uses the function with the correct temporal type and makes date/time boundaries and returned values explicit.

| Previous: [Chapter 179 - Combine Date and Time with TIMESTAMP](./179-combine-date-and-time-with-timestamp.md) | Next: [Chapter 181 - Get a Week Number with WEEK](./181-get-week-number-with-week.md) |
## References

- [TO_DAYS() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_to-days)

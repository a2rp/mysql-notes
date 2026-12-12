# Chapter 149 - Get a Weekday Name with DAYNAME

| Previous: [Chapter 148 - Get a Day Number with DAY](./148-get-day-number-with-day.md) | Next: [Chapter 150 - Get the Day of the Month](./150-get-day-of-month-with-dayofmonth.md) |

## Core idea

DAYNAME(date) returns the weekday name for a date, such as Monday. The returned language is affected by the session's locale setting.

## Syntax

~~~sql
DAYNAME(date)
~~~

## Worked examples

~~~sql
SELECT DAYNAME('2026-06-01') AS weekday;
~~~

**Result:** Monday

~~~sql
SELECT DAYNAME('2026-06-07') AS weekday;
~~~

**Result:** Sunday

~~~sql
SELECT DAYNAME(CURRENT_DATE) AS today_name;
~~~

**Result:** Name of today's weekday

~~~sql
SELECT DAYNAME('2026-06-08 18:30:00') AS weekday;
~~~

**Result:** Monday; time portion is ignored

~~~sql
SELECT DAYNAME(NULL) AS weekday;
~~~

**Result:** NULL

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

DAYNAME() returns text, so sorting by that result sorts alphabetically rather than in calendar order. Use WEEKDAY() for a numeric Monday-first index. Locale settings affect the language of names.

## Questions with answers

1. **What does this function do?** DAYNAME(date) returns the weekday name for a date, such as Monday.
2. **Which input detail should I check?** DAYNAME() returns text, so sorting by that result sorts alphabetically rather than in calendar order. Use WEEKDAY() for a numeric Monday-first index. Locale settings affect the language of names.
3. **What happens for NULL input?** A required NULL argument normally gives a NULL result; keep that distinct from a genuine zero date or time.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT DAYNAME('2026-06-01') AS weekday;
   ~~~

   **Solution:** Monday.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT DAYNAME('2026-06-07') AS weekday;
   ~~~

   **Solution:** Sunday.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** DAYNAME() returns text, so sorting by that result sorts alphabetically rather than in calendar order. Use WEEKDAY() for a numeric Monday-first index. Locale settings affect the language of names. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Count appointments by weekday name for a month and order weekdays in calendar order, Monday first.

~~~sql
SELECT WEEKDAY(starts_at) AS weekday_index,
       DAYNAME(starts_at) AS weekday_name,
       COUNT(*) AS appointment_count
FROM appointments
WHERE starts_at >= '2026-06-01' AND starts_at < '2026-07-01'
GROUP BY weekday_index, weekday_name
ORDER BY weekday_index;
~~~

**Why it works:** The query applies the function to the correct value, communicates the output with a clear alias, and respects calendar or clock semantics.

| Previous: [Chapter 148 - Get a Day Number with DAY](./148-get-day-number-with-day.md) | Next: [Chapter 150 - Get the Day of the Month](./150-get-day-of-month-with-dayofmonth.md) |
## References

- [DAYNAME() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_dayname)

# Chapter 149 - Get a Weekday Name with DAYNAME

| Previous: [Chapter 148 - Get a Day Number with DAY](./148-get-day-number-with-day.md) | Next: [Chapter 149 - Get a Weekday Name with DAYNAME](./149-get-weekday-name-with-dayname.md) |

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

## Using it with stored values

A date or time function can be applied to a literal or a column. Name computed outputs by their purpose so a report is readable.

~~~sql
SELECT record_id, DAYNAME(date_value) AS computed_value
FROM date_records;
~~~

## Common mistakes

DAYNAME() returns text, so sorting by that result sorts alphabetically rather than in calendar order. Use WEEKDAY() for a numeric Monday-first index. Locale settings affect the language of names.

## Questions with answers

1. **What does this function do?** DAYNAME(date) returns the weekday name for a date, such as Monday.
2. **Which input detail should I check?** DAYNAME() returns text, so sorting by that result sorts alphabetically rather than in calendar order. Use WEEKDAY() for a numeric Monday-first index. Locale settings affect the language of names.
3. **What happens for NULL input?** A required NULL argument normally gives a NULL result; keep that distinct from a genuine zero date or time.

## Exercises with solutions

1. **Try the function on one literal.**

   ~~~sql
   SELECT DAYNAME('2026-05-20') AS result;
   ~~~

   **Solution:** The query returns the computed value in a column named `result`.

2. **Apply it to a column.**

   ~~~sql
   SELECT record_id, DAYNAME(date_value) AS result
   FROM date_records;
   ~~~

   **Solution:** Each row gets an output calculated from its own stored value.

3. **Use the function safely around boundaries or missing data.**

   **Solution:** Preserve NULLs unless a fallback is intentional, and use complete valid date/time values for calculations that require them.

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
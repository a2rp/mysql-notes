# Chapter 151 - Get a Sunday-First Weekday Number

| Previous: [Chapter 150 - Get the Day of the Month](./150-get-day-of-month-with-dayofmonth.md) | Next: [Chapter 152 - Get the Day of the Year](./152-get-day-of-year-with-dayofyear.md) |

## Core idea

DAYOFWEEK(date) returns an index from 1 to 7, with Sunday as 1 and Saturday as 7. This numbering differs from WEEKDAY(), which starts with Monday as 0.

## Syntax

~~~sql
DAYOFWEEK(date)
~~~

## Worked examples

~~~sql
SELECT DAYOFWEEK('2026-06-07') AS weekday_index;
~~~

**Result:** 1 (Sunday)

~~~sql
SELECT DAYOFWEEK('2026-06-08') AS weekday_index;
~~~

**Result:** 2 (Monday)

~~~sql
SELECT DAYOFWEEK('2026-06-13') AS weekday_index;
~~~

**Result:** 7 (Saturday)

~~~sql
SELECT DAYOFWEEK(CURRENT_DATE) AS weekday_index;
~~~

**Result:** Current weekday using Sunday-first numbering

~~~sql
SELECT DAYOFWEEK(NULL) AS weekday_index;
~~~

**Result:** NULL

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

Do not confuse this with WEEKDAY(): DAYOFWEEK numbers Sunday=1 through Saturday=7, while WEEKDAY numbers Monday=0 through Sunday=6. Use explicit labels in reports to avoid off-by-one mistakes.

## Questions with answers

1. **What does this function do?** DAYOFWEEK(date) returns an index from 1 to 7, with Sunday as 1 and Saturday as 7.
2. **Which input detail should I check?** Do not confuse this with WEEKDAY(): DAYOFWEEK numbers Sunday=1 through Saturday=7, while WEEKDAY numbers Monday=0 through Sunday=6. Use explicit labels in reports to avoid off-by-one mistakes.
3. **What happens for NULL input?** A required NULL argument normally gives a NULL result; keep that distinct from a genuine zero date or time.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT DAYOFWEEK('2026-06-07') AS weekday_index;
   ~~~

   **Solution:** 1 (Sunday).

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT DAYOFWEEK('2026-06-08') AS weekday_index;
   ~~~

   **Solution:** 2 (Monday).

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** Do not confuse this with WEEKDAY(): DAYOFWEEK numbers Sunday=1 through Saturday=7, while WEEKDAY numbers Monday=0 through Sunday=6. Use explicit labels in reports to avoid off-by-one mistakes. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Mark each shift as a weekend shift for Saturday or Sunday.

~~~sql
SELECT shift_id, shift_date,
       CASE WHEN DAYOFWEEK(shift_date) IN (1, 7) THEN 'weekend' ELSE 'weekday' END AS day_type
FROM shifts;
~~~

**Why it works:** The query applies the function to the correct value, communicates the output with a clear alias, and respects calendar or clock semantics.

| Previous: [Chapter 150 - Get the Day of the Month](./150-get-day-of-month-with-dayofmonth.md) | Next: [Chapter 152 - Get the Day of the Year](./152-get-day-of-year-with-dayofyear.md) |
## References

- [DAYOFWEEK() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_dayofweek)

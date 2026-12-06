# Chapter 182 - Get a Monday-First Weekday Index with WEEKDAY

| Previous: [Chapter 181 - Get a Week Number with WEEK](./181-get-week-number-with-week.md) | Next: [Chapter 182 - Get a Monday-First Weekday Index with WEEKDAY](./182-get-monday-first-weekday-index.md) |

## Core idea

WEEKDAY(date) returns a weekday index from 0 to 6, with Monday as 0 and Sunday as 6. This differs from DAYOFWEEK(), where Sunday is 1.

## Syntax

~~~sql
WEEKDAY(date)
~~~

## Worked examples

~~~sql
SELECT WEEKDAY('2026-06-08') AS weekday_index;
~~~

**Result:** 0 (Monday)

~~~sql
SELECT WEEKDAY('2026-06-09') AS weekday_index;
~~~

**Result:** 1 (Tuesday)

~~~sql
SELECT WEEKDAY('2026-06-14') AS weekday_index;
~~~

**Result:** 6 (Sunday)

~~~sql
SELECT WEEKDAY('2026-06-13 08:00:00') AS weekday_index;
~~~

**Result:** 5 (Saturday)

~~~sql
SELECT WEEKDAY(NULL) AS weekday_index;
~~~

**Result:** NULL

## Using it in a query

Use the function with a literal while learning, then apply it to a column. When results are grouped by time, keep year and week/month parts together so different calendar years are not accidentally merged.

~~~sql
SELECT WEEKDAY('2026-06-08') AS weekday_index;
~~~

## Common mistakes

The index starts at Monday=0. Do not swap it with DAYOFWEEK(), whose numbering is Sunday=1 through Saturday=7. The numeric index is useful for calendar ordering.

## Questions with answers

1. **What is this function for?** WEEKDAY(date) returns a weekday index from 0 to 6, with Monday as 0 and Sunday as 6.
2. **Which format, unit, or calendar rule should I check?** The index starts at Monday=0. Do not swap it with DAYOFWEEK(), whose numbering is Sunday=1 through Saturday=7. The numeric index is useful for calendar ordering.
3. **What happens when the input is NULL?** A required NULL argument returns NULL; do not interpret it as a valid date, time, or numeric zero.

## Exercises with solutions

1. **Run a basic example.**

   ~~~sql
   SELECT WEEKDAY('2026-06-08') AS weekday_index;
   ~~~

   **Solution:** The SELECT expression returns the value described in the worked example.

2. **Apply it to a stored temporal column.**

   ~~~sql
   SELECT record_id, WEEKDAY(temporal_value) AS result
   FROM temporal_records;
   ~~~

   **Solution:** The query calculates a value for each returned row.

3. **Choose a clear handling rule for a boundary case.**

   **Solution:** Specify week modes and time zones explicitly, use complete valid values, and retain date context when a component alone could be ambiguous.

## Coding challenge with solution

**Challenge:** Mark weekend shifts using the Monday-first weekday index.

~~~sql
SELECT shift_id, shift_date,
       CASE WHEN WEEKDAY(shift_date) IN (5, 6) THEN 'weekend' ELSE 'weekday' END AS day_type
FROM shifts;
~~~

**Why it works:** The query uses the function with the correct temporal type and makes date/time boundaries and returned values explicit.

| Previous: [Chapter 181 - Get a Week Number with WEEK](./181-get-week-number-with-week.md) | Next: [Chapter 183 - Get a Calendar Week with WEEKOFYEAR](./183-get-week-number-with-weekofyear.md) |
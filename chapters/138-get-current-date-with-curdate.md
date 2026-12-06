# Chapter 138 - Get Today's Date with CURDATE

| Previous: [Chapter 137 - Add Durations with ADDTIME](./137-add-time-with-addtime.md) | Next: [Chapter 138 - Get Today's Date with CURDATE](./138-get-current-date-with-curdate.md) |

## Core idea

CURDATE() returns the current date in the database session's time zone. It has no time component and is evaluated consistently within a query.

## Syntax

~~~sql
CURDATE()
~~~

## Worked examples

~~~sql
SELECT CURDATE() AS today;
~~~

**Result:** Current session date in YYYY-MM-DD form

~~~sql
SELECT CURDATE() + 0 AS numeric_date;
~~~

**Result:** Numeric date representation such as 20261207

~~~sql
SELECT DATE_ADD(CURDATE(), INTERVAL 7 DAY) AS next_week;
~~~

**Result:** Date seven days from today

~~~sql
SELECT DATEDIFF(CURDATE(), birth_date) AS days_since_birth_date FROM people;
~~~

**Result:** Difference in whole calendar days

~~~sql
SELECT * FROM events WHERE event_date >= CURDATE();
~~~

**Result:** Events today or later

## Applying it to table data

Use an alias that makes the returned date or time value clear. When filtering large tables, prefer ranges on the original indexed date/time column where possible.

~~~sql
SELECT record_id, CURDATE(date_value) AS calculated_value
FROM date_records;
~~~

## Common mistakes

The displayed date depends on the server session time zone. CURDATE() is fixed at the start of the query, so repeated calls in one query have the same value. Use DATE_ADD() to compute future dates.

## Questions with answers

1. **What does this function return?** CURDATE() returns the current date in the database session's time zone.
2. **What unit, argument order, or time-zone detail should I remember?** The displayed date depends on the server session time zone. CURDATE() is fixed at the start of the query, so repeated calls in one query have the same value. Use DATE_ADD() to compute future dates.
3. **What happens to NULL input?** Date and time functions generally return NULL when a required argument is NULL; check the examples for the specific signature.

## Exercises with solutions

1. **Run a basic example.**

   ~~~sql
   SELECT CURDATE('2026-06-15') AS result;
   ~~~

   **Solution:** The query evaluates the function and labels its output `result`.

2. **Apply it to a table column.**

   ~~~sql
   SELECT record_id, CURDATE(date_value) AS result
   FROM date_records;
   ~~~

   **Solution:** It returns a calculated value for each row in the result set.

3. **Choose a safe rule for missing dates or boundary cases.**

   **Solution:** Keep NULL values visible unless the application defines a fallback. Use CASE to handle special cases and verify whether the calculation uses calendar units or elapsed time.

## Coding challenge with solution

**Challenge:** List active tasks due today or earlier, with the number of days overdue (zero for tasks due today).

~~~sql
SELECT task_id, due_date,
       GREATEST(DATEDIFF(CURDATE(), due_date), 0) AS days_overdue
FROM tasks
WHERE completed_at IS NULL
  AND due_date <= CURDATE();
~~~

**Why it works:** The query names the result clearly and uses the correct date/time units, boundaries, and NULL behavior.

| Previous: [Chapter 137 - Add Durations with ADDTIME](./137-add-time-with-addtime.md) | Next: [Chapter 139 - Use CURRENT_DATE as a Date Alias](./139-use-current-date-alias.md) |
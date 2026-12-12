# Chapter 138 - Get Today's Date with CURDATE

| Previous: [Chapter 137 - Add Durations with ADDTIME](./137-add-time-with-addtime.md) | Next: [Chapter 139 - Use CURRENT_DATE as a Date Alias](./139-use-current-date-alias.md) |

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

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

The displayed date depends on the server session time zone. CURDATE() is fixed at the start of the query, so repeated calls in one query have the same value. Use DATE_ADD() to compute future dates.

## Questions with answers

1. **What does this function return?** CURDATE() returns the current date in the database session's time zone.
2. **What unit, argument order, or time-zone detail should I remember?** The displayed date depends on the server session time zone. CURDATE() is fixed at the start of the query, so repeated calls in one query have the same value. Use DATE_ADD() to compute future dates.
3. **What happens to NULL input?** Date and time functions generally return NULL when a required argument is NULL; check the examples for the specific signature.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT CURDATE() AS today;
   ~~~

   **Solution:** Current session date in YYYY-MM-DD form.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT CURDATE() + 0 AS numeric_date;
   ~~~

   **Solution:** Numeric date representation such as 20261207.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** The displayed date depends on the server session time zone. CURDATE() is fixed at the start of the query, so repeated calls in one query have the same value. Use DATE_ADD() to compute future dates. Keep NULL and invalid values distinct from valid zero values.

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
## References

- [CURDATE() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_curdate)

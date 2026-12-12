# Chapter 137 - Add Durations with ADDTIME

| Previous: [Chapter 136 - Add Days and Intervals with ADDDATE](./136-add-days-to-a-date-with-adddate.md) | Next: [Chapter 138 - Get Today's Date with CURDATE](./138-get-current-date-with-curdate.md) |

## Core idea

ADDTIME() adds its second time expression to a TIME or DATETIME expression. A datetime input can roll forward into another date when the time crosses midnight.

## Syntax

~~~sql
ADDTIME(expression1, expression2)
~~~

## Worked examples

~~~sql
SELECT ADDTIME('01:00:00', '02:30:00') AS total_time;
~~~

**Result:** 03:30:00

~~~sql
SELECT ADDTIME('23:30:00', '01:00:00') AS total_time;
~~~

**Result:** 24:30:00 for a TIME calculation

~~~sql
SELECT ADDTIME('2026-06-01 23:30:00', '01:00:00') AS later;
~~~

**Result:** 2026-06-02 00:30:00

~~~sql
SELECT ADDTIME('10:00:00.250000', '00:00:00.500000') AS later;
~~~

**Result:** 10:00:00.750000

~~~sql
SELECT ADDTIME('08:00:00', NULL) AS result;
~~~

**Result:** NULL

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

ADDTIME() adds a time expression, not an INTERVAL keyword. The result type follows the first argument. Use a DATETIME when crossing midnight must update a calendar date; a TIME value can represent elapsed time beyond 24 hours.

## Questions with answers

1. **What does this function return?** ADDTIME() adds its second time expression to a TIME or DATETIME expression.
2. **What unit, argument order, or time-zone detail should I remember?** ADDTIME() adds a time expression, not an INTERVAL keyword. The result type follows the first argument. Use a DATETIME when crossing midnight must update a calendar date; a TIME value can represent elapsed time beyond 24 hours.
3. **What happens to NULL input?** Date and time functions generally return NULL when a required argument is NULL; check the examples for the specific signature.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT ADDTIME('01:00:00', '02:30:00') AS total_time;
   ~~~

   **Solution:** 03:30:00.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT ADDTIME('23:30:00', '01:00:00') AS total_time;
   ~~~

   **Solution:** 24:30:00 for a TIME calculation.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** ADDTIME() adds a time expression, not an INTERVAL keyword. The result type follows the first argument. Use a DATETIME when crossing midnight must update a calendar date; a TIME value can represent elapsed time beyond 24 hours. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Compute each appointment's end datetime from its start datetime and a duration stored as TIME.

~~~sql
SELECT appointment_id, start_at,
       ADDTIME(start_at, duration) AS end_at
FROM appointments;
~~~

**Why it works:** The query names the result clearly and uses the correct date/time units, boundaries, and NULL behavior.

| Previous: [Chapter 136 - Add Days and Intervals with ADDDATE](./136-add-days-to-a-date-with-adddate.md) | Next: [Chapter 138 - Get Today's Date with CURDATE](./138-get-current-date-with-curdate.md) |
## References

- [ADDTIME() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_addtime)

# Chapter 144 - Calculate Day Differences with DATEDIFF

| Previous: [Chapter 143 - Extract a Date with DATE](./143-extract-date-with-date.md) | Next: [Chapter 145 - Add Date Intervals with DATE_ADD](./145-add-intervals-with-date-add.md) |

## Core idea

DATEDIFF(first_date, second_date) subtracts the second date from the first and returns whole calendar days. Any time-of-day portion is ignored, so the result is signed.

## Syntax

~~~sql
DATEDIFF(first_date, second_date)
~~~

## Worked examples

~~~sql
SELECT DATEDIFF('2026-06-10', '2026-06-01') AS days;
~~~

**Result:** 9

~~~sql
SELECT DATEDIFF('2026-06-01', '2026-06-10') AS days;
~~~

**Result:** -9

~~~sql
SELECT DATEDIFF('2026-06-02 00:01:00', '2026-06-01 23:59:00') AS days;
~~~

**Result:** 1 because only date parts are compared

~~~sql
SELECT DATEDIFF(CURDATE(), order_date) AS age_in_days FROM orders;
~~~

**Result:** Days from an order date to today

~~~sql
SELECT DATEDIFF('2026-01-01', NULL) AS days;
~~~

**Result:** NULL

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

Argument order matters: DATEDIFF(a, b) is a minus b. It counts date boundaries, not elapsed 24-hour periods. Use TIMEDIFF() or TIMESTAMPDIFF() when you need time units finer than days.

## Questions with answers

1. **What does this function return?** DATEDIFF(first_date, second_date) subtracts the second date from the first and returns whole calendar days.
2. **What unit, argument order, or time-zone detail should I remember?** Argument order matters: DATEDIFF(a, b) is a minus b. It counts date boundaries, not elapsed 24-hour periods. Use TIMEDIFF() or TIMESTAMPDIFF() when you need time units finer than days.
3. **What happens to NULL input?** Date and time functions generally return NULL when a required argument is NULL; check the examples for the specific signature.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT DATEDIFF('2026-06-10', '2026-06-01') AS days;
   ~~~

   **Solution:** 9.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT DATEDIFF('2026-06-01', '2026-06-10') AS days;
   ~~~

   **Solution:** -9.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** Argument order matters: DATEDIFF(a, b) is a minus b. It counts date boundaries, not elapsed 24-hour periods. Use TIMEDIFF() or TIMESTAMPDIFF() when you need time units finer than days. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** For each return, calculate the signed number of days between its received date and its expected date, then label early, on-time, or late.

~~~sql
SELECT return_id,
       DATEDIFF(received_date, expected_date) AS day_difference,
       CASE WHEN received_date < expected_date THEN 'early'
            WHEN received_date = expected_date THEN 'on time'
            ELSE 'late' END AS delivery_status
FROM returns;
~~~

**Why it works:** The query names the result clearly and uses the correct date/time units, boundaries, and NULL behavior.

| Previous: [Chapter 143 - Extract a Date with DATE](./143-extract-date-with-date.md) | Next: [Chapter 145 - Add Date Intervals with DATE_ADD](./145-add-intervals-with-date-add.md) |
## References

- [DATEDIFF() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_datediff)

# Chapter 144 - Calculate Day Differences with DATEDIFF

| Previous: [Chapter 143 - Extract a Date with DATE](./143-extract-date-with-date.md) | Next: [Chapter 144 - Calculate Day Differences with DATEDIFF](./144-calculate-day-differences-with-datediff.md) |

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

## Applying it to table data

Use an alias that makes the returned date or time value clear. When filtering large tables, prefer ranges on the original indexed date/time column where possible.

~~~sql
SELECT record_id, DATEDIFF(date_value) AS calculated_value
FROM date_records;
~~~

## Common mistakes

Argument order matters: DATEDIFF(a, b) is a minus b. It counts date boundaries, not elapsed 24-hour periods. Use TIMEDIFF() or TIMESTAMPDIFF() when you need time units finer than days.

## Questions with answers

1. **What does this function return?** DATEDIFF(first_date, second_date) subtracts the second date from the first and returns whole calendar days.
2. **What unit, argument order, or time-zone detail should I remember?** Argument order matters: DATEDIFF(a, b) is a minus b. It counts date boundaries, not elapsed 24-hour periods. Use TIMEDIFF() or TIMESTAMPDIFF() when you need time units finer than days.
3. **What happens to NULL input?** Date and time functions generally return NULL when a required argument is NULL; check the examples for the specific signature.

## Exercises with solutions

1. **Run a basic example.**

   ~~~sql
   SELECT DATEDIFF('2026-06-15') AS result;
   ~~~

   **Solution:** The query evaluates the function and labels its output `result`.

2. **Apply it to a table column.**

   ~~~sql
   SELECT record_id, DATEDIFF(date_value) AS result
   FROM date_records;
   ~~~

   **Solution:** It returns a calculated value for each row in the result set.

3. **Choose a safe rule for missing dates or boundary cases.**

   **Solution:** Keep NULL values visible unless the application defines a fallback. Use CASE to handle special cases and verify whether the calculation uses calendar units or elapsed time.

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
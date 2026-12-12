# Chapter 172 - Subtract Date Intervals with SUBDATE

| Previous: [Chapter 171 - Parse Date Text with STR_TO_DATE](./171-parse-date-text-with-str-to-date.md) | Next: [Chapter 173 - Subtract Durations with SUBTIME](./173-subtract-time-with-subtime.md) |

## Core idea

SUBDATE() subtracts days or an interval from a date. With an INTERVAL form, it is a synonym for DATE_SUB(); with a numeric second argument, it subtracts that many days.

## Syntax

~~~sql
SUBDATE(date, days) | SUBDATE(date, INTERVAL amount unit)
~~~

## Worked examples

~~~sql
SELECT SUBDATE('2026-09-20', 5) AS result;
~~~

**Result:** 2026-09-15

~~~sql
SELECT SUBDATE('2026-09-20', INTERVAL 2 WEEK) AS result;
~~~

**Result:** 2026-09-06

~~~sql
SELECT SUBDATE('2026-03-31', INTERVAL 1 MONTH) AS result;
~~~

**Result:** 2026-02-28

~~~sql
SELECT SUBDATE('2026-09-20 12:00:00', INTERVAL 3 HOUR) AS result;
~~~

**Result:** 2026-09-20 09:00:00

~~~sql
SELECT SUBDATE('2026-09-20', NULL) AS result;
~~~

**Result:** NULL

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

The numeric form means days, not seconds or months. The INTERVAL form supports explicit units and matches DATE_SUB(). Month subtraction near the end of a month adjusts to a valid date.

## Questions with answers

1. **What does this function return?** SUBDATE() subtracts days or an interval from a date.
2. **Which date/time rule matters most?** The numeric form means days, not seconds or months. The INTERVAL form supports explicit units and matches DATE_SUB(). Month subtraction near the end of a month adjusts to a valid date.
3. **What should I do when parsing or extracting data yields an unexpected value?** Check the input type, format markers, interval units, time zone, and whether the value is a date, clock time, or duration.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT SUBDATE('2026-09-20', 5) AS result;
   ~~~

   **Solution:** 2026-09-15.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT SUBDATE('2026-09-20', INTERVAL 2 WEEK) AS result;
   ~~~

   **Solution:** 2026-09-06.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** The numeric form means days, not seconds or months. The INTERVAL form supports explicit units and matches DATE_SUB(). Month subtraction near the end of a month adjusts to a valid date. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Find each payment's review deadline, five days before the payment date.

~~~sql
SELECT payment_id, paid_at,
       SUBDATE(paid_at, 5) AS review_deadline
FROM payments;
~~~

**Why it works:** The query applies the temporal operation to the correct kind of value and keeps the output meaning clear.

| Previous: [Chapter 171 - Parse Date Text with STR_TO_DATE](./171-parse-date-text-with-str-to-date.md) | Next: [Chapter 173 - Subtract Durations with SUBTIME](./173-subtract-time-with-subtime.md) |
## References

- [SUBDATE() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_subdate)

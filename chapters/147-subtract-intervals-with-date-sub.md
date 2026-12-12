# Chapter 147 - Subtract Date Intervals with DATE_SUB

| Previous: [Chapter 146 - Format Dates for Display with DATE_FORMAT](./146-format-dates-with-date-format.md) | Next: [Chapter 148 - Get a Day Number with DAY](./148-get-day-number-with-day.md) |

## Core idea

DATE_SUB(date, INTERVAL amount unit) subtracts a calendar interval from a date or datetime. It is useful for look-back windows and calculating earlier deadlines.

## Syntax

~~~sql
DATE_SUB(date, INTERVAL amount unit)
~~~

## Worked examples

~~~sql
SELECT DATE_SUB('2026-08-20', INTERVAL 7 DAY) AS result;
~~~

**Result:** 2026-08-13

~~~sql
SELECT DATE_SUB('2026-08-20', INTERVAL 2 MONTH) AS result;
~~~

**Result:** 2026-06-20

~~~sql
SELECT DATE_SUB('2026-03-31', INTERVAL 1 MONTH) AS result;
~~~

**Result:** 2026-02-28

~~~sql
SELECT DATE_SUB('2026-08-20 12:00:00', INTERVAL 3 HOUR) AS result;
~~~

**Result:** 2026-08-20 09:00:00

~~~sql
SELECT DATE_SUB('2026-08-20', INTERVAL -4 DAY) AS result;
~~~

**Result:** 2026-08-24

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

Specify an INTERVAL and unit explicitly. Subtracting a month near month-end adjusts to a valid last day. A negative interval effectively moves the date forward, but DATE_ADD() is usually clearer for additions.

## Questions with answers

1. **What does this function do?** DATE_SUB(date, INTERVAL amount unit) subtracts a calendar interval from a date or datetime.
2. **Which input detail should I check?** Specify an INTERVAL and unit explicitly. Subtracting a month near month-end adjusts to a valid last day. A negative interval effectively moves the date forward, but DATE_ADD() is usually clearer for additions.
3. **What happens for NULL input?** A required NULL argument normally gives a NULL result; keep that distinct from a genuine zero date or time.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT DATE_SUB('2026-08-20', INTERVAL 7 DAY) AS result;
   ~~~

   **Solution:** 2026-08-13.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT DATE_SUB('2026-08-20', INTERVAL 2 MONTH) AS result;
   ~~~

   **Solution:** 2026-06-20.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** Specify an INTERVAL and unit explicitly. Subtracting a month near month-end adjusts to a valid last day. A negative interval effectively moves the date forward, but DATE_ADD() is usually clearer for additions. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Select payments made during the previous 30 days, excluding future-dated rows.

~~~sql
SELECT payment_id, paid_at, amount
FROM payments
WHERE paid_at >= DATE_SUB(CURRENT_TIMESTAMP, INTERVAL 30 DAY)
  AND paid_at <= CURRENT_TIMESTAMP;
~~~

**Why it works:** The query applies the function to the correct value, communicates the output with a clear alias, and respects calendar or clock semantics.

| Previous: [Chapter 146 - Format Dates for Display with DATE_FORMAT](./146-format-dates-with-date-format.md) | Next: [Chapter 148 - Get a Day Number with DAY](./148-get-day-number-with-day.md) |
## References

- [DATE_SUB() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_date-sub)

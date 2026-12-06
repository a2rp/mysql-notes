# Chapter 147 - Subtract Date Intervals with DATE_SUB

| Previous: [Chapter 146 - Format Dates for Display with DATE_FORMAT](./146-format-dates-with-date-format.md) | Next: [Chapter 147 - Subtract Date Intervals with DATE_SUB](./147-subtract-intervals-with-date-sub.md) |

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

## Using it with stored values

A date or time function can be applied to a literal or a column. Name computed outputs by their purpose so a report is readable.

~~~sql
SELECT record_id, DATE_SUB(date_value) AS computed_value
FROM date_records;
~~~

## Common mistakes

Specify an INTERVAL and unit explicitly. Subtracting a month near month-end adjusts to a valid last day. A negative interval effectively moves the date forward, but DATE_ADD() is usually clearer for additions.

## Questions with answers

1. **What does this function do?** DATE_SUB(date, INTERVAL amount unit) subtracts a calendar interval from a date or datetime.
2. **Which input detail should I check?** Specify an INTERVAL and unit explicitly. Subtracting a month near month-end adjusts to a valid last day. A negative interval effectively moves the date forward, but DATE_ADD() is usually clearer for additions.
3. **What happens for NULL input?** A required NULL argument normally gives a NULL result; keep that distinct from a genuine zero date or time.

## Exercises with solutions

1. **Try the function on one literal.**

   ~~~sql
   SELECT DATE_SUB('2026-05-20') AS result;
   ~~~

   **Solution:** The query returns the computed value in a column named `result`.

2. **Apply it to a column.**

   ~~~sql
   SELECT record_id, DATE_SUB(date_value) AS result
   FROM date_records;
   ~~~

   **Solution:** Each row gets an output calculated from its own stored value.

3. **Use the function safely around boundaries or missing data.**

   **Solution:** Preserve NULLs unless a fallback is intentional, and use complete valid date/time values for calculations that require them.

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
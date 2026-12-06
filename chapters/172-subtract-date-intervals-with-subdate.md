# Chapter 172 - Subtract Date Intervals with SUBDATE

| Previous: [Chapter 171 - Parse Date Text with STR_TO_DATE](./171-parse-date-text-with-str-to-date.md) | Next: [Chapter 172 - Subtract Date Intervals with SUBDATE](./172-subtract-date-intervals-with-subdate.md) |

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

## Using it with stored values

Use a clear alias for the calculated temporal value. When the function only extracts one component, keep the original date or time column available if the full context matters.

~~~sql
SELECT record_id, SUBDATE(temporal_value) AS calculated_value
FROM temporal_records;
~~~

## Common mistakes

The numeric form means days, not seconds or months. The INTERVAL form supports explicit units and matches DATE_SUB(). Month subtraction near the end of a month adjusts to a valid date.

## Questions with answers

1. **What does this function return?** SUBDATE() subtracts days or an interval from a date.
2. **Which date/time rule matters most?** The numeric form means days, not seconds or months. The INTERVAL form supports explicit units and matches DATE_SUB(). Month subtraction near the end of a month adjusts to a valid date.
3. **What should I do when parsing or extracting data yields an unexpected value?** Check the input type, format markers, interval units, time zone, and whether the value is a date, clock time, or duration.

## Exercises with solutions

1. **Try the function on a sample value.**

   ~~~sql
   SELECT SUBDATE('2026-09-20') AS result;
   ~~~

   **Solution:** The query evaluates the function and labels its result `result`.

2. **Use it with a table column.**

   ~~~sql
   SELECT record_id, SUBDATE(temporal_value) AS result
   FROM temporal_records;
   ~~~

   **Solution:** A calculated output is returned for each record.

3. **Handle a boundary case or missing value.**

   **Solution:** Preserve NULL and validate date/time ranges. Use a DATETIME when a calculation must preserve calendar-day changes.

## Coding challenge with solution

**Challenge:** Find each payment's review deadline, five days before the payment date.

~~~sql
SELECT payment_id, paid_at,
       SUBDATE(paid_at, 5) AS review_deadline
FROM payments;
~~~

**Why it works:** The query applies the temporal operation to the correct kind of value and keeps the output meaning clear.

| Previous: [Chapter 171 - Parse Date Text with STR_TO_DATE](./171-parse-date-text-with-str-to-date.md) | Next: [Chapter 173 - Subtract Durations with SUBTIME](./173-subtract-time-with-subtime.md) |
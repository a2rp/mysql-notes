# Chapter 167 - Compare Month Periods with PERIOD_DIFF

| Previous: [Chapter 166 - Add Months to a Period with PERIOD_ADD](./166-add-months-to-period-with-period-add.md) | Next: [Chapter 167 - Compare Month Periods with PERIOD_DIFF](./167-compare-month-periods-with-period-diff.md) |

## Core idea

PERIOD_DIFF(period1, period2) returns the number of months between two year-month period numbers. It does not expect full YYYY-MM-DD dates.

## Syntax

~~~sql
PERIOD_DIFF(period1, period2)
~~~

## Worked examples

~~~sql
SELECT PERIOD_DIFF(202606, 202601) AS month_gap;
~~~

**Result:** 5

~~~sql
SELECT PERIOD_DIFF(202601, 202606) AS month_gap;
~~~

**Result:** -5

~~~sql
SELECT PERIOD_DIFF(202701, 202612) AS month_gap;
~~~

**Result:** 1

~~~sql
SELECT PERIOD_DIFF(202606, 202606) AS month_gap;
~~~

**Result:** 0

~~~sql
SELECT PERIOD_DIFF(202606, NULL) AS month_gap;
~~~

**Result:** NULL

## Using it with stored values

Use a clear alias for the calculated temporal value. When the function only extracts one component, keep the original date or time column available if the full context matters.

~~~sql
SELECT record_id, PERIOD_DIFF(temporal_value) AS calculated_value
FROM temporal_records;
~~~

## Common mistakes

Arguments are compact year-month periods, not date strings. The result is signed and counts month boundaries. For actual dates, choose DATEDIFF() for calendar days or TIMESTAMPDIFF(MONTH, ...) for month units.

## Questions with answers

1. **What does this function return?** PERIOD_DIFF(period1, period2) returns the number of months between two year-month period numbers.
2. **Which date/time rule matters most?** Arguments are compact year-month periods, not date strings. The result is signed and counts month boundaries. For actual dates, choose DATEDIFF() for calendar days or TIMESTAMPDIFF(MONTH, ...) for month units.
3. **What should I do when parsing or extracting data yields an unexpected value?** Check the input type, format markers, interval units, time zone, and whether the value is a date, clock time, or duration.

## Exercises with solutions

1. **Try the function on a sample value.**

   ~~~sql
   SELECT PERIOD_DIFF('2026-09-20') AS result;
   ~~~

   **Solution:** The query evaluates the function and labels its result `result`.

2. **Use it with a table column.**

   ~~~sql
   SELECT record_id, PERIOD_DIFF(temporal_value) AS result
   FROM temporal_records;
   ~~~

   **Solution:** A calculated output is returned for each record.

3. **Handle a boundary case or missing value.**

   **Solution:** Preserve NULL and validate date/time ranges. Use a DATETIME when a calculation must preserve calendar-day changes.

## Coding challenge with solution

**Challenge:** Calculate the number of months between each customer's first billing period and current billing period.

~~~sql
SELECT customer_id,
       PERIOD_DIFF(current_period, first_period) AS months_active
FROM customer_periods;
~~~

**Why it works:** The query applies the temporal operation to the correct kind of value and keeps the output meaning clear.

| Previous: [Chapter 166 - Add Months to a Period with PERIOD_ADD](./166-add-months-to-period-with-period-add.md) | Next: [Chapter 168 - Get a Quarter Number with QUARTER](./168-get-quarter-number-with-quarter.md) |
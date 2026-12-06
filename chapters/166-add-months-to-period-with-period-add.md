# Chapter 166 - Add Months to a Period with PERIOD_ADD

| Previous: [Chapter 165 - Get the Current Date and Time with NOW](./165-get-current-date-and-time-with-now.md) | Next: [Chapter 166 - Add Months to a Period with PERIOD_ADD](./166-add-months-to-period-with-period-add.md) |

## Core idea

PERIOD_ADD(period, months) adds a number of months to a year-month period encoded as YYMM or YYYYMM. The period is not a DATE value; it is a compact period number.

## Syntax

~~~sql
PERIOD_ADD(year_month_period, month_count)
~~~

## Worked examples

~~~sql
SELECT PERIOD_ADD(202601, 1) AS next_period;
~~~

**Result:** 202602

~~~sql
SELECT PERIOD_ADD(202612, 1) AS next_period;
~~~

**Result:** 202701

~~~sql
SELECT PERIOD_ADD(202601, -2) AS earlier_period;
~~~

**Result:** 202511

~~~sql
SELECT PERIOD_ADD(2601, 2) AS next_period;
~~~

**Result:** 2603 using a two-digit year period

~~~sql
SELECT PERIOD_ADD(202601, 0) AS same_period;
~~~

**Result:** 202601

## Using it with stored values

Use a clear alias for the calculated temporal value. When the function only extracts one component, keep the original date or time column available if the full context matters.

~~~sql
SELECT record_id, PERIOD_ADD(temporal_value) AS calculated_value
FROM temporal_records;
~~~

## Common mistakes

PERIOD_ADD() works on encoded year-month periods, not full dates. Prefer DATE_ADD(date, INTERVAL n MONTH) when your data is stored as real dates. Keep the year width consistent and avoid ambiguous two-digit years.

## Questions with answers

1. **What does this function return?** PERIOD_ADD(period, months) adds a number of months to a year-month period encoded as YYMM or YYYYMM.
2. **Which date/time rule matters most?** PERIOD_ADD() works on encoded year-month periods, not full dates. Prefer DATE_ADD(date, INTERVAL n MONTH) when your data is stored as real dates. Keep the year width consistent and avoid ambiguous two-digit years.
3. **What should I do when parsing or extracting data yields an unexpected value?** Check the input type, format markers, interval units, time zone, and whether the value is a date, clock time, or duration.

## Exercises with solutions

1. **Try the function on a sample value.**

   ~~~sql
   SELECT PERIOD_ADD('2026-09-20') AS result;
   ~~~

   **Solution:** The query evaluates the function and labels its result `result`.

2. **Use it with a table column.**

   ~~~sql
   SELECT record_id, PERIOD_ADD(temporal_value) AS result
   FROM temporal_records;
   ~~~

   **Solution:** A calculated output is returned for each record.

3. **Handle a boundary case or missing value.**

   **Solution:** Preserve NULL and validate date/time ranges. Use a DATETIME when a calculation must preserve calendar-day changes.

## Coding challenge with solution

**Challenge:** Return the billing period three months after each period stored as YYYYMM.

~~~sql
SELECT account_id, billing_period,
       PERIOD_ADD(billing_period, 3) AS renewal_period
FROM account_billing;
~~~

**Why it works:** The query applies the temporal operation to the correct kind of value and keeps the output meaning clear.

| Previous: [Chapter 165 - Get the Current Date and Time with NOW](./165-get-current-date-and-time-with-now.md) | Next: [Chapter 167 - Compare Month Periods with PERIOD_DIFF](./167-compare-month-periods-with-period-diff.md) |
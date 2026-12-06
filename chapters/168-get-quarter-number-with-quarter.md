# Chapter 168 - Get a Quarter Number with QUARTER

| Previous: [Chapter 167 - Compare Month Periods with PERIOD_DIFF](./167-compare-month-periods-with-period-diff.md) | Next: [Chapter 168 - Get a Quarter Number with QUARTER](./168-get-quarter-number-with-quarter.md) |

## Core idea

QUARTER(date) returns the calendar quarter number from 1 to 4. January through March is quarter 1, and October through December is quarter 4.

## Syntax

~~~sql
QUARTER(date)
~~~

## Worked examples

~~~sql
SELECT QUARTER('2026-01-01') AS quarter_number;
~~~

**Result:** 1

~~~sql
SELECT QUARTER('2026-03-31') AS quarter_number;
~~~

**Result:** 1

~~~sql
SELECT QUARTER('2026-04-01') AS quarter_number;
~~~

**Result:** 2

~~~sql
SELECT QUARTER('2026-12-31') AS quarter_number;
~~~

**Result:** 4

~~~sql
SELECT QUARTER(NULL) AS quarter_number;
~~~

**Result:** NULL

## Using it with stored values

Use a clear alias for the calculated temporal value. When the function only extracts one component, keep the original date or time column available if the full context matters.

~~~sql
SELECT record_id, QUARTER(temporal_value) AS calculated_value
FROM temporal_records;
~~~

## Common mistakes

QUARTER() uses calendar quarters, not a custom fiscal calendar. For fiscal periods with a different start month, define the mapping explicitly.

## Questions with answers

1. **What does this function return?** QUARTER(date) returns the calendar quarter number from 1 to 4.
2. **Which date/time rule matters most?** QUARTER() uses calendar quarters, not a custom fiscal calendar. For fiscal periods with a different start month, define the mapping explicitly.
3. **What should I do when parsing or extracting data yields an unexpected value?** Check the input type, format markers, interval units, time zone, and whether the value is a date, clock time, or duration.

## Exercises with solutions

1. **Try the function on a sample value.**

   ~~~sql
   SELECT QUARTER('2026-09-20') AS result;
   ~~~

   **Solution:** The query evaluates the function and labels its result `result`.

2. **Use it with a table column.**

   ~~~sql
   SELECT record_id, QUARTER(temporal_value) AS result
   FROM temporal_records;
   ~~~

   **Solution:** A calculated output is returned for each record.

3. **Handle a boundary case or missing value.**

   **Solution:** Preserve NULL and validate date/time ranges. Use a DATETIME when a calculation must preserve calendar-day changes.

## Coding challenge with solution

**Challenge:** Report sales totals by year and calendar quarter.

~~~sql
SELECT YEAR(sold_at) AS sales_year,
       QUARTER(sold_at) AS sales_quarter,
       SUM(amount) AS total_sales
FROM sales
GROUP BY YEAR(sold_at), QUARTER(sold_at)
ORDER BY sales_year, sales_quarter;
~~~

**Why it works:** The query applies the temporal operation to the correct kind of value and keeps the output meaning clear.

| Previous: [Chapter 167 - Compare Month Periods with PERIOD_DIFF](./167-compare-month-periods-with-period-diff.md) | Next: [Chapter 169 - Extract Seconds with SECOND](./169-extract-seconds-with-second.md) |
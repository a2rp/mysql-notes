# Chapter 168 - Get a Quarter Number with QUARTER

| Previous: [Chapter 167 - Compare Month Periods with PERIOD_DIFF](./167-compare-month-periods-with-period-diff.md) | Next: [Chapter 169 - Extract Seconds with SECOND](./169-extract-seconds-with-second.md) |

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

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

QUARTER() uses calendar quarters, not a custom fiscal calendar. For fiscal periods with a different start month, define the mapping explicitly.

## Questions with answers

1. **What does this function return?** QUARTER(date) returns the calendar quarter number from 1 to 4.
2. **Which date/time rule matters most?** QUARTER() uses calendar quarters, not a custom fiscal calendar. For fiscal periods with a different start month, define the mapping explicitly.
3. **What should I do when parsing or extracting data yields an unexpected value?** Check the input type, format markers, interval units, time zone, and whether the value is a date, clock time, or duration.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT QUARTER('2026-01-01') AS quarter_number;
   ~~~

   **Solution:** 1.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT QUARTER('2026-03-31') AS quarter_number;
   ~~~

   **Solution:** 1.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** QUARTER() uses calendar quarters, not a custom fiscal calendar. For fiscal periods with a different start month, define the mapping explicitly. Keep NULL and invalid values distinct from valid zero values.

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
## References

- [QUARTER() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_quarter)

# Chapter 166 - Add Months to a Period with PERIOD_ADD

| Previous: [Chapter 165 - Get the Current Date and Time with NOW](./165-get-current-date-and-time-with-now.md) | Next: [Chapter 167 - Compare Month Periods with PERIOD_DIFF](./167-compare-month-periods-with-period-diff.md) |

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

**Result:** 202603; PERIOD_ADD() returns a YYYYMM-formatted period even when given YYMM

~~~sql
SELECT PERIOD_ADD(202601, 0) AS same_period;
~~~

**Result:** 202601

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

PERIOD_ADD() works on encoded year-month periods, not full dates. Prefer DATE_ADD(date, INTERVAL n MONTH) when your data is stored as real dates. Keep the year width consistent and avoid ambiguous two-digit years.

## Questions with answers

1. **What does this function return?** PERIOD_ADD(period, months) adds a number of months to a year-month period encoded as YYMM or YYYYMM.
2. **Which date/time rule matters most?** PERIOD_ADD() works on encoded year-month periods, not full dates. Prefer DATE_ADD(date, INTERVAL n MONTH) when your data is stored as real dates. Keep the year width consistent and avoid ambiguous two-digit years.
3. **What should I do when parsing or extracting data yields an unexpected value?** Check the input type, format markers, interval units, time zone, and whether the value is a date, clock time, or duration.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT PERIOD_ADD(202601, 1) AS next_period;
   ~~~

   **Solution:** 202602.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT PERIOD_ADD(202612, 1) AS next_period;
   ~~~

   **Solution:** 202701.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** PERIOD_ADD() works on encoded year-month periods, not full dates. Prefer DATE_ADD(date, INTERVAL n MONTH) when your data is stored as real dates. Keep the year width consistent and avoid ambiguous two-digit years. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Return the billing period three months after each period stored as YYYYMM.

~~~sql
SELECT account_id, billing_period,
       PERIOD_ADD(billing_period, 3) AS renewal_period
FROM account_billing;
~~~

**Why it works:** The query applies the temporal operation to the correct kind of value and keeps the output meaning clear.

| Previous: [Chapter 165 - Get the Current Date and Time with NOW](./165-get-current-date-and-time-with-now.md) | Next: [Chapter 167 - Compare Month Periods with PERIOD_DIFF](./167-compare-month-periods-with-period-diff.md) |
## References

- [PERIOD_ADD() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_period-add)

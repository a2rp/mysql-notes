# Chapter 167 - Compare Month Periods with PERIOD_DIFF

| Previous: [Chapter 166 - Add Months to a Period with PERIOD_ADD](./166-add-months-to-period-with-period-add.md) | Next: [Chapter 168 - Get a Quarter Number with QUARTER](./168-get-quarter-number-with-quarter.md) |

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

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

Arguments are compact year-month periods, not date strings. The result is signed and counts month boundaries. For actual dates, choose DATEDIFF() for calendar days or TIMESTAMPDIFF(MONTH, ...) for month units.

## Questions with answers

1. **What does this function return?** PERIOD_DIFF(period1, period2) returns the number of months between two year-month period numbers.
2. **Which date/time rule matters most?** Arguments are compact year-month periods, not date strings. The result is signed and counts month boundaries. For actual dates, choose DATEDIFF() for calendar days or TIMESTAMPDIFF(MONTH, ...) for month units.
3. **What should I do when parsing or extracting data yields an unexpected value?** Check the input type, format markers, interval units, time zone, and whether the value is a date, clock time, or duration.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT PERIOD_DIFF(202606, 202601) AS month_gap;
   ~~~

   **Solution:** 5.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT PERIOD_DIFF(202601, 202606) AS month_gap;
   ~~~

   **Solution:** -5.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** Arguments are compact year-month periods, not date strings. The result is signed and counts month boundaries. For actual dates, choose DATEDIFF() for calendar days or TIMESTAMPDIFF(MONTH, ...) for month units. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Calculate the number of months between each customer's first billing period and current billing period.

~~~sql
SELECT customer_id,
       PERIOD_DIFF(current_period, first_period) AS months_active
FROM customer_periods;
~~~

**Why it works:** The query applies the temporal operation to the correct kind of value and keeps the output meaning clear.

| Previous: [Chapter 166 - Add Months to a Period with PERIOD_ADD](./166-add-months-to-period-with-period-add.md) | Next: [Chapter 168 - Get a Quarter Number with QUARTER](./168-get-quarter-number-with-quarter.md) |
## References

- [PERIOD_DIFF() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_period-diff)

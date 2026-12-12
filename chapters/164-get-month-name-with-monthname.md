# Chapter 164 - Get a Month Name with MONTHNAME

| Previous: [Chapter 163 - Extract a Month Number with MONTH](./163-extract-month-number-with-month.md) | Next: [Chapter 165 - Get the Current Date and Time with NOW](./165-get-current-date-and-time-with-now.md) |

## Core idea

MONTHNAME(date) returns the month name for a date, such as June. The language depends on the session locale.

## Syntax

~~~sql
MONTHNAME(date)
~~~

## Worked examples

~~~sql
SELECT MONTHNAME('2026-06-15') AS month_name;
~~~

**Result:** June

~~~sql
SELECT MONTHNAME('2026-01-01') AS month_name;
~~~

**Result:** January

~~~sql
SELECT MONTHNAME(CURRENT_DATE) AS this_month;
~~~

**Result:** Current month name

~~~sql
SELECT MONTHNAME(NULL) AS month_name;
~~~

**Result:** NULL

~~~sql
SELECT DATE_FORMAT('2026-06-15', '%b') AS short_name;
~~~

**Result:** Jun

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

MONTHNAME() returns text. Alphabetical sorting of month names is not calendar sorting; sort by MONTH(date) and display the name separately. The output language follows locale settings.

## Questions with answers

1. **What does this function return?** MONTHNAME(date) returns the month name for a date, such as June.
2. **What calendar, clock, or output detail matters?** MONTHNAME() returns text. Alphabetical sorting of month names is not calendar sorting; sort by MONTH(date) and display the name separately. The output language follows locale settings.
3. **How does it handle a missing argument?** A NULL temporal input generally produces NULL; keep that distinct from zero or an incomplete date.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT MONTHNAME('2026-06-15') AS month_name;
   ~~~

   **Solution:** June.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT MONTHNAME('2026-01-01') AS month_name;
   ~~~

   **Solution:** January.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** MONTHNAME() returns text. Alphabetical sorting of month names is not calendar sorting; sort by MONTH(date) and display the name separately. The output language follows locale settings. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Show monthly sales totals with a month name, ordered chronologically within a given year.

~~~sql
SELECT MONTH(sold_at) AS month_number,
       MONTHNAME(sold_at) AS month_name,
       SUM(amount) AS total_sales
FROM sales
WHERE YEAR(sold_at) = 2026
GROUP BY MONTH(sold_at), MONTHNAME(sold_at)
ORDER BY month_number;
~~~

**Why it works:** The query applies the temporal function to the right input and makes the returned component or timestamp clear.

| Previous: [Chapter 163 - Extract a Month Number with MONTH](./163-extract-month-number-with-month.md) | Next: [Chapter 165 - Get the Current Date and Time with NOW](./165-get-current-date-and-time-with-now.md) |
## References

- [MONTHNAME() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_monthname)

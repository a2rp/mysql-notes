# Chapter 156 - Find Month End with LAST_DAY

| Previous: [Chapter 155 - Get the Hour with HOUR](./155-get-hour-from-time-with-hour.md) | Next: [Chapter 157 - Use LOCALTIME as a Current Timestamp Alias](./157-use-localtime-as-current-timestamp-alias.md) |

## Core idea

LAST_DAY(date) returns the final calendar date of the month containing the input. It automatically handles months of different lengths and leap years.

## Syntax

~~~sql
LAST_DAY(date)
~~~

## Worked examples

~~~sql
SELECT LAST_DAY('2026-02-10') AS month_end;
~~~

**Result:** 2026-02-28

~~~sql
SELECT LAST_DAY('2024-02-10') AS month_end;
~~~

**Result:** 2024-02-29 in a leap year

~~~sql
SELECT LAST_DAY('2026-04-30') AS month_end;
~~~

**Result:** 2026-04-30

~~~sql
SELECT LAST_DAY(CURRENT_DATE) AS this_month_end;
~~~

**Result:** Final date of the current month

~~~sql
SELECT LAST_DAY(NULL) AS month_end;
~~~

**Result:** NULL

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

LAST_DAY() returns a DATE. It does not return the number of days in the month. Use DAY(LAST_DAY(date)) when you need the number of days.

## Questions with answers

1. **What does this function return?** LAST_DAY(date) returns the final calendar date of the month containing the input.
2. **What calendar, clock, or output detail matters?** LAST_DAY() returns a DATE. It does not return the number of days in the month. Use DAY(LAST_DAY(date)) when you need the number of days.
3. **How does it handle a missing argument?** A NULL temporal input generally produces NULL; keep that distinct from zero or an incomplete date.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT LAST_DAY('2026-02-10') AS month_end;
   ~~~

   **Solution:** 2026-02-28.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT LAST_DAY('2024-02-10') AS month_end;
   ~~~

   **Solution:** 2024-02-29 in a leap year.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** LAST_DAY() returns a DATE. It does not return the number of days in the month. Use DAY(LAST_DAY(date)) when you need the number of days. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Return each invoice's month-end date and mark whether the invoice was issued on that final day.

~~~sql
SELECT invoice_id, issued_on,
       LAST_DAY(issued_on) AS month_end,
       CASE WHEN issued_on = LAST_DAY(issued_on) THEN 'month end' ELSE 'earlier' END AS timing
FROM invoices;
~~~

**Why it works:** The query applies the temporal function to the right input and makes the returned component or timestamp clear.

| Previous: [Chapter 155 - Get the Hour with HOUR](./155-get-hour-from-time-with-hour.md) | Next: [Chapter 157 - Use LOCALTIME as a Current Timestamp Alias](./157-use-localtime-as-current-timestamp-alias.md) |
## References

- [LAST_DAY() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_last-day)

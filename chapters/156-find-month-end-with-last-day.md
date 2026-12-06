# Chapter 156 - Find Month End with LAST_DAY

| Previous: [Chapter 155 - Get the Hour with HOUR](./155-get-hour-from-time-with-hour.md) | Next: [Chapter 156 - Find Month End with LAST_DAY](./156-find-month-end-with-last-day.md) |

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

## Using it with stored values

Apply the function to a temporal column to calculate a result for each row. Use aliases that distinguish numeric parts, display strings, dates, and times.

~~~sql
SELECT record_id, LAST_DAY(date_value) AS calculated_value
FROM date_records;
~~~

## Common mistakes

LAST_DAY() returns a DATE. It does not return the number of days in the month. Use DAY(LAST_DAY(date)) when you need the number of days.

## Questions with answers

1. **What does this function return?** LAST_DAY(date) returns the final calendar date of the month containing the input.
2. **What calendar, clock, or output detail matters?** LAST_DAY() returns a DATE. It does not return the number of days in the month. Use DAY(LAST_DAY(date)) when you need the number of days.
3. **How does it handle a missing argument?** A NULL temporal input generally produces NULL; keep that distinct from zero or an incomplete date.

## Exercises with solutions

1. **Try a literal value.**

   ~~~sql
   SELECT LAST_DAY('2026-05-15') AS result;
   ~~~

   **Solution:** The output column `result` contains the function's calculated value.

2. **Apply it to a table.**

   ~~~sql
   SELECT record_id, LAST_DAY(date_value) AS result
   FROM date_records;
   ~~~

   **Solution:** Each row's value is calculated independently.

3. **Explain one boundary case.**

   **Solution:** Apply the valid range, locale, precision, time-zone, or alias rule stated above; do not assume date and time functions all interpret values identically.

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
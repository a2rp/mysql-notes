# Chapter 139 - Use CURRENT_DATE as a Date Alias

| Previous: [Chapter 138 - Get Today's Date with CURDATE](./138-get-current-date-with-curdate.md) | Next: [Chapter 139 - Use CURRENT_DATE as a Date Alias](./139-use-current-date-alias.md) |

## Core idea

CURRENT_DATE and CURRENT_DATE() are synonyms for CURDATE(). They return today's date in the current session time zone, without a time-of-day component.

## Syntax

~~~sql
CURRENT_DATE | CURRENT_DATE()
~~~

## Worked examples

~~~sql
SELECT CURRENT_DATE AS today;
~~~

**Result:** Current session date

~~~sql
SELECT CURRENT_DATE() AS today;
~~~

**Result:** Same date as CURRENT_DATE

~~~sql
SELECT CURRENT_DATE = CURDATE() AS same_date;
~~~

**Result:** 1 (true)

~~~sql
SELECT DATE_ADD(CURRENT_DATE, INTERVAL 1 MONTH) AS next_month;
~~~

**Result:** A date one calendar month ahead

~~~sql
SELECT * FROM invoices WHERE due_date = CURRENT_DATE;
~~~

**Result:** Invoices due on the current date

## Applying it to table data

Use an alias that makes the returned date or time value clear. When filtering large tables, prefer ranges on the original indexed date/time column where possible.

~~~sql
SELECT record_id, CURRENT_DATE | CURRENT_DATE(date_value) AS calculated_value
FROM date_records;
~~~

## Common mistakes

Parentheses are optional for CURRENT_DATE. The value is a date, not a datetime. Its value follows the session time zone, and it remains constant throughout one query.

## Questions with answers

1. **What does this function return?** CURRENT_DATE and CURRENT_DATE() are synonyms for CURDATE().
2. **What unit, argument order, or time-zone detail should I remember?** Parentheses are optional for CURRENT_DATE. The value is a date, not a datetime. Its value follows the session time zone, and it remains constant throughout one query.
3. **What happens to NULL input?** Date and time functions generally return NULL when a required argument is NULL; check the examples for the specific signature.

## Exercises with solutions

1. **Run a basic example.**

   ~~~sql
   SELECT CURRENT_DATE | CURRENT_DATE('2026-06-15') AS result;
   ~~~

   **Solution:** The query evaluates the function and labels its output `result`.

2. **Apply it to a table column.**

   ~~~sql
   SELECT record_id, CURRENT_DATE | CURRENT_DATE(date_value) AS result
   FROM date_records;
   ~~~

   **Solution:** It returns a calculated value for each row in the result set.

3. **Choose a safe rule for missing dates or boundary cases.**

   **Solution:** Keep NULL values visible unless the application defines a fallback. Use CASE to handle special cases and verify whether the calculation uses calendar units or elapsed time.

## Coding challenge with solution

**Challenge:** Show the current date and the date 14 days later in one result row.

~~~sql
SELECT CURRENT_DATE AS today,
       DATE_ADD(CURRENT_DATE, INTERVAL 14 DAY) AS in_two_weeks;
~~~

**Why it works:** The query names the result clearly and uses the correct date/time units, boundaries, and NULL behavior.

| Previous: [Chapter 138 - Get Today's Date with CURDATE](./138-get-current-date-with-curdate.md) | Next: [Chapter 140 - Get the Current Time with CURRENT_TIME](./140-get-current-time-with-current-time.md) |
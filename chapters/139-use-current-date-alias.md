# Chapter 139 - Use CURRENT_DATE as a Date Alias

| Previous: [Chapter 138 - Get Today's Date with CURDATE](./138-get-current-date-with-curdate.md) | Next: [Chapter 140 - Get the Current Time with CURRENT_TIME](./140-get-current-time-with-current-time.md) |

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

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

Parentheses are optional for CURRENT_DATE. The value is a date, not a datetime. Its value follows the session time zone, and it remains constant throughout one query.

## Questions with answers

1. **What does this function return?** CURRENT_DATE and CURRENT_DATE() are synonyms for CURDATE().
2. **What unit, argument order, or time-zone detail should I remember?** Parentheses are optional for CURRENT_DATE. The value is a date, not a datetime. Its value follows the session time zone, and it remains constant throughout one query.
3. **What happens to NULL input?** Date and time functions generally return NULL when a required argument is NULL; check the examples for the specific signature.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT CURRENT_DATE AS today;
   ~~~

   **Solution:** Current session date.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT CURRENT_DATE() AS today;
   ~~~

   **Solution:** Same date as CURRENT_DATE.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** Parentheses are optional for CURRENT_DATE. The value is a date, not a datetime. Its value follows the session time zone, and it remains constant throughout one query. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Show the current date and the date 14 days later in one result row.

~~~sql
SELECT CURRENT_DATE AS today,
       DATE_ADD(CURRENT_DATE, INTERVAL 14 DAY) AS in_two_weeks;
~~~

**Why it works:** The query names the result clearly and uses the correct date/time units, boundaries, and NULL behavior.

| Previous: [Chapter 138 - Get Today's Date with CURDATE](./138-get-current-date-with-curdate.md) | Next: [Chapter 140 - Get the Current Time with CURRENT_TIME](./140-get-current-time-with-current-time.md) |
## References

- [CURRENT_DATE() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_current-date)

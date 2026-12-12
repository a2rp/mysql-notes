# Chapter 165 - Get the Current Date and Time with NOW

| Previous: [Chapter 164 - Get a Month Name with MONTHNAME](./164-get-month-name-with-monthname.md) | Next: [Chapter 166 - Add Months to a Period with PERIOD_ADD](./166-add-months-to-period-with-period-add.md) |

## Core idea

NOW() returns the current date and time in the session time zone. It can return fractional seconds when given a precision from 0 to 6 and is constant during one query.

## Syntax

~~~sql
NOW() | NOW(fractional_seconds_precision)
~~~

## Worked examples

~~~sql
SELECT NOW() AS captured_at;
~~~

**Result:** Current session datetime

~~~sql
SELECT NOW(3) AS captured_at;
~~~

**Result:** Datetime with three fractional digits

~~~sql
SELECT DATE(NOW()) AS today;
~~~

**Result:** Current date

~~~sql
SELECT TIME(NOW()) AS current_time;
~~~

**Result:** Current clock time

~~~sql
SELECT NOW() = CURRENT_TIMESTAMP AS same_value;
~~~

**Result:** 1 (true) within the query

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

NOW() uses the session time zone and is evaluated once at the beginning of a query. For a time that advances during statement execution, SYSDATE() behaves differently. Use UTC_TIMESTAMP() when UTC is required.

## Questions with answers

1. **What does this function return?** NOW() returns the current date and time in the session time zone.
2. **What calendar, clock, or output detail matters?** NOW() uses the session time zone and is evaluated once at the beginning of a query. For a time that advances during statement execution, SYSDATE() behaves differently. Use UTC_TIMESTAMP() when UTC is required.
3. **How does it handle a missing argument?** A NULL temporal input generally produces NULL; keep that distinct from zero or an incomplete date.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT NOW() AS captured_at;
   ~~~

   **Solution:** Current session datetime.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT NOW(3) AS captured_at;
   ~~~

   **Solution:** Datetime with three fractional digits.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** NOW() uses the session time zone and is evaluated once at the beginning of a query. For a time that advances during statement execution, SYSDATE() behaves differently. Use UTC_TIMESTAMP() when UTC is required. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Insert a new order with its creation time set by the database.

~~~sql
INSERT INTO orders (customer_id, status, created_at)
VALUES (42, 'pending', NOW(3));
~~~

**Why it works:** The query applies the temporal function to the right input and makes the returned component or timestamp clear.

| Previous: [Chapter 164 - Get a Month Name with MONTHNAME](./164-get-month-name-with-monthname.md) | Next: [Chapter 166 - Add Months to a Period with PERIOD_ADD](./166-add-months-to-period-with-period-add.md) |
## References

- [NOW() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_now)

# Chapter 142 - Get the Current Time with CURTIME

| Previous: [Chapter 141 - Get the Current Timestamp with CURRENT_TIMESTAMP](./141-get-current-timestamp-with-current-timestamp.md) | Next: [Chapter 143 - Extract a Date with DATE](./143-extract-date-with-date.md) |

## Core idea

CURTIME() returns the current time in the session time zone. It can include fractional seconds when a precision argument from 0 to 6 is supplied.

## Syntax

~~~sql
CURTIME() | CURTIME(fractional_seconds_precision)
~~~

## Worked examples

~~~sql
SELECT CURTIME() AS time_now;
~~~

**Result:** Current session time in hh:mm:ss form

~~~sql
SELECT CURTIME(3) AS time_now;
~~~

**Result:** Time with three fractional-second digits

~~~sql
SELECT CURTIME(6) AS time_now;
~~~

**Result:** Time with up to six fractional-second digits

~~~sql
SELECT CURTIME() + 0 AS numeric_time;
~~~

**Result:** Numeric representation such as 153045

~~~sql
SELECT CURTIME() < '12:00:00' AS before_noon;
~~~

**Result:** 1 when the current session time is before noon, otherwise 0

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

CURTIME() returns only a time; it does not include today's date. It is a synonym of CURRENT_TIME. Its value follows the current session time zone and stays constant within one query.

## Questions with answers

1. **What does this function return?** CURTIME() returns the current time in the session time zone.
2. **What unit, argument order, or time-zone detail should I remember?** CURTIME() returns only a time; it does not include today's date. It is a synonym of CURRENT_TIME. Its value follows the current session time zone and stays constant within one query.
3. **What happens to NULL input?** Date and time functions generally return NULL when a required argument is NULL; check the examples for the specific signature.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT CURTIME() AS time_now;
   ~~~

   **Solution:** Current session time in hh:mm:ss form.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT CURTIME(3) AS time_now;
   ~~~

   **Solution:** Time with three fractional-second digits.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** CURTIME() returns only a time; it does not include today's date. It is a synonym of CURRENT_TIME. Its value follows the current session time zone and stays constant within one query. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Return the current time and a label for business hours from 09:00 through 17:59.

~~~sql
SELECT CURTIME() AS time_now,
       CASE WHEN CURTIME() >= '09:00:00' AND CURTIME() < '18:00:00'
            THEN 'business hours' ELSE 'outside business hours' END AS status;
~~~

**Why it works:** The query names the result clearly and uses the correct date/time units, boundaries, and NULL behavior.

| Previous: [Chapter 141 - Get the Current Timestamp with CURRENT_TIMESTAMP](./141-get-current-timestamp-with-current-timestamp.md) | Next: [Chapter 143 - Extract a Date with DATE](./143-extract-date-with-date.md) |
## References

- [CURTIME() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_curtime)

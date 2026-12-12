# Chapter 148 - Get a Day Number with DAY

| Previous: [Chapter 147 - Subtract Date Intervals with DATE_SUB](./147-subtract-intervals-with-date-sub.md) | Next: [Chapter 149 - Get a Weekday Name with DAYNAME](./149-get-weekday-name-with-dayname.md) |

## Core idea

DAY(date) is a synonym for DAYOFMONTH(date). It returns the day-of-month number, from 1 through 31 for a complete valid date.

## Syntax

~~~sql
DAY(date)
~~~

## Worked examples

~~~sql
SELECT DAY('2026-04-03') AS day_number;
~~~

**Result:** 3

~~~sql
SELECT DAY('2026-04-30') AS day_number;
~~~

**Result:** 30

~~~sql
SELECT DAY(order_date) AS order_day FROM orders;
~~~

**Result:** Day-of-month for every order

~~~sql
SELECT DAY('2026-02-00') AS day_number;
~~~

**Result:** 0 for this incomplete date in MySQL modes that allow it

~~~sql
SELECT DAY(NULL) AS day_number;
~~~

**Result:** NULL

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

DAY() does not return the weekday name or weekday index. It is exactly the DAYOFMONTH() synonym. Prefer valid complete dates; zero-day values are incomplete and can behave differently across functions and SQL modes.

## Questions with answers

1. **What does this function do?** DAY(date) is a synonym for DAYOFMONTH(date).
2. **Which input detail should I check?** DAY() does not return the weekday name or weekday index. It is exactly the DAYOFMONTH() synonym. Prefer valid complete dates; zero-day values are incomplete and can behave differently across functions and SQL modes.
3. **What happens for NULL input?** A required NULL argument normally gives a NULL result; keep that distinct from a genuine zero date or time.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT DAY('2026-04-03') AS day_number;
   ~~~

   **Solution:** 3.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT DAY('2026-04-30') AS day_number;
   ~~~

   **Solution:** 30.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** DAY() does not return the weekday name or weekday index. It is exactly the DAYOFMONTH() synonym. Prefer valid complete dates; zero-day values are incomplete and can behave differently across functions and SQL modes. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Find orders placed on the first day of any month.

~~~sql
SELECT order_id, order_date
FROM orders
WHERE DAY(order_date) = 1;
~~~

**Why it works:** The query applies the function to the correct value, communicates the output with a clear alias, and respects calendar or clock semantics.

| Previous: [Chapter 147 - Subtract Date Intervals with DATE_SUB](./147-subtract-intervals-with-date-sub.md) | Next: [Chapter 149 - Get a Weekday Name with DAYNAME](./149-get-weekday-name-with-dayname.md) |
## References

- [DAY() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_day)

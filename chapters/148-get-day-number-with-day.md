# Chapter 148 - Get a Day Number with DAY

| Previous: [Chapter 147 - Subtract Date Intervals with DATE_SUB](./147-subtract-intervals-with-date-sub.md) | Next: [Chapter 148 - Get a Day Number with DAY](./148-get-day-number-with-day.md) |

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

## Using it with stored values

A date or time function can be applied to a literal or a column. Name computed outputs by their purpose so a report is readable.

~~~sql
SELECT record_id, DAY(date_value) AS computed_value
FROM date_records;
~~~

## Common mistakes

DAY() does not return the weekday name or weekday index. It is exactly the DAYOFMONTH() synonym. Prefer valid complete dates; zero-day values are incomplete and can behave differently across functions and SQL modes.

## Questions with answers

1. **What does this function do?** DAY(date) is a synonym for DAYOFMONTH(date).
2. **Which input detail should I check?** DAY() does not return the weekday name or weekday index. It is exactly the DAYOFMONTH() synonym. Prefer valid complete dates; zero-day values are incomplete and can behave differently across functions and SQL modes.
3. **What happens for NULL input?** A required NULL argument normally gives a NULL result; keep that distinct from a genuine zero date or time.

## Exercises with solutions

1. **Try the function on one literal.**

   ~~~sql
   SELECT DAY('2026-05-20') AS result;
   ~~~

   **Solution:** The query returns the computed value in a column named `result`.

2. **Apply it to a column.**

   ~~~sql
   SELECT record_id, DAY(date_value) AS result
   FROM date_records;
   ~~~

   **Solution:** Each row gets an output calculated from its own stored value.

3. **Use the function safely around boundaries or missing data.**

   **Solution:** Preserve NULLs unless a fallback is intentional, and use complete valid date/time values for calculations that require them.

## Coding challenge with solution

**Challenge:** Find orders placed on the first day of any month.

~~~sql
SELECT order_id, order_date
FROM orders
WHERE DAY(order_date) = 1;
~~~

**Why it works:** The query applies the function to the correct value, communicates the output with a clear alias, and respects calendar or clock semantics.

| Previous: [Chapter 147 - Subtract Date Intervals with DATE_SUB](./147-subtract-intervals-with-date-sub.md) | Next: [Chapter 149 - Get a Weekday Name with DAYNAME](./149-get-weekday-name-with-dayname.md) |
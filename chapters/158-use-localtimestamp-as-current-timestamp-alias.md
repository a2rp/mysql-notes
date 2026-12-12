# Chapter 158 - Use LOCALTIMESTAMP as a Current Time Alias

| Previous: [Chapter 157 - Use LOCALTIME as a Current Timestamp Alias](./157-use-localtime-as-current-timestamp-alias.md) | Next: [Chapter 159 - Build a Date with MAKEDATE](./159-build-date-from-year-and-day-with-makedate.md) |

## Core idea

LOCALTIMESTAMP and LOCALTIMESTAMP() are synonyms for NOW(). They return the current date and time according to the session time zone.

## Syntax

~~~sql
LOCALTIMESTAMP | LOCALTIMESTAMP(fractional_seconds_precision)
~~~

## Worked examples

~~~sql
SELECT LOCALTIMESTAMP AS current_stamp;
~~~

**Result:** Current session date and time

~~~sql
SELECT LOCALTIMESTAMP() AS current_stamp;
~~~

**Result:** Same kind of result as LOCALTIMESTAMP

~~~sql
SELECT LOCALTIMESTAMP(6) AS precise_stamp;
~~~

**Result:** Timestamp with up to six fractional digits

~~~sql
SELECT LOCALTIMESTAMP = NOW() AS same_query_value;
~~~

**Result:** 1 (true) within one query

~~~sql
SELECT TIME(LOCALTIMESTAMP) AS current_clock;
~~~

**Result:** Time component of the value

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

LOCALTIMESTAMP is a synonym of NOW(), not a time-only value. Use CURTIME() when only a time is needed. This current-time value is consistent within a query and follows the session time zone.

## Questions with answers

1. **What does this function return?** LOCALTIMESTAMP and LOCALTIMESTAMP() are synonyms for NOW().
2. **What calendar, clock, or output detail matters?** LOCALTIMESTAMP is a synonym of NOW(), not a time-only value. Use CURTIME() when only a time is needed. This current-time value is consistent within a query and follows the session time zone.
3. **How does it handle a missing argument?** A NULL temporal input generally produces NULL; keep that distinct from zero or an incomplete date.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT LOCALTIMESTAMP AS current_stamp;
   ~~~

   **Solution:** Current session date and time.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT LOCALTIMESTAMP() AS current_stamp;
   ~~~

   **Solution:** Same kind of result as LOCALTIMESTAMP.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** LOCALTIMESTAMP is a synonym of NOW(), not a time-only value. Use CURTIME() when only a time is needed. This current-time value is consistent within a query and follows the session time zone. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Add an event row using LOCALTIMESTAMP and store a human-readable message.

~~~sql
INSERT INTO event_log (message, created_at)
VALUES ('Import started', LOCALTIMESTAMP(3));
~~~

**Why it works:** The query applies the temporal function to the right input and makes the returned component or timestamp clear.

| Previous: [Chapter 157 - Use LOCALTIME as a Current Timestamp Alias](./157-use-localtime-as-current-timestamp-alias.md) | Next: [Chapter 159 - Build a Date with MAKEDATE](./159-build-date-from-year-and-day-with-makedate.md) |
## References

- [LOCALTIMESTAMP() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_localtimestamp)

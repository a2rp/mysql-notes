# Chapter 157 - Use LOCALTIME as a Current Timestamp Alias

| Previous: [Chapter 156 - Find Month End with LAST_DAY](./156-find-month-end-with-last-day.md) | Next: [Chapter 158 - Use LOCALTIMESTAMP as a Current Time Alias](./158-use-localtimestamp-as-current-timestamp-alias.md) |

## Core idea

LOCALTIME and LOCALTIME() are synonyms for NOW(). They return the current session date and time, optionally with fractional-second precision.

## Syntax

~~~sql
LOCALTIME | LOCALTIME(fractional_seconds_precision)
~~~

## Worked examples

~~~sql
SELECT LOCALTIME AS captured_at;
~~~

**Result:** Current session date and time

~~~sql
SELECT LOCALTIME() AS captured_at;
~~~

**Result:** Same kind of value as LOCALTIME

~~~sql
SELECT LOCALTIME(3) AS captured_at;
~~~

**Result:** Current timestamp with three fractional digits

~~~sql
SELECT LOCALTIME = NOW() AS same_query_time;
~~~

**Result:** 1 (true) within one query

~~~sql
SELECT DATE(LOCALTIME) AS today;
~~~

**Result:** Date part of the current local timestamp

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

Despite its name, LOCALTIME returns a datetime value, not only a time. It is a synonym for NOW(), uses the session time zone, and is fixed at the start of the query.

## Questions with answers

1. **What does this function return?** LOCALTIME and LOCALTIME() are synonyms for NOW().
2. **What calendar, clock, or output detail matters?** Despite its name, LOCALTIME returns a datetime value, not only a time. It is a synonym for NOW(), uses the session time zone, and is fixed at the start of the query.
3. **How does it handle a missing argument?** A NULL temporal input generally produces NULL; keep that distinct from zero or an incomplete date.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT LOCALTIME AS captured_at;
   ~~~

   **Solution:** Current session date and time.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT LOCALTIME() AS captured_at;
   ~~~

   **Solution:** Same kind of value as LOCALTIME.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** Despite its name, LOCALTIME returns a datetime value, not only a time. It is a synonym for NOW(), uses the session time zone, and is fixed at the start of the query. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Create a log entry timestamp using LOCALTIME with millisecond precision.

~~~sql
INSERT INTO activity_log (action_name, occurred_at)
VALUES ('session_opened', LOCALTIME(3));
~~~

**Why it works:** The query applies the temporal function to the right input and makes the returned component or timestamp clear.

| Previous: [Chapter 156 - Find Month End with LAST_DAY](./156-find-month-end-with-last-day.md) | Next: [Chapter 158 - Use LOCALTIMESTAMP as a Current Time Alias](./158-use-localtimestamp-as-current-timestamp-alias.md) |
## References

- [LOCALTIME() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_localtime)

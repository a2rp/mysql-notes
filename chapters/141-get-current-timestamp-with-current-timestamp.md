# Chapter 141 - Get the Current Timestamp with CURRENT_TIMESTAMP

| Previous: [Chapter 140 - Get the Current Time with CURRENT_TIME](./140-get-current-time-with-current-time.md) | Next: [Chapter 142 - Get the Current Time with CURTIME](./142-get-current-time-with-curtime.md) |

## Core idea

CURRENT_TIMESTAMP and CURRENT_TIMESTAMP() are synonyms for NOW(). They return the current date and time in the session time zone, with optional fractional-second precision.

## Syntax

~~~sql
CURRENT_TIMESTAMP | CURRENT_TIMESTAMP(fractional_seconds_precision)
~~~

## Worked examples

~~~sql
SELECT CURRENT_TIMESTAMP AS captured_at;
~~~

**Result:** Current date and time

~~~sql
SELECT CURRENT_TIMESTAMP() AS captured_at;
~~~

**Result:** Same kind of value as CURRENT_TIMESTAMP

~~~sql
SELECT CURRENT_TIMESTAMP(3) AS captured_at;
~~~

**Result:** Timestamp with three fractional-second digits

~~~sql
SELECT DATE(CURRENT_TIMESTAMP) AS today;
~~~

**Result:** Date portion only

~~~sql
SELECT CURRENT_TIMESTAMP = NOW() AS same_query_value;
~~~

**Result:** 1 (true) within the same query

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

This value uses the session time zone and is fixed at the start of the query. It differs from SYSDATE(), which reflects the time the function executes. Choose precision 0 through 6 as needed.

## Questions with answers

1. **What does this function return?** CURRENT_TIMESTAMP and CURRENT_TIMESTAMP() are synonyms for NOW().
2. **What unit, argument order, or time-zone detail should I remember?** This value uses the session time zone and is fixed at the start of the query. It differs from SYSDATE(), which reflects the time the function executes. Choose precision 0 through 6 as needed.
3. **What happens to NULL input?** Date and time functions generally return NULL when a required argument is NULL; check the examples for the specific signature.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT CURRENT_TIMESTAMP AS captured_at;
   ~~~

   **Solution:** Current date and time.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT CURRENT_TIMESTAMP() AS captured_at;
   ~~~

   **Solution:** Same kind of value as CURRENT_TIMESTAMP.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** This value uses the session time zone and is fixed at the start of the query. It differs from SYSDATE(), which reflects the time the function executes. Choose precision 0 through 6 as needed. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Insert a new audit row with the current session timestamp and a descriptive event type.

~~~sql
INSERT INTO audit_log (event_type, created_at)
VALUES ('record_created', CURRENT_TIMESTAMP(3));
~~~

**Why it works:** The query names the result clearly and uses the correct date/time units, boundaries, and NULL behavior.

| Previous: [Chapter 140 - Get the Current Time with CURRENT_TIME](./140-get-current-time-with-current-time.md) | Next: [Chapter 142 - Get the Current Time with CURTIME](./142-get-current-time-with-curtime.md) |
## References

- [CURRENT_TIMESTAMP() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_current-timestamp)

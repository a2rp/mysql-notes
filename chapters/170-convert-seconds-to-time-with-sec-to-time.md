# Chapter 170 - Convert Seconds with SEC_TO_TIME

| Previous: [Chapter 169 - Extract Seconds with SECOND](./169-extract-seconds-with-second.md) | Next: [Chapter 171 - Parse Date Text with STR_TO_DATE](./171-parse-date-text-with-str-to-date.md) |

## Core idea

SEC_TO_TIME(seconds) converts a number of seconds into a TIME-formatted value. It is useful for displaying durations that were stored as numeric seconds.

## Syntax

~~~sql
SEC_TO_TIME(seconds)
~~~

## Worked examples

~~~sql
SELECT SEC_TO_TIME(90) AS duration;
~~~

**Result:** 00:01:30

~~~sql
SELECT SEC_TO_TIME(3661) AS duration;
~~~

**Result:** 01:01:01

~~~sql
SELECT SEC_TO_TIME(-75) AS duration;
~~~

**Result:** -00:01:15

~~~sql
SELECT SEC_TO_TIME(0) AS duration;
~~~

**Result:** 00:00:00

~~~sql
SELECT SEC_TO_TIME(NULL) AS duration;
~~~

**Result:** NULL

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

The output is a TIME duration, not a date or timestamp. MySQL TIME values have a supported range; values beyond that range can be clipped or otherwise constrained. Keep large durations as numeric seconds if the full range matters.

## Questions with answers

1. **What does this function return?** SEC_TO_TIME(seconds) converts a number of seconds into a TIME-formatted value.
2. **Which date/time rule matters most?** The output is a TIME duration, not a date or timestamp. MySQL TIME values have a supported range; values beyond that range can be clipped or otherwise constrained. Keep large durations as numeric seconds if the full range matters.
3. **What should I do when parsing or extracting data yields an unexpected value?** Check the input type, format markers, interval units, time zone, and whether the value is a date, clock time, or duration.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT SEC_TO_TIME(90) AS duration;
   ~~~

   **Solution:** 00:01:30.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT SEC_TO_TIME(3661) AS duration;
   ~~~

   **Solution:** 01:01:01.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** The output is a TIME duration, not a date or timestamp. MySQL TIME values have a supported range; values beyond that range can be clipped or otherwise constrained. Keep large durations as numeric seconds if the full range matters. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Display each job's runtime, stored in seconds, as a readable duration and keep its raw seconds.

~~~sql
SELECT job_id, runtime_seconds,
       SEC_TO_TIME(runtime_seconds) AS runtime_display
FROM jobs;
~~~

**Why it works:** The query applies the temporal operation to the correct kind of value and keeps the output meaning clear.

| Previous: [Chapter 169 - Extract Seconds with SECOND](./169-extract-seconds-with-second.md) | Next: [Chapter 171 - Parse Date Text with STR_TO_DATE](./171-parse-date-text-with-str-to-date.md) |
## References

- [SEC_TO_TIME() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_sec-to-time)

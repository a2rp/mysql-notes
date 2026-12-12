# Chapter 154 - Convert Day Numbers with FROM_DAYS

| Previous: [Chapter 153 - Extract Date Parts with EXTRACT](./153-extract-date-parts-with-extract.md) | Next: [Chapter 155 - Get the Hour with HOUR](./155-get-hour-from-time-with-hour.md) |

## Core idea

FROM_DAYS(number) converts a MySQL day number into a date. It pairs with TO_DAYS(), which maps a date to the corresponding day count.

## Syntax

~~~sql
FROM_DAYS(day_number)
~~~

## Worked examples

~~~sql
SELECT FROM_DAYS(TO_DAYS('2026-01-01')) AS restored_date;
~~~

**Result:** 2026-01-01

~~~sql
SELECT FROM_DAYS(TO_DAYS('2026-07-20')) AS restored_date;
~~~

**Result:** 2026-07-20

~~~sql
SELECT TO_DAYS('2026-01-01') AS day_number;
~~~

**Result:** A day count used by MySQL

~~~sql
SELECT FROM_DAYS(0) AS early_date;
~~~

**Result:** A date near the beginning of MySQL's calendar mapping; not a normal application date

~~~sql
SELECT FROM_DAYS(NULL) AS result;
~~~

**Result:** NULL

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

MySQL day numbers are not Unix timestamps or days since 1970. FROM_DAYS() is mainly useful with values produced by TO_DAYS(); it is not a general historical-calendar conversion tool, especially for dates before the Gregorian calendar.

## Questions with answers

1. **What does this function do?** FROM_DAYS(number) converts a MySQL day number into a date.
2. **Which input detail should I check?** MySQL day numbers are not Unix timestamps or days since 1970. FROM_DAYS() is mainly useful with values produced by TO_DAYS(); it is not a general historical-calendar conversion tool, especially for dates before the Gregorian calendar.
3. **What happens for NULL input?** A required NULL argument normally gives a NULL result; keep that distinct from a genuine zero date or time.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT FROM_DAYS(TO_DAYS('2026-01-01')) AS restored_date;
   ~~~

   **Solution:** 2026-01-01.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT FROM_DAYS(TO_DAYS('2026-07-20')) AS restored_date;
   ~~~

   **Solution:** 2026-07-20.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** MySQL day numbers are not Unix timestamps or days since 1970. FROM_DAYS() is mainly useful with values produced by TO_DAYS(); it is not a general historical-calendar conversion tool, especially for dates before the Gregorian calendar. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Restore dates from a legacy table of MySQL day numbers and discard rows that map to incomplete or unsupported values.

~~~sql
SELECT record_id, FROM_DAYS(day_number) AS restored_date
FROM legacy_day_values
WHERE day_number IS NOT NULL
  AND day_number > 0;
~~~

**Why it works:** The query applies the function to the correct value, communicates the output with a clear alias, and respects calendar or clock semantics.

| Previous: [Chapter 153 - Extract Date Parts with EXTRACT](./153-extract-date-parts-with-extract.md) | Next: [Chapter 155 - Get the Hour with HOUR](./155-get-hour-from-time-with-hour.md) |
## References

- [FROM_DAYS() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_from-days)

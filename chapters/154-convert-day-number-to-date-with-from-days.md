# Chapter 154 - Convert Day Numbers with FROM_DAYS

| Previous: [Chapter 153 - Extract Date Parts with EXTRACT](./153-extract-date-parts-with-extract.md) | Next: [Chapter 154 - Convert Day Numbers with FROM_DAYS](./154-convert-day-number-to-date-with-from-days.md) |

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

## Using it with stored values

A date or time function can be applied to a literal or a column. Name computed outputs by their purpose so a report is readable.

~~~sql
SELECT record_id, FROM_DAYS(date_value) AS computed_value
FROM date_records;
~~~

## Common mistakes

MySQL day numbers are not Unix timestamps or days since 1970. FROM_DAYS() is mainly useful with values produced by TO_DAYS(); it is not a general historical-calendar conversion tool, especially for dates before the Gregorian calendar.

## Questions with answers

1. **What does this function do?** FROM_DAYS(number) converts a MySQL day number into a date.
2. **Which input detail should I check?** MySQL day numbers are not Unix timestamps or days since 1970. FROM_DAYS() is mainly useful with values produced by TO_DAYS(); it is not a general historical-calendar conversion tool, especially for dates before the Gregorian calendar.
3. **What happens for NULL input?** A required NULL argument normally gives a NULL result; keep that distinct from a genuine zero date or time.

## Exercises with solutions

1. **Try the function on one literal.**

   ~~~sql
   SELECT FROM_DAYS('2026-05-20') AS result;
   ~~~

   **Solution:** The query returns the computed value in a column named `result`.

2. **Apply it to a column.**

   ~~~sql
   SELECT record_id, FROM_DAYS(date_value) AS result
   FROM date_records;
   ~~~

   **Solution:** Each row gets an output calculated from its own stored value.

3. **Use the function safely around boundaries or missing data.**

   **Solution:** Preserve NULLs unless a fallback is intentional, and use complete valid date/time values for calculations that require them.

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
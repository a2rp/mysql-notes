# Chapter 171 - Parse Date Text with STR_TO_DATE

| Previous: [Chapter 170 - Convert Seconds with SEC_TO_TIME](./170-convert-seconds-to-time-with-sec-to-time.md) | Next: [Chapter 172 - Subtract Date Intervals with SUBDATE](./172-subtract-date-intervals-with-subdate.md) |

## Core idea

STR_TO_DATE(text, format) parses text according to format markers and returns a temporal value. The format must describe the text's order and separators.

## Syntax

~~~sql
STR_TO_DATE(text, format_string)
~~~

## Worked examples

~~~sql
SELECT STR_TO_DATE('24/11/2026', '%d/%m/%Y') AS parsed_date;
~~~

**Result:** 2026-11-24

~~~sql
SELECT STR_TO_DATE('Nov 24 2026', '%b %e %Y') AS parsed_date;
~~~

**Result:** 2026-11-24

~~~sql
SELECT STR_TO_DATE('2026-11-24 15:40', '%Y-%m-%d %H:%i') AS parsed_datetime;
~~~

**Result:** 2026-11-24 15:40:00

~~~sql
SELECT STR_TO_DATE('2026-11', '%Y-%m') AS parsed_date;
~~~

**Result:** A date with an unspecified component; validate completeness for application use

~~~sql
SELECT STR_TO_DATE('not a date', '%Y-%m-%d') AS parsed_date;
~~~

**Result:** NULL or a warning when the text does not match

## Using the function in a query

The worked examples include the correct argument count and order for this function. Use those signatures when adapting a query to table data, and give calculated columns aliases that explain their meaning. For date and time reporting, keep the complete date or time value available when extracting only one component could hide useful context.

## Common mistakes

Format markers must match the input order exactly: %Y year, %m numeric month, %d day, %H hour, %i minute, %s second. Validate parsed results and strict SQL mode behavior when importing untrusted or inconsistent text.

## Questions with answers

1. **What does this function return?** STR_TO_DATE(text, format) parses text according to format markers and returns a temporal value.
2. **Which date/time rule matters most?** Format markers must match the input order exactly: %Y year, %m numeric month, %d day, %H hour, %i minute, %s second. Validate parsed results and strict SQL mode behavior when importing untrusted or inconsistent text.
3. **What should I do when parsing or extracting data yields an unexpected value?** Check the input type, format markers, interval units, time zone, and whether the value is a date, clock time, or duration.

## Exercises with solutions

1. **Run and explain the first worked example.**

   ~~~sql
   SELECT STR_TO_DATE('24/11/2026', '%d/%m/%Y') AS parsed_date;
   ~~~

   **Solution:** 2026-11-24.

2. **Run and compare the second worked example.**

   ~~~sql
   SELECT STR_TO_DATE('Nov 24 2026', '%b %e %Y') AS parsed_date;
   ~~~

   **Solution:** 2026-11-24.

3. **State one input, NULL, range, or calendar edge case for this function.**

   **Solution:** Format markers must match the input order exactly: %Y year, %m numeric month, %d day, %H hour, %i minute, %s second. Validate parsed results and strict SQL mode behavior when importing untrusted or inconsistent text. Keep NULL and invalid values distinct from valid zero values.

## Coding challenge with solution

**Challenge:** Parse dates arriving as `day/month/year` text and return only successfully parsed rows.

~~~sql
SELECT import_id, raw_date,
       STR_TO_DATE(raw_date, '%d/%m/%Y') AS parsed_date
FROM date_imports
WHERE STR_TO_DATE(raw_date, '%d/%m/%Y') IS NOT NULL;
~~~

**Why it works:** The query applies the temporal operation to the correct kind of value and keeps the output meaning clear.

| Previous: [Chapter 170 - Convert Seconds with SEC_TO_TIME](./170-convert-seconds-to-time-with-sec-to-time.md) | Next: [Chapter 172 - Subtract Date Intervals with SUBDATE](./172-subtract-date-intervals-with-subdate.md) |
## References

- [STR_TO_DATE() function](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_str-to-date)

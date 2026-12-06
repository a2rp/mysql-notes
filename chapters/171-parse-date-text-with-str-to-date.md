# Chapter 171 - Parse Date Text with STR_TO_DATE

| Previous: [Chapter 170 - Convert Seconds with SEC_TO_TIME](./170-convert-seconds-to-time-with-sec-to-time.md) | Next: [Chapter 171 - Parse Date Text with STR_TO_DATE](./171-parse-date-text-with-str-to-date.md) |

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

## Using it with stored values

Use a clear alias for the calculated temporal value. When the function only extracts one component, keep the original date or time column available if the full context matters.

~~~sql
SELECT record_id, STR_TO_DATE(temporal_value) AS calculated_value
FROM temporal_records;
~~~

## Common mistakes

Format markers must match the input order exactly: %Y year, %m numeric month, %d day, %H hour, %i minute, %s second. Validate parsed results and strict SQL mode behavior when importing untrusted or inconsistent text.

## Questions with answers

1. **What does this function return?** STR_TO_DATE(text, format) parses text according to format markers and returns a temporal value.
2. **Which date/time rule matters most?** Format markers must match the input order exactly: %Y year, %m numeric month, %d day, %H hour, %i minute, %s second. Validate parsed results and strict SQL mode behavior when importing untrusted or inconsistent text.
3. **What should I do when parsing or extracting data yields an unexpected value?** Check the input type, format markers, interval units, time zone, and whether the value is a date, clock time, or duration.

## Exercises with solutions

1. **Try the function on a sample value.**

   ~~~sql
   SELECT STR_TO_DATE('2026-09-20') AS result;
   ~~~

   **Solution:** The query evaluates the function and labels its result `result`.

2. **Use it with a table column.**

   ~~~sql
   SELECT record_id, STR_TO_DATE(temporal_value) AS result
   FROM temporal_records;
   ~~~

   **Solution:** A calculated output is returned for each record.

3. **Handle a boundary case or missing value.**

   **Solution:** Preserve NULL and validate date/time ranges. Use a DATETIME when a calculation must preserve calendar-day changes.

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
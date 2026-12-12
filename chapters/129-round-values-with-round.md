# Chapter 129 - Round Values with ROUND

| Previous: [Chapter 128 - Generate Random Values with RAND](./128-generate-random-values-with-rand.md) | Next: [Chapter 130 - Read a Number's Direction with SIGN](./130-read-a-numbers-direction-with-sign.md) |

## Core idea

ROUND() rounds a number to the requested number of decimal places. Positive places keep digits after the decimal; zero rounds to an integer; negative places round digits to the left of the decimal.

## Syntax

~~~sql
ROUND(number [, decimal_places])
~~~

## Worked examples

~~~sql
SELECT ROUND(12.345, 2) AS result;
~~~

**Result:** 12.35

~~~sql
SELECT ROUND(12.345, 1) AS result;
~~~

**Result:** 12.3

~~~sql
SELECT ROUND(12.5) AS result;
~~~

**Result:** 13

~~~sql
SELECT ROUND(1234, -2) AS result;
~~~

**Result:** 1200

~~~sql
SELECT ROUND(15.678, 0) AS result;
~~~

**Result:** 16

## Applying it to table data

Use an alias that explains the unit or meaning of a calculated result. This makes a query easier to review and its output easier to understand.

~~~sql
SELECT record_id, ROUND(measurement) AS calculated_value
FROM measurements;
~~~

## Common mistakes

ROUND() changes the returned value; it is different from formatting-only display. Exact DECIMAL and approximate floating-point inputs can behave differently at halfway cases, so store financial values as DECIMAL and test the chosen rule.

## Questions with answers

1. **What does this function do?** ROUND() rounds a number to the requested number of decimal places.
2. **What input detail matters most?** ROUND() changes the returned value; it is different from formatting-only display. Exact DECIMAL and approximate floating-point inputs can behave differently at halfway cases, so store financial values as DECIMAL and test the chosen rule.
3. **How can the result be used in a query?** Put a number or column expression inside the function and select it with a descriptive alias.

## Exercises with solutions

1. **Evaluate one value.**

   ~~~sql
   SELECT ROUND(2) AS result;
   ~~~

   **Solution:** The function is evaluated for 2 and the output column is named `result`.

2. **Apply the function to stored values.**

   ~~~sql
   SELECT record_id, ROUND(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** The query returns one calculated output for each row.

3. **Choose appropriate handling for a boundary or NULL case.**

   **Solution:** Apply the input rule described above. Keep NULL as NULL unless the data rules explicitly define a fallback.

## Coding challenge with solution

**Challenge:** Display each invoice's tax rounded to two decimal places while preserving the unrounded calculation as a separate column.

~~~sql
SELECT invoice_id,
       subtotal * tax_rate AS raw_tax,
       ROUND(subtotal * tax_rate, 2) AS tax_to_charge
FROM invoices;
~~~

**Why it works:** It expresses the requested calculation directly and names the result so the output is easy to interpret.

| Previous: [Chapter 128 - Generate Random Values with RAND](./128-generate-random-values-with-rand.md) | Next: [Chapter 130 - Read a Number's Direction with SIGN](./130-read-a-numbers-direction-with-sign.md) |
## References

- [ROUND() function](https://dev.mysql.com/doc/refman/8.4/en/mathematical-functions.html#function_round)

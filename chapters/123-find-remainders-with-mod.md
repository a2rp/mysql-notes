# Chapter 123 - Find Remainders with MOD

| Previous: [Chapter 122 - Find the Minimum with MIN](./122-find-the-minimum-with-min.md) | Next: [Chapter 124 - Use the Constant PI](./124-use-the-constant-pi.md) |

## Core idea

MOD(dividend, divisor) returns the remainder after division. It is useful for grouping repeating cycles, checking even/odd values, and splitting quantities.

## Syntax

~~~sql
MOD(dividend, divisor)
~~~

## Worked examples

~~~sql
SELECT MOD(17, 5) AS remainder;
~~~

**Result:** 2

~~~sql
SELECT MOD(20, 4) AS remainder;
~~~

**Result:** 0

~~~sql
SELECT MOD(17, -5) AS remainder;
~~~

**Result:** 2

~~~sql
SELECT MOD(-17, 5) AS remainder;
~~~

**Result:** -2; the remainder follows the dividend's sign

~~~sql
SELECT MOD(17, 0) AS remainder;
~~~

**Result:** NULL

## Applying it to table data

Give calculated columns clear aliases. If the function is an aggregate, pair it with GROUP BY to summarize categories and use HAVING to filter the resulting groups.

~~~sql
SELECT MOD(value) AS calculated_value
FROM measurements;
~~~

## Common mistakes

A zero divisor produces NULL. For negative dividends, the remainder can be negative. `%` is an operator form of modulo; choose whichever makes the expression clearest.

## Questions with answers

1. **What does this function calculate?** MOD(dividend, divisor) returns the remainder after division.
2. **How does it treat missing or invalid input?** A zero divisor produces NULL. For negative dividends, the remainder can be negative. `%` is an operator form of modulo; choose whichever makes the expression clearest.
3. **How can I use it on a table?** Put a column or expression inside the function call and give the result a descriptive alias.

## Exercises with solutions

1. **Evaluate a simple example.**

   ~~~sql
   SELECT MOD(2) AS result;
   ~~~

   **Solution:** The query evaluates the function for the given value and labels the output `result`.

2. **Apply the function to every row.**

   ~~~sql
   SELECT record_id, MOD(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** Each matching row receives its own calculated value.

3. **Explain a boundary case.** Use the examples above to identify what happens for a missing value, empty result, or special input.

   **Solution:** Follow the function-specific rule in the common mistakes section; do not assume NULL means zero.

## Coding challenge with solution

**Challenge:** Label each order number as even or odd, and also calculate the remainder when divided into groups of 10.

~~~sql
SELECT order_id,
       CASE WHEN MOD(order_id, 2) = 0 THEN 'even' ELSE 'odd' END AS parity,
       MOD(order_id, 10) AS last_digit
FROM orders;
~~~

**Why it works:** The query uses the function at the right scope, labels the result clearly, and observes its input and NULL behavior.

| Previous: [Chapter 122 - Find the Minimum with MIN](./122-find-the-minimum-with-min.md) | Next: [Chapter 124 - Use the Constant PI](./124-use-the-constant-pi.md) |
## References

- [MOD() function](https://dev.mysql.com/doc/refman/8.4/en/mathematical-functions.html#function_mod)

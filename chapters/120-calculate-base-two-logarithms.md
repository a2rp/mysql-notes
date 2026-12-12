# Chapter 120 - Calculate Base-Two Logarithms

| Previous: [Chapter 119 - Calculate Base-Ten Logarithms](./119-calculate-base-ten-logarithms.md) | Next: [Chapter 121 - Find the Maximum with MAX](./121-find-the-maximum-with-max.md) |

## Core idea

LOG2(x) returns the logarithm to base 2. It is especially useful for reasoning about powers of two, doubling, and binary-sized quantities.

## Syntax

~~~sql
LOG2(number)
~~~

## Worked examples

~~~sql
SELECT LOG2(1) AS result;
~~~

**Result:** 0

~~~sql
SELECT LOG2(2) AS result;
~~~

**Result:** 1

~~~sql
SELECT LOG2(8) AS result;
~~~

**Result:** 3

~~~sql
SELECT LOG2(1024) AS result;
~~~

**Result:** 10

~~~sql
SELECT LOG2(0) AS result;
~~~

**Result:** NULL because the logarithm is undefined for zero

## Applying it to table data

Give calculated columns clear aliases. If the function is an aggregate, pair it with GROUP BY to summarize categories and use HAVING to filter the resulting groups.

~~~sql
SELECT LOG2(value) AS calculated_value
FROM measurements;
~~~

## Common mistakes

The input must be positive. Results need not be whole numbers: LOG2(12) is between 3 and 4. Use POW(2, exponent) for the inverse operation.

## Questions with answers

1. **What does this function calculate?** LOG2(x) returns the logarithm to base 2.
2. **How does it treat missing or invalid input?** The input must be positive. Results need not be whole numbers: LOG2(12) is between 3 and 4. Use POW(2, exponent) for the inverse operation.
3. **How can I use it on a table?** Put a column or expression inside the function call and give the result a descriptive alias.

## Exercises with solutions

1. **Evaluate a simple example.**

   ~~~sql
   SELECT LOG2(2) AS result;
   ~~~

   **Solution:** The query evaluates the function for the given value and labels the output `result`.

2. **Apply the function to every row.**

   ~~~sql
   SELECT record_id, LOG2(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** Each matching row receives its own calculated value.

3. **Explain a boundary case.** Use the examples above to identify what happens for a missing value, empty result, or special input.

   **Solution:** Follow the function-specific rule in the common mistakes section; do not assume NULL means zero.

## Coding challenge with solution

**Challenge:** Calculate how many powers-of-two units each positive byte count represents.

~~~sql
SELECT file_id, byte_count,
       CASE WHEN byte_count > 0 THEN LOG2(byte_count) ELSE NULL END AS log2_bytes
FROM files;
~~~

**Why it works:** The query uses the function at the right scope, labels the result clearly, and observes its input and NULL behavior.

| Previous: [Chapter 119 - Calculate Base-Ten Logarithms](./119-calculate-base-ten-logarithms.md) | Next: [Chapter 121 - Find the Maximum with MAX](./121-find-the-maximum-with-max.md) |
## References

- [LOG2() function](https://dev.mysql.com/doc/refman/8.4/en/mathematical-functions.html#function_log2)

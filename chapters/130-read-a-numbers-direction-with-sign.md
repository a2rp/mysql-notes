# Chapter 130 - Read a Number's Direction with SIGN

| Previous: [Chapter 129 - Round Values with ROUND](./129-round-values-with-round.md) | Next: [Chapter 131 - Calculate Sine with SIN](./131-calculate-sine-with-sin.md) |

## Core idea

SIGN() reduces a numeric value to its direction: -1 for a negative value, 0 for zero, and 1 for a positive value.

## Syntax

~~~sql
SIGN(number)
~~~

## Worked examples

~~~sql
SELECT SIGN(-25) AS direction;
~~~

**Result:** -1

~~~sql
SELECT SIGN(0) AS direction;
~~~

**Result:** 0

~~~sql
SELECT SIGN(8.2) AS direction;
~~~

**Result:** 1

~~~sql
SELECT SIGN(balance_change) AS direction FROM accounts;
~~~

**Result:** Direction indicator for each change

~~~sql
SELECT SIGN(NULL) AS direction;
~~~

**Result:** NULL

## Applying it to table data

Use an alias that explains the unit or meaning of a calculated result. This makes a query easier to review and its output easier to understand.

~~~sql
SELECT record_id, SIGN(measurement) AS calculated_value
FROM measurements;
~~~

## Common mistakes

SIGN() keeps only direction and discards magnitude. Use it when a compact negative/zero/positive classification is useful, but keep the original value for actual amounts.

## Questions with answers

1. **What does this function do?** SIGN() reduces a numeric value to its direction: -1 for a negative value, 0 for zero, and 1 for a positive value.
2. **What input detail matters most?** SIGN() keeps only direction and discards magnitude. Use it when a compact negative/zero/positive classification is useful, but keep the original value for actual amounts.
3. **How can the result be used in a query?** Put a number or column expression inside the function and select it with a descriptive alias.

## Exercises with solutions

1. **Evaluate one value.**

   ~~~sql
   SELECT SIGN(2) AS result;
   ~~~

   **Solution:** The function is evaluated for 2 and the output column is named `result`.

2. **Apply the function to stored values.**

   ~~~sql
   SELECT record_id, SIGN(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** The query returns one calculated output for each row.

3. **Choose appropriate handling for a boundary or NULL case.**

   **Solution:** Apply the input rule described above. Keep NULL as NULL unless the data rules explicitly define a fallback.

## Coding challenge with solution

**Challenge:** Classify each account balance change as debit, unchanged, or credit.

~~~sql
SELECT account_id, balance_change,
       CASE SIGN(balance_change)
           WHEN -1 THEN 'debit'
           WHEN 0 THEN 'unchanged'
           WHEN 1 THEN 'credit'
           ELSE 'unknown'
       END AS change_type
FROM account_changes;
~~~

**Why it works:** It expresses the requested calculation directly and names the result so the output is easy to interpret.

| Previous: [Chapter 129 - Round Values with ROUND](./129-round-values-with-round.md) | Next: [Chapter 131 - Calculate Sine with SIN](./131-calculate-sine-with-sin.md) |
## References

- [SIGN() function](https://dev.mysql.com/doc/refman/8.4/en/mathematical-functions.html#function_sign)

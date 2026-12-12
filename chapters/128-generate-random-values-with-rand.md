# Chapter 128 - Generate Random Values with RAND

| Previous: [Chapter 127 - Convert Degrees to Radians](./127-convert-degrees-to-radians.md) | Next: [Chapter 129 - Round Values with ROUND](./129-round-values-with-round.md) |

## Core idea

RAND() returns a pseudo-random floating-point value greater than or equal to 0 and less than 1. An optional seed makes a sequence reproducible for testing.

## Syntax

~~~sql
RAND() | RAND(seed)
~~~

## Worked examples

~~~sql
SELECT RAND() AS sample;
~~~

**Result:** A value from 0 inclusive to 1 exclusive

~~~sql
SELECT FLOOR(RAND() * 10) AS digit_0_to_9;
~~~

**Result:** An integer from 0 through 9

~~~sql
SELECT FLOOR(1 + RAND() * 6) AS die_roll;
~~~

**Result:** An integer from 1 through 6

~~~sql
SELECT RAND(42) AS repeatable_sample;
~~~

**Result:** A reproducible pseudo-random value for the same seed and execution pattern

~~~sql
SELECT item_id FROM items ORDER BY RAND() LIMIT 3;
~~~

**Result:** Three randomly ordered rows; can be expensive on large tables

## Applying it to table data

Use an alias that explains the unit or meaning of a calculated result. This makes a query easier to review and its output easier to understand.

~~~sql
SELECT record_id, RAND(measurement) AS calculated_value
FROM measurements;
~~~

## Common mistakes

RAND() is pseudo-random and is not suitable for security tokens, passwords, or cryptographic choices. ORDER BY RAND() may sort many rows, so it is a poor sampling strategy for a very large table.

## Questions with answers

1. **What does this function do?** RAND() returns a pseudo-random floating-point value greater than or equal to 0 and less than 1.
2. **What input detail matters most?** RAND() is pseudo-random and is not suitable for security tokens, passwords, or cryptographic choices. ORDER BY RAND() may sort many rows, so it is a poor sampling strategy for a very large table.
3. **How can the result be used in a query?** Put a number or column expression inside the function and select it with a descriptive alias.

## Exercises with solutions

1. **Evaluate one value.**

   ~~~sql
   SELECT RAND(2) AS result;
   ~~~

   **Solution:** The function is evaluated for 2 and the output column is named `result`.

2. **Apply the function to stored values.**

   ~~~sql
   SELECT record_id, RAND(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** The query returns one calculated output for each row.

3. **Choose appropriate handling for a boundary or NULL case.**

   **Solution:** Apply the input rule described above. Keep NULL as NULL unless the data rules explicitly define a fallback.

## Coding challenge with solution

**Challenge:** Generate one simulated six-sided die roll for each player record.

~~~sql
SELECT player_id,
       FLOOR(1 + RAND() * 6) AS die_roll
FROM players;
~~~

**Why it works:** It expresses the requested calculation directly and names the result so the output is easy to interpret.

| Previous: [Chapter 127 - Convert Degrees to Radians](./127-convert-degrees-to-radians.md) | Next: [Chapter 129 - Round Values with ROUND](./129-round-values-with-round.md) |
## References

- [RAND() function](https://dev.mysql.com/doc/refman/8.4/en/mathematical-functions.html#function_rand)

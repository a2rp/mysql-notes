# Chapter 107 - Use CEILING as an Alias for CEIL

| Previous: [Chapter 106 - Round Up with CEIL](./106-round-up-with-ceil.md) | Next: [Chapter 108 - Calculate Cosine with COS](./108-calculate-cosine-with-cos.md) |

## Core idea

CEILING() and CEIL() have the same behavior: return the smallest integer not less than the input. Choose either spelling consistently in a project.

## Syntax

~~~sql
CEILING(number)
~~~

## Worked examples

~~~sql
SELECT CEILING(3.2) AS rounded;
~~~

**Result:** 4

~~~sql
SELECT CEILING(3.0) AS rounded;
~~~

**Result:** 3

~~~sql
SELECT CEILING(-3.2) AS rounded;
~~~

**Result:** -3

~~~sql
SELECT CEILING(price / 25.0) AS packs FROM products;
~~~

**Result:** Whole packs needed for each product price

~~~sql
SELECT CEIL(3.2) = CEILING(3.2) AS same_result;
~~~

**Result:** 1 (true)

## Practical use

A calculated value is most useful when its units and meaning are clear. Use a descriptive alias, validate inputs when the function has a restricted domain, and combine this function with other expressions only when the calculation remains understandable.

~~~sql
SELECT CEILING(value) AS calculated_value
FROM measurements
WHERE value IS NOT NULL;
~~~

## Common mistakes

This function is an alias, not a different rounding rule. Both round toward positive infinity, so negative inputs are a useful check when comparing it with ROUND() or FLOOR().

## Questions with answers

1. **What does this function return?** CEILING() and CEIL() have the same behavior: return the smallest integer not less than the input.
2. **What unit or input rule should I remember?** This function is an alias, not a different rounding rule. Both round toward positive infinity, so negative inputs are a useful check when comparing it with ROUND() or FLOOR().
3. **How can I apply it to every row?** Put a column expression inside the function in a SELECT list, then name the result with `AS`.

## Exercises with solutions

1. **Evaluate the function for a simple value.**

   ~~~sql
   SELECT CEILING(2) AS result;
   ~~~

   **Solution:** The query evaluates the function for 2 and labels the result `result`.

2. **Apply it to a table column.**

   ~~~sql
   SELECT record_id, CEILING(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** The function is evaluated once for each row returned by the query.

3. **Handle a missing or invalid value thoughtfully.** Check whether the argument is NULL or outside the function's allowed domain before calculating. Do not silently replace missing data with zero unless zero has the correct meaning.

   **Solution:** Use a `CASE` expression for domain validation. Use `COALESCE()` only when a default is a documented part of the rule.

## Coding challenge with solution

**Challenge:** For each shipment, calculate full crates needed at 24 units per crate using CEILING().

~~~sql
SELECT shipment_id, units,
       CEILING(units / 24.0) AS crates_needed
FROM shipments;
~~~

**Why it works:** The query calculates the requested value for each relevant row, gives the result a useful name, and follows the function's input rules.

| Previous: [Chapter 106 - Round Up with CEIL](./106-round-up-with-ceil.md) | Next: [Chapter 108 - Calculate Cosine with COS](./108-calculate-cosine-with-cos.md) |
## References

- [CEILING() function](https://dev.mysql.com/doc/refman/8.4/en/mathematical-functions.html#function_ceiling)

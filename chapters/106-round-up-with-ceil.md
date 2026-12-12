# Chapter 106 - Round Up with CEIL

| Previous: [Chapter 105 - Calculate Averages with AVG](./105-calculate-averages-with-avg.md) | Next: [Chapter 107 - Use CEILING as an Alias for CEIL](./107-use-ceiling-as-an-alias-for-ceil.md) |

## Core idea

CEIL() returns the smallest integer that is greater than or equal to its input. This is rounding toward positive infinity, not simply increasing the magnitude.

## Syntax

~~~sql
CEIL(number)
~~~

## Worked examples

~~~sql
SELECT CEIL(4.01) AS rounded;
~~~

**Result:** 5

~~~sql
SELECT CEIL(4.00) AS rounded;
~~~

**Result:** 4

~~~sql
SELECT CEIL(-4.01) AS rounded;
~~~

**Result:** -4

~~~sql
SELECT CEIL(-4.00) AS rounded;
~~~

**Result:** -4

~~~sql
SELECT CEIL(price / 10) AS groups_of_ten FROM products;
~~~

**Result:** Number of ten-unit groups needed to cover each price

## Practical use

A calculated value is most useful when its units and meaning are clear. Use a descriptive alias, validate inputs when the function has a restricted domain, and combine this function with other expressions only when the calculation remains understandable.

~~~sql
SELECT CEIL(value) AS calculated_value
FROM measurements
WHERE value IS NOT NULL;
~~~

## Common mistakes

Negative values round toward positive infinity: CEIL(-4.01) is -4. Use CEIL() for cases such as the number of whole boxes or pages needed to hold a quantity.

## Questions with answers

1. **What does this function return?** CEIL() returns the smallest integer that is greater than or equal to its input.
2. **What unit or input rule should I remember?** Negative values round toward positive infinity: CEIL(-4.01) is -4. Use CEIL() for cases such as the number of whole boxes or pages needed to hold a quantity.
3. **How can I apply it to every row?** Put a column expression inside the function in a SELECT list, then name the result with `AS`.

## Exercises with solutions

1. **Evaluate the function for a simple value.**

   ~~~sql
   SELECT CEIL(2) AS result;
   ~~~

   **Solution:** The query evaluates the function for 2 and labels the result `result`.

2. **Apply it to a table column.**

   ~~~sql
   SELECT record_id, CEIL(measurement) AS result
   FROM measurements;
   ~~~

   **Solution:** The function is evaluated once for each row returned by the query.

3. **Handle a missing or invalid value thoughtfully.** Check whether the argument is NULL or outside the function's allowed domain before calculating. Do not silently replace missing data with zero unless zero has the correct meaning.

   **Solution:** Use a `CASE` expression for domain validation. Use `COALESCE()` only when a default is a documented part of the rule.

## Coding challenge with solution

**Challenge:** Calculate the number of 12-item cartons needed for each order, including a partial carton as one full carton.

~~~sql
SELECT order_id, item_count,
       CEIL(item_count / 12.0) AS cartons_needed
FROM orders;
~~~

**Why it works:** The query calculates the requested value for each relevant row, gives the result a useful name, and follows the function's input rules.

| Previous: [Chapter 105 - Calculate Averages with AVG](./105-calculate-averages-with-avg.md) | Next: [Chapter 107 - Use CEILING as an Alias for CEIL](./107-use-ceiling-as-an-alias-for-ceil.md) |
## References

- [CEIL() function](https://dev.mysql.com/doc/refman/8.4/en/mathematical-functions.html#function_ceil)

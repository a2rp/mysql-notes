# Chapter 100 - Find Distance from Zero with ABS

| Previous: [Chapter 099 - Convert Text to Uppercase with UPPER](./099-convert-text-to-uppercase-with-upper.md) | Next: [Chapter 101 - Calculate Inverse Cosine with ACOS](./101-calculate-inverse-cosine-with-acos.md) |

## Core idea

ABS() returns the absolute value of a number: its distance from zero without a positive or negative direction. For example, -12 and 12 are both 12 units from zero. This is useful for measuring a difference while preserving the original signed value separately.

## Syntax

~~~sql
ABS(number)
~~~

## Worked examples

~~~sql
SELECT ABS(-18) AS distance_from_zero;
~~~

**Result:** `18`.

~~~sql
SELECT ABS(7.25) AS distance_from_zero;
~~~

**Result:** `7.25`. Decimal precision is retained.

~~~sql
SELECT ABS(7 - 12) AS size_of_difference;
~~~

**Result:** `5`. The subtraction is -5, and ABS() returns its magnitude.

~~~sql
SELECT item_name, stock_change, ABS(stock_change) AS change_size
FROM inventory;
~~~

**Result:** Each inventory row keeps its signed change and adds a non-negative magnitude.

~~~sql
SELECT order_id, ABS(total - 100) AS distance_from_target
FROM orders
WHERE total IS NOT NULL;
~~~

**Result:** Each non-NULL total is compared to a target of 100.

## When to use ABS()

Apply ABS() when direction is irrelevant to the measurement: a distance, size of a discrepancy, or magnitude of a change. Keep the signed source column if you also need to know whether the value was above or below the target.

~~~sql
SELECT product_id, price - 50 AS signed_difference,
       ABS(price - 50) AS difference_magnitude
FROM products;
~~~

## Common mistakes

- ABS() removes direction. `ABS(-8)` and `ABS(8)` both produce 8.
- NULL remains NULL; it is not interpreted as zero.
- For values whose positive counterpart exceeds the numeric type's range, the calculation can overflow.
- Do not apply ABS() to money just to hide a negative balance. First decide whether a negative value is meaningful.

## Questions with answers

1. **What does ABS(-14) return?** It returns `14`, because the distance from -14 to zero is 14.
2. **Does ABS(4.6) discard the decimal part?** No. It returns `4.6`.
3. **Can ABS() tell whether a number was originally negative?** No. Keep the source value or test `number < 0` before converting it.

## Exercises with solutions

1. **Return the magnitude of -32.**

   ~~~sql
   SELECT ABS(-32) AS magnitude;
   ~~~

   **Solution:** The result is `32`.

2. **Show each device reading's absolute difference from 75.**

   ~~~sql
   SELECT device_id, ABS(reading - 75) AS distance_from_target
   FROM readings;
   ~~~

   **Solution:** Subtracting 75 gives a signed difference; ABS() converts it to a distance.

3. **Keep the direction and magnitude of each delivery's delay.**

   ~~~sql
   SELECT delivery_id, delay_minutes, ABS(delay_minutes) AS delay_magnitude
   FROM deliveries;
   ~~~

   **Solution:** `delay_minutes` preserves early/late direction while `delay_magnitude` reports size.

## Coding challenge with solution

**Challenge:** For every sensor, show its reading, how far it is from a target of 20, and whether it is above, below, or exactly at the target.

~~~sql
SELECT sensor_id, reading,
       ABS(reading - 20) AS distance_from_target,
       CASE
           WHEN reading > 20 THEN 'above'
           WHEN reading < 20 THEN 'below'
           ELSE 'at target'
       END AS position
FROM sensor_readings;
~~~

**Why this works:** ABS() measures distance while CASE retains the direction that ABS() alone would lose.

| Previous: [Chapter 099 - Convert Text to Uppercase with UPPER](./099-convert-text-to-uppercase-with-upper.md) | Next: [Chapter 101 - Calculate Inverse Cosine with ACOS](./101-calculate-inverse-cosine-with-acos.md) |
## References

- [ABS() function](https://dev.mysql.com/doc/refman/8.4/en/mathematical-functions.html#function_abs)

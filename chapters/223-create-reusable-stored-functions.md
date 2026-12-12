# Chapter 223 - Create Reusable Stored Functions

| [Previous: Chapter 222 - Back Up and Restore a Database](./222-back-up-and-restore-a-database.md) | [Next: Chapter 224 - Design Relational Schemas and Normalize Data](./224-design-relational-schemas-and-normalize-data.md) |

**Course section:** Advanced SQL topics
**Prerequisites:** CREATE ROUTINE, parameters, data types, and basic SELECT expressions
**Core idea:** A stored function is a named database routine that accepts inputs and returns one value. You can use it inside SQL expressions.

## Function or procedure?

A stored function returns a value through `RETURN`, so a query can call it in a SELECT list, filter, or other expression. A stored procedure is called with `CALL` and can perform a sequence of operations or return result sets.

Choose a function for a reusable calculation or transformation. Keep a function focused and predictable so that a reader can understand what value it returns.

## Create a simple function

MySQL uses `DELIMITER` in the command-line client to let a routine body contain semicolons. The delimiter command is a client instruction; it is not sent as SQL to the server.

~~~sql
DELIMITER //
CREATE FUNCTION add_tax(amount DECIMAL(10,2), tax_rate DECIMAL(5,4))
RETURNS DECIMAL(10,2)
DETERMINISTIC
NO SQL
BEGIN
  RETURN ROUND(amount * tax_rate, 2);
END//
DELIMITER ;
~~~

Call the function in a query:

~~~sql
SELECT add_tax(100.00, 0.08) AS tax_amount;
~~~

This returns `8.00`. The function returns the tax amount only; it does not add the original amount to produce a final price.

## Use a function with table data

Suppose a table contains a product price and tax rate:

~~~sql
SELECT
  product_name,
  price,
  add_tax(price, tax_rate) AS tax_amount,
  price + add_tax(price, tax_rate) AS price_with_tax
FROM products;
~~~

A stored function can be used anywhere an expression of the matching return type is accepted. When called for many rows, the function runs for each row, so consider its cost.

## Validate inputs and return a useful result

A function can branch and return different results. This example returns NULL for a negative distance rather than labeling it as a valid duration.

~~~sql
DELIMITER //
CREATE FUNCTION minutes_for_trip(distance_km DECIMAL(8,2), speed_kph DECIMAL(8,2))
RETURNS DECIMAL(8,2)
DETERMINISTIC
NO SQL
BEGIN
  IF distance_km < 0 OR speed_kph <= 0 THEN
    RETURN NULL;
  END IF;

  RETURN ROUND(distance_km / speed_kph * 60, 2);
END//
DELIMITER ;
~~~

Example calls:

~~~sql
SELECT minutes_for_trip(12, 40) AS estimated_minutes;
SELECT minutes_for_trip(12, 0) AS invalid_speed_result;
~~~

The first result is `18.00`; the second is NULL. In a real application, decide whether invalid input should instead raise an error, and document that behavior clearly.

## Understand routine characteristics

Characteristics describe whether a function is predictable and whether it reads or writes data.

- `DETERMINISTIC` means the same inputs always produce the same result under the function's definition. Pure arithmetic functions are often deterministic.
- `NOT DETERMINISTIC` means the result can vary, for example when it depends on the current time or random values.
- `NO SQL` says the routine does not read or write SQL data.
- `READS SQL DATA` describes a routine that reads data.
- `MODIFIES SQL DATA` describes a routine that changes data.

Declare characteristics truthfully. They are not substitutes for testing, security, or permission checks.

## Inspect and remove a function

~~~sql
SHOW FUNCTION STATUS WHERE Db = DATABASE();
SHOW CREATE FUNCTION add_tax;
DROP FUNCTION IF EXISTS add_tax;
~~~

Dropping a function removes its definition. Queries, views, or application code that depend on it may then fail, so check its callers before removing it.

## Function design limits and cautions

- A function returns one value, not a table of result rows.
- Keep calculations narrow and give the return type enough precision for valid results.
- Avoid hidden changes to data in a function intended to calculate a value.
- A function called once per row can add noticeable work to a large query.
- MySQL applies restrictions to statements that stored functions can execute; use a procedure when the task is better expressed as an operation sequence.
- Creating routines may require the `CREATE ROUTINE` privilege, and server settings can affect routine creation or execution.
- Use names that communicate the returned value, such as `tax_amount` or `minutes_for_trip`.

## Worked example: convert a score into a label

Create a deterministic function that maps a score from 0 to 100 to a grade label.

~~~sql
DELIMITER //
CREATE FUNCTION score_label(score_value INT)
RETURNS VARCHAR(12)
DETERMINISTIC
NO SQL
BEGIN
  IF score_value < 0 OR score_value > 100 THEN
    RETURN 'Invalid';
  ELSEIF score_value >= 90 THEN
    RETURN 'Excellent';
  ELSEIF score_value >= 70 THEN
    RETURN 'Good';
  ELSEIF score_value >= 50 THEN
    RETURN 'Pass';
  ELSE
    RETURN 'Retry';
  END IF;
END//
DELIMITER ;

SELECT score_label(92) AS result;
~~~

The result is `Excellent`. The order of conditions matters: the highest range is checked first.

## Quick questions with answers

1. **What must a stored function provide?**
   A return type and a value returned by `RETURN`.

2. **How do you call a stored function in a query?**
   Use its name with arguments, such as `SELECT add_tax(100, 0.08);`.

3. **What is the `DELIMITER` command for in the MySQL client?**
   It changes the client-side statement terminator while entering a routine body containing semicolons.

4. **What does DETERMINISTIC claim?**
   That the same inputs always produce the same result according to the function's definition.

5. **When might a procedure be a better fit?**
   When the task is an operation sequence or needs to return a result set rather than one expression value.

## Exercises with solutions

### Exercise 1: convert hours to minutes

Create a deterministic function `hours_to_minutes` that accepts a decimal number of hours and returns the number of minutes rounded to a whole number.

**Solution:**

~~~sql
DELIMITER //
CREATE FUNCTION hours_to_minutes(hours_value DECIMAL(8,2))
RETURNS INT
DETERMINISTIC
NO SQL
BEGIN
  RETURN ROUND(hours_value * 60);
END//
DELIMITER ;

SELECT hours_to_minutes(1.5) AS minutes;
~~~

The query returns `90`.

### Exercise 2: explain a routine characteristic

Should a function that uses the current date be labeled DETERMINISTIC?

**Solution:** No. The same arguments can produce different results on different dates, so it is not deterministic.

### Exercise 3: remove a practice function

Remove `hours_to_minutes` only if it exists.

**Solution:**

~~~sql
DROP FUNCTION IF EXISTS hours_to_minutes;
~~~

## Coding challenge: shipping fee calculator

Create a function that returns a shipping fee: 0 for orders of 100 or more, 8 for smaller nonnegative totals, and NULL for a negative total. Then query it for several amounts.

**Solved solution:**

~~~sql
DELIMITER //
CREATE FUNCTION shipping_fee(order_total DECIMAL(10,2))
RETURNS DECIMAL(6,2)
DETERMINISTIC
NO SQL
BEGIN
  IF order_total < 0 THEN
    RETURN NULL;
  ELSEIF order_total >= 100 THEN
    RETURN 0.00;
  ELSE
    RETURN 8.00;
  END IF;
END//
DELIMITER ;

SELECT
  shipping_fee(125.00) AS fee_for_large_order,
  shipping_fee(45.00) AS fee_for_small_order,
  shipping_fee(-2.00) AS fee_for_invalid_total;
~~~

Expected results: `0.00`, `8.00`, and NULL, respectively.

## Key takeaways

- A stored function accepts arguments and returns one typed value.
- Functions can be called in SELECT expressions and other compatible SQL expressions.
- Declare determinism and data-access characteristics accurately.
- Keep functions focused, predictable, and efficient when used over many rows.

| [Previous: Chapter 222 - Back Up and Restore a Database](./222-back-up-and-restore-a-database.md) | [Next: Chapter 224 - Design Relational Schemas and Normalize Data](./224-design-relational-schemas-and-normalize-data.md) |
## References

- [CREATE FUNCTION statement](https://dev.mysql.com/doc/refman/8.4/en/create-procedure.html)

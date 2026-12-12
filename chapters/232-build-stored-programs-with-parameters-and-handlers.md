# Chapter 232 - Build Stored Programs with Parameters and Handlers

| [Previous: Chapter 231 - Import and Export CSV Data](./231-import-and-export-csv-data.md) | [All chapters](./) | [Next: Chapter 233 - Inspect Database Metadata and Performance](./233-inspect-database-metadata-and-performance.md) |

**Course section:** Database design and operations
**Prerequisites:** Stored procedures, stored functions, variables, and transactions
**Core idea:** Stored program parameters move values into and out of procedures. Handlers respond to conditions, while cursors process query rows one at a time when a set-based query is not suitable.

## Procedure parameter modes

MySQL procedures support three parameter modes:

- `IN` passes a value into the procedure. It is the default mode.
- `OUT` returns a value to the caller.
- `INOUT` passes a value in and returns its changed value.

Functions do not use these modes; their parameters are input values and the function returns a value with `RETURN`.

## Return a calculated value with OUT

This procedure reports the number of orders for one customer:

~~~sql
DELIMITER //
CREATE PROCEDURE count_customer_orders(
  IN p_customer_id INT,
  OUT p_order_count INT
)
BEGIN
  SELECT COUNT(*)
  INTO p_order_count
  FROM orders
  WHERE customer_id = p_customer_id;
END//
DELIMITER ;
~~~

Call the procedure with a session variable to receive its OUT value:

~~~sql
CALL count_customer_orders(42, @order_count);
SELECT @order_count AS order_count;
~~~

The OUT argument is initialized inside the procedure and its final value becomes available to the caller.

## Change a value with INOUT

An INOUT parameter begins with a caller value, is modified by the procedure, and returns the change.

~~~sql
DELIMITER //
CREATE PROCEDURE add_service_fee(
  INOUT p_amount DECIMAL(10,2),
  IN p_fee DECIMAL(8,2)
)
BEGIN
  SET p_amount = p_amount + p_fee;
END//
DELIMITER ;

SET @amount = 25.00;
CALL add_service_fee(@amount, 3.50);
SELECT @amount AS amount_with_fee;
~~~

The result is `28.50`. INOUT is useful when a procedure intentionally transforms a caller-supplied value; do not use it when a normal function return would be clearer.

## Use local variables and validation

Variables declared inside a BEGIN...END block are local to that block. All declarations must appear at the start of the block, before executable statements.

~~~sql
DELIMITER //
CREATE PROCEDURE get_discounted_price(
  IN p_price DECIMAL(10,2),
  IN p_rate DECIMAL(5,4),
  OUT p_result DECIMAL(10,2)
)
BEGIN
  DECLARE v_discount DECIMAL(10,2) DEFAULT 0;

  IF p_price < 0 OR p_rate < 0 OR p_rate > 1 THEN
    SIGNAL SQLSTATE '45000'
      SET MESSAGE_TEXT = 'Price or discount rate is outside the allowed range';
  END IF;

  SET v_discount = p_price * p_rate;
  SET p_result = ROUND(p_price - v_discount, 2);
END//
DELIMITER ;
~~~

`SIGNAL` raises an application-level SQL error. Validate boundaries that matter to the task, and define how callers should handle failure.

## Handle expected conditions

A handler specifies what the procedure does when a condition occurs. `CONTINUE` resumes after the statement that raised the condition; `EXIT` leaves the current BEGIN...END block.

~~~sql
DELIMITER //
CREATE PROCEDURE find_optional_note(
  IN p_note_id INT,
  OUT p_note_text VARCHAR(200)
)
BEGIN
  DECLARE CONTINUE HANDLER FOR NOT FOUND
    SET p_note_text = 'No matching note';

  SET p_note_text = NULL;

  SELECT note_text
  INTO p_note_text
  FROM notes
  WHERE note_id = p_note_id;
END//
DELIMITER ;
~~~

The `NOT FOUND` handler runs if SELECT...INTO finds no row. If the handler is not defined, a no-row condition may make the routine fail.

To clean up and pass a SQL error to the caller, an EXIT handler can use RESIGNAL:

~~~sql
DELIMITER //
CREATE PROCEDURE guarded_task()
BEGIN
  DECLARE EXIT HANDLER FOR SQLEXCEPTION
  BEGIN
    -- Put required cleanup here.
    RESIGNAL;
  END;

  -- Routine statements go here.
  SELECT 1;
END//
DELIMITER ;
~~~

Do not add a ROLLBACK handler unless the procedure owns the transaction boundary. A rollback inside a helper procedure could undo work the caller intended to control.

## Use a cursor only when row-by-row work is needed

SQL is designed for set-based work: one statement can process many rows. A cursor is useful when each row requires sequential logic that cannot be expressed cleanly as a set operation, but it usually adds overhead.

This example totals payment amounts for one customer using a cursor:

~~~sql
DELIMITER //
CREATE PROCEDURE total_customer_payments(
  IN p_customer_id INT,
  OUT p_total DECIMAL(12,2)
)
BEGIN
  DECLARE v_done BOOLEAN DEFAULT FALSE;
  DECLARE v_amount DECIMAL(10,2);
  DECLARE v_running_total DECIMAL(12,2) DEFAULT 0;

  DECLARE payment_cursor CURSOR FOR
    SELECT amount
    FROM payments
    WHERE customer_id = p_customer_id;

  DECLARE CONTINUE HANDLER FOR NOT FOUND SET v_done = TRUE;

  OPEN payment_cursor;

  read_loop: LOOP
    FETCH payment_cursor INTO v_amount;
    IF v_done THEN
      LEAVE read_loop;
    END IF;

    SET v_running_total = v_running_total + v_amount;
  END LOOP;

  CLOSE payment_cursor;
  SET p_total = v_running_total;
END//
DELIMITER ;
~~~

The declaration order matters: local variables first, then cursor declarations, then handlers. For this particular calculation, a normal aggregate query is simpler and faster:

~~~sql
SELECT COALESCE(SUM(amount), 0)
FROM payments
WHERE customer_id = 42;
~~~

Prefer the set-based version unless procedural row-by-row logic is needed.

## Inspect and remove routines

~~~sql
SHOW PROCEDURE STATUS WHERE Db = DATABASE();
SHOW CREATE PROCEDURE count_customer_orders;
DROP PROCEDURE IF EXISTS count_customer_orders;
~~~

Check dependent applications and permissions before dropping a routine.

## Common mistakes

- Forgetting to pass a variable for an OUT or INOUT argument.
- Declaring variables after executable statements in a block.
- Declaring a handler before a cursor in the same block.
- Forgetting to close a cursor on every normal execution path.
- Using a cursor for work that one SELECT, UPDATE, or INSERT...SELECT can perform.
- Catching an error and hiding it instead of handling it or passing it to the caller.
- Rolling back a transaction that the caller expected to control.

## Quick questions with answers

1. **What is the default procedure parameter mode?**
   IN.

2. **What is the difference between OUT and INOUT?**
   OUT returns a value; INOUT accepts an initial value and returns its modified value.

3. **Where must local variable declarations appear?**
   At the start of their BEGIN...END block, before executable statements.

4. **What condition usually signals that a cursor has no more rows?**
   NOT FOUND, commonly handled by setting a `done` flag.

5. **Why are set-based queries preferred over cursors when possible?**
   They express work over whole row sets and typically avoid row-by-row overhead.

## Exercises with solutions

### Exercise 1: count products by category

Create a procedure that accepts a category ID and returns the number of matching products through an OUT parameter.

**Solution:**

~~~sql
DELIMITER //
CREATE PROCEDURE count_category_products(
  IN p_category_id INT,
  OUT p_count INT
)
BEGIN
  SELECT COUNT(*) INTO p_count
  FROM products
  WHERE category_id = p_category_id;
END//
DELIMITER ;

CALL count_category_products(3, @product_count);
SELECT @product_count;
~~~

### Exercise 2: handle a missing row

What handler condition can handle a SELECT...INTO that finds no row?

**Solution:** `NOT FOUND`.

### Exercise 3: choose cursor or aggregate

You need the sum of every payment for one customer. Should you use a cursor or SUM?

**Solution:** Use `SUM(amount)` because the task is a standard set-based aggregation.

## Coding challenge: safely calculate a fee

Create a procedure with an IN amount and an OUT fee. Return 0 for amounts at least 100, 8 for nonnegative smaller amounts, and raise a clear SQL error for a negative amount.

**Solved solution:**

~~~sql
DELIMITER //
CREATE PROCEDURE calculate_shipping_fee(
  IN p_amount DECIMAL(10,2),
  OUT p_fee DECIMAL(6,2)
)
BEGIN
  IF p_amount < 0 THEN
    SIGNAL SQLSTATE '45000'
      SET MESSAGE_TEXT = 'Order amount cannot be negative';
  ELSEIF p_amount >= 100 THEN
    SET p_fee = 0.00;
  ELSE
    SET p_fee = 8.00;
  END IF;
END//
DELIMITER ;

CALL calculate_shipping_fee(45.00, @fee);
SELECT @fee AS shipping_fee;
~~~

## Key takeaways

- Procedures can accept IN values and return results through OUT or INOUT parameters.
- Handlers define what happens when conditions such as NOT FOUND or SQL exceptions occur.
- Cursors process results row by row; prefer set-based SQL for ordinary aggregation and updates.
- Keep transaction ownership clear and do not silently hide errors.

| [Previous: Chapter 231 - Import and Export CSV Data](./231-import-and-export-csv-data.md) | [All chapters](./) | [Next: Chapter 233 - Inspect Database Metadata and Performance](./233-inspect-database-metadata-and-performance.md) |
## References

- [Stored programs](https://dev.mysql.com/doc/refman/8.4/en/stored-programs.html)

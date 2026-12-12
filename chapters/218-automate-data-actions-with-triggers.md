# Chapter 218 - Automate Data Actions with Triggers

| [Previous: Chapter 217 - Analyze Rows with Window Functions](./217-analyze-rows-with-window-functions.md) | [Next: Chapter 219 - Work with JSON Data](./219-work-with-json-data.md) |

**Course section:** Advanced SQL topics
**Prerequisites:** CREATE TABLE, INSERT, UPDATE, DELETE, and transactions
**Core idea:** A trigger is a named block of SQL that runs automatically when a specified table event occurs.

## What a trigger does

A trigger is attached to one table and one event. MySQL triggers run once for each affected row, either immediately before or after an INSERT, UPDATE, or DELETE.

| Timing | Events | Typical use |
| --- | --- | --- |
| BEFORE | INSERT, UPDATE, DELETE | Validate or adjust values before they are stored |
| AFTER | INSERT, UPDATE, DELETE | Record an audit entry after a change succeeds |

`NEW` represents the incoming row in INSERT and UPDATE triggers. `OLD` represents the existing row in UPDATE and DELETE triggers. For example, `NEW.email` is the new email value and `OLD.email` is the previous one.

## Create a safe practice schema

Use a disposable schema for trigger practice. The following example creates a small inventory table and an audit table.

~~~sql
CREATE TABLE inventory (
  item_id INT PRIMARY KEY,
  item_name VARCHAR(80) NOT NULL,
  quantity INT NOT NULL,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    ON UPDATE CURRENT_TIMESTAMP
);

CREATE TABLE inventory_audit (
  audit_id INT AUTO_INCREMENT PRIMARY KEY,
  item_id INT NOT NULL,
  old_quantity INT,
  new_quantity INT,
  changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
~~~

## Validate an insert with BEFORE INSERT

This trigger rejects negative stock. `SIGNAL` raises a clear database error, stopping the invalid row from being inserted.

~~~sql
DELIMITER //
CREATE TRIGGER inventory_quantity_before_insert
BEFORE INSERT ON inventory
FOR EACH ROW
BEGIN
  IF NEW.quantity < 0 THEN
    SIGNAL SQLSTATE '45000'
      SET MESSAGE_TEXT = 'Quantity cannot be negative';
  END IF;
END//
DELIMITER ;
~~~

Try valid and invalid values in a practice database:

~~~sql
INSERT INTO inventory (item_id, item_name, quantity)
VALUES (1, 'Notebook', 12);

-- This is rejected by the trigger:
INSERT INTO inventory (item_id, item_name, quantity)
VALUES (2, 'Pen', -4);
~~~

## Record changes with AFTER UPDATE

An audit trigger can preserve the before-and-after quantities whenever stock is changed.

~~~sql
DELIMITER //
CREATE TRIGGER inventory_quantity_after_update
AFTER UPDATE ON inventory
FOR EACH ROW
BEGIN
  IF OLD.quantity <> NEW.quantity THEN
    INSERT INTO inventory_audit (item_id, old_quantity, new_quantity)
    VALUES (OLD.item_id, OLD.quantity, NEW.quantity);
  END IF;
END//
DELIMITER ;
~~~

Run a small demonstration and inspect the resulting audit row:

~~~sql
UPDATE inventory
SET quantity = 9
WHERE item_id = 1;

SELECT item_id, old_quantity, new_quantity, changed_at
FROM inventory_audit;
~~~

The trigger runs as part of the same statement. If the update fails or its transaction is rolled back, its audit insert is rolled back too.

## Use OLD with deletes

An AFTER DELETE trigger can keep a record of removed rows. For this exercise, create a separate audit table rather than deleting important information.

~~~sql
CREATE TABLE removed_items (
  item_id INT,
  item_name VARCHAR(80),
  final_quantity INT,
  removed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

DELIMITER //
CREATE TRIGGER inventory_after_delete
AFTER DELETE ON inventory
FOR EACH ROW
BEGIN
  INSERT INTO removed_items (item_id, item_name, final_quantity)
  VALUES (OLD.item_id, OLD.item_name, OLD.quantity);
END//
DELIMITER ;
~~~

`OLD` is available for the deleted row; there is no `NEW` row after a deletion.

## Inspect and remove triggers

~~~sql
SHOW TRIGGERS;
SHOW CREATE TRIGGER inventory_quantity_before_insert;
DROP TRIGGER IF EXISTS inventory_quantity_before_insert;
~~~

Drop a trigger only when you intend to disable its automatic behavior. `DROP TRIGGER` does not remove the table.

## Trigger design guidelines

- Keep trigger logic short and document the event that activates it.
- Remember that one statement affecting many rows can invoke a row-level trigger many times.
- Avoid hidden, surprising changes to unrelated tables.
- Test valid, invalid, and boundary values in a disposable database.
- Prefer constraints for simple rules such as required values, uniqueness, and ranges when a constraint expresses the rule clearly.
- Avoid trying to update the same table from a trigger invoked by that table; MySQL restricts such recursive table changes.
- Check trigger definitions when investigating unexpected writes.

## Worked example: prevent an invalid price

Create a BEFORE INSERT trigger for a `products` table with a `price DECIMAL(8,2)` column. The trigger should reject a negative price.

~~~sql
DELIMITER //
CREATE TRIGGER products_price_before_insert
BEFORE INSERT ON products
FOR EACH ROW
BEGIN
  IF NEW.price < 0 THEN
    SIGNAL SQLSTATE '45000'
      SET MESSAGE_TEXT = 'Price must be zero or greater';
  END IF;
END//
DELIMITER ;
~~~

The check uses `NEW.price` because INSERT supplies a new row. If zero is also invalid, change `< 0` to `<= 0`.

## Quick questions with answers

1. **What makes a trigger run?**
   A configured INSERT, UPDATE, or DELETE event on its associated table.

2. **What does `NEW` mean in an UPDATE trigger?**
   The row values after the update.

3. **Can a BEFORE DELETE trigger inspect `OLD`?**
   Yes. It can inspect the row about to be deleted.

4. **When would an audit trigger be useful?**
   When a system must keep a history of a selected change, such as a quantity or status update.

5. **Why should trigger behavior be documented?**
   Because it runs automatically and may otherwise make a write produce less-obvious side effects.

## Exercises with solutions

### Exercise 1: audit a status change

Given `orders(order_id, status)`, add an audit table and an AFTER UPDATE trigger that records the old and new status.

**Solution:**

~~~sql
CREATE TABLE order_status_audit (
  audit_id INT AUTO_INCREMENT PRIMARY KEY,
  order_id INT NOT NULL,
  old_status VARCHAR(30),
  new_status VARCHAR(30),
  changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

DELIMITER //
CREATE TRIGGER orders_status_after_update
AFTER UPDATE ON orders
FOR EACH ROW
BEGIN
  IF NOT (OLD.status <=> NEW.status) THEN
    INSERT INTO order_status_audit (order_id, old_status, new_status)
    VALUES (OLD.order_id, OLD.status, NEW.status);
  END IF;
END//
DELIMITER ;
~~~

The NULL-safe equality operator `<=>` lets the comparison handle NULL status values correctly.

### Exercise 2: remove a trigger safely

Remove the `orders_status_after_update` trigger only if it exists.

**Solution:**

~~~sql
DROP TRIGGER IF EXISTS orders_status_after_update;
~~~

### Exercise 3: explain the timing

Should a trigger that rejects an invalid value usually run BEFORE or AFTER the write?

**Solution:** BEFORE, so the invalid row is rejected before it is stored.

## Coding challenge: stock change history

Build a practice setup that stores products, blocks negative starting stock, and records every stock change with the product ID and old/new amounts. Include a query to show the history for one product.

**Solved solution:**

~~~sql
CREATE TABLE stock_items (
  product_id INT PRIMARY KEY,
  name VARCHAR(80) NOT NULL,
  stock INT NOT NULL
);

CREATE TABLE stock_history (
  history_id INT AUTO_INCREMENT PRIMARY KEY,
  product_id INT NOT NULL,
  before_stock INT NOT NULL,
  after_stock INT NOT NULL,
  changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

DELIMITER //
CREATE TRIGGER stock_items_validate_insert
BEFORE INSERT ON stock_items
FOR EACH ROW
BEGIN
  IF NEW.stock < 0 THEN
    SIGNAL SQLSTATE '45000'
      SET MESSAGE_TEXT = 'Starting stock cannot be negative';
  END IF;
END//

CREATE TRIGGER stock_items_audit_update
AFTER UPDATE ON stock_items
FOR EACH ROW
BEGIN
  IF OLD.stock <> NEW.stock THEN
    INSERT INTO stock_history (product_id, before_stock, after_stock)
    VALUES (OLD.product_id, OLD.stock, NEW.stock);
  END IF;
END//
DELIMITER ;

SELECT product_id, before_stock, after_stock, changed_at
FROM stock_history
WHERE product_id = 1
ORDER BY changed_at DESC;
~~~

## Key takeaways

- A trigger is tied to a table event and runs automatically.
- BEFORE triggers are useful for validation; AFTER triggers can record successful changes.
- `NEW` means incoming values and `OLD` means existing values.
- Test triggers carefully because they add automatic behavior to ordinary data changes.

| [Previous: Chapter 217 - Analyze Rows with Window Functions](./217-analyze-rows-with-window-functions.md) | [Next: Chapter 219 - Work with JSON Data](./219-work-with-json-data.md) |
## References

- [Triggers](https://dev.mysql.com/doc/refman/8.4/en/triggers.html)

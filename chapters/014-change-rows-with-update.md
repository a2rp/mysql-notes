| [Previous: Understand NULL Values](013-understand-null-values.md) | [Next: Remove Rows with DELETE](015-remove-rows-with-delete.md) |
| --- | ---: |

# 014 - Change Rows with UPDATE

**Course section:** Querying and changing data  
**Prerequisites:** Chapters 001 to 013, or familiarity with the products practice table.  
**Core idea:** UPDATE changes values in existing rows; a precise WHERE condition limits which records are affected.

## Change one identified row

UPDATE names the table, assigns new column values with SET, and uses WHERE to identify target rows:

~~~sql
UPDATE products
SET price = 250.00
WHERE product_id = 101;
~~~

The primary key condition targets one product. A string update uses a quoted value:

~~~sql
UPDATE products
SET category = 'Office'
WHERE product_id = 104;
~~~

## Change several columns together

~~~sql
UPDATE products
SET price = 700.00,
    stock = 10
WHERE product_id = 102;
~~~

Both assignments apply to matching rows. Read the row afterward to verify the change:

~~~sql
SELECT product_id, product_name, price, stock
FROM products
WHERE product_id = 102;
~~~

## Preview the target rows first

Before an UPDATE, run a SELECT with the same WHERE condition:

~~~sql
SELECT product_id, product_name, price
FROM products
WHERE category = 'Outdoor';
~~~

If that result identifies the intended records, reuse the condition in the UPDATE. Without a WHERE clause, every row in the table is updated.

## Update with an expression

~~~sql
UPDATE products
SET price = price * 1.05
WHERE category = 'Stationery';
~~~

This increases the stored price of matching rows by five percent. Do not run a percentage update repeatedly unless the repeated increase is intended.

## Solved review questions

### Question 1: Which clause assigns new values?

**Answer:** SET.

### Question 2: What happens if UPDATE has no WHERE clause?

**Answer:** Every row in the table is updated.

### Question 3: How can you check affected rows before changing them?

**Answer:** Run a SELECT with the same filter, inspect the rows, then run the UPDATE.

## Solved exercises

### Exercise 1: Set product 105 stock to 6

~~~sql
UPDATE products
SET stock = 6
WHERE product_id = 105;
~~~

### Exercise 2: Increase the price of Home products by 20

~~~sql
UPDATE products
SET price = price + 20.00
WHERE category = 'Home';
~~~

## Solved coding challenge

Move product 106 into the Accessories category and set its stock to 12. Preview and verify the update.

~~~sql
SELECT product_id, product_name, category, stock
FROM products
WHERE product_id = 106;

UPDATE products
SET category = 'Accessories',
    stock = 12
WHERE product_id = 106;

SELECT product_id, product_name, category, stock
FROM products
WHERE product_id = 106;
~~~

The repeated identifier condition keeps the change targeted and makes the before-and-after check easy to compare.

| [Previous: Understand NULL Values](013-understand-null-values.md) | [Next: Remove Rows with DELETE](015-remove-rows-with-delete.md) |
| --- | ---: |
## References

- [UPDATE statement](https://dev.mysql.com/doc/refman/8.4/en/update.html)

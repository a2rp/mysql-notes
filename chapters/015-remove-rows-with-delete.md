| [Previous: Change Rows with UPDATE](014-change-rows-with-update.md) | [Next: Limit Query Results](016-limit-query-results.md) |
| --- | ---: |

# 015 - Remove Rows with DELETE

**Course section:** Querying and changing data  
**Prerequisites:** Chapters 001 to 014, or familiarity with the products practice table.  
**Core idea:** DELETE removes rows from a table, so preview the target records and use a precise condition before executing it.

## Delete a selected row

DELETE names the table and uses WHERE to identify the rows to remove:

~~~sql
DELETE FROM products
WHERE product_id = 105;
~~~

The primary-key condition targets one row. If no row matches, no product is removed.

## Preview before deleting

Use the same condition in a SELECT first:

~~~sql
SELECT product_id, product_name, stock
FROM products
WHERE stock = 0;
~~~

Inspect the result. If the rows are correct, the matching DELETE is:

~~~sql
DELETE FROM products
WHERE stock = 0;
~~~

Without a WHERE clause, DELETE removes every row from the table. The table structure remains, but its data is gone. Use this command only in a disposable practice database unless you are certain the deletion is intended.

## Delete using multiple conditions

~~~sql
DELETE FROM products
WHERE category = 'Accessories'
  AND stock = 0;
~~~

Both conditions must match. A narrower condition helps protect rows that should remain.

## Distinguish DELETE from DROP TABLE

DELETE removes rows. DROP TABLE removes the table structure itself. This chapter uses DELETE only; structural commands should be practiced separately.

## Solved review questions

### Question 1: What happens to the table after DELETE FROM products WHERE product_id = 105?

**Answer:** The matching row is removed. The products table and its columns remain.

### Question 2: What is the risk of leaving off WHERE?

**Answer:** Every row in the table is deleted.

### Question 3: What should you do before a broad deletion?

**Answer:** Preview the exact rows with SELECT and verify that they are the intended targets.

## Solved exercises

### Exercise 1: Remove product 114

~~~sql
SELECT product_id, product_name
FROM products
WHERE product_id = 114;

DELETE FROM products
WHERE product_id = 114;
~~~

The preview confirms the row before it is deleted.

### Exercise 2: Remove only out-of-stock Home products

~~~sql
SELECT product_id, product_name, category, stock
FROM products
WHERE category = 'Home'
  AND stock = 0;

DELETE FROM products
WHERE category = 'Home'
  AND stock = 0;
~~~

## Solved coding challenge

Delete all products in the temporary Clearance category priced below 50. Show the preview query and the matching delete statement.

~~~sql
SELECT product_id, product_name, price
FROM products
WHERE category = 'Clearance'
  AND price < 50;

DELETE FROM products
WHERE category = 'Clearance'
  AND price < 50;
~~~

The SELECT and DELETE predicates are identical, so the operation targets exactly the rows that were reviewed.

| [Previous: Change Rows with UPDATE](014-change-rows-with-update.md) | [Next: Limit Query Results](016-limit-query-results.md) |
| --- | ---: |
## References

- [DELETE statement](https://dev.mysql.com/doc/refman/8.4/en/delete.html)

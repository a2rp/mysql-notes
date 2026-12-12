| [Previous: Add Rows with INSERT](012-012-add-rows-with-insert.md) | [Next: Change Rows with UPDATE](014-change-rows-with-update.md) |
| --- | ---: |

# 013 - Understand NULL Values

**Course section:** Querying and changing data  
**Prerequisites:** Chapters 001 to 012, or familiarity with the products practice table.  
**Core idea:** NULL marks an absent or unknown value; it is not zero, an empty string, or the text 'NULL'.

## What NULL means

A NULL value means that a value is missing, unknown, or not applicable. It is different from these values:

| Value | Meaning |
| --- | --- |
| NULL | No known value is stored |
| 0 | A numeric zero is stored |
| '' | An empty text value is stored |
| 'NULL' | The four-character word is stored as text |

For example, a product with unknown supplier may have supplier_id set to NULL. A product with zero stock has stock equal to 0. They describe different facts.

## Test for missing values

Do not compare a nullable column with = NULL. Use IS NULL:

~~~sql
SELECT product_name, category
FROM products
WHERE category IS NULL;
~~~

To find known values, use IS NOT NULL:

~~~sql
SELECT product_name, category
FROM products
WHERE category IS NOT NULL;
~~~

A normal equality or inequality comparison with NULL evaluates to UNKNOWN, so it does not pass a WHERE condition.

## Replace NULL in displayed results

COALESCE returns the first non-NULL expression in its list:

~~~sql
SELECT
    product_name,
    COALESCE(category, 'Uncategorized') AS display_category
FROM products;
~~~

This changes only the displayed result. It does not fill the original table column.

## NULL and arithmetic

An arithmetic expression that includes NULL generally evaluates to NULL:

~~~sql
SELECT 25 + NULL AS result;
~~~

Use a deliberate default when the business rule says a missing amount should be treated as zero:

~~~sql
SELECT COALESCE(stock, 0) AS safe_stock
FROM products;
~~~

Only apply a default when it matches the meaning of the data.

## Solved review questions

### Question 1: Is NULL equal to zero?

**Answer:** No. Zero is a known numeric value. NULL represents no known value.

### Question 2: How do you find rows with no category?

**Answer:** Use WHERE category IS NULL.

### Question 3: Does COALESCE update stored data?

**Answer:** No. It returns a replacement value in the query result only.

## Solved exercises

### Exercise 1: Find products without a known category

~~~sql
SELECT product_id, product_name
FROM products
WHERE category IS NULL;
~~~

### Exercise 2: Display a fallback label

~~~sql
SELECT
    product_name,
    COALESCE(category, 'No category recorded') AS category_label
FROM products;
~~~

## Solved coding challenge

Create a report that displays each product name and stock. If stock is missing, show zero in the result while leaving the stored data unchanged.

~~~sql
SELECT
    product_name,
    COALESCE(stock, 0) AS report_stock
FROM products
ORDER BY product_name;
~~~

In the current table stock is required, so the fallback has no effect. It is included to show how the report would behave if the column allowed NULL.

| [Previous: Add Rows with INSERT](012-012-add-rows-with-insert.md) | [Next: Change Rows with UPDATE](014-change-rows-with-update.md) |
| --- | ---: |
## References

- [Working with NULL values](https://dev.mysql.com/doc/refman/8.4/en/working-with-null.html)

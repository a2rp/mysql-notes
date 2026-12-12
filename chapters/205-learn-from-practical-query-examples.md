# Chapter 205 - Learn SQL Through Practical Query Examples

| [Previous: Chapter 204 - Check Server Version with VERSION](./204-check-server-release-with-version.md) | [Next: Chapter 206 - Practice Running and Reading SQL](./206-practice-running-and-reading-sql.md) |

**Course section:** Review, practice, and learning tools
**Prerequisites:** Chapters 001Ã¢â‚¬â€œ204
**Core idea:** A practical example connects SQL syntax to a useful result. This chapter builds a tiny shop dataset and uses it to practice reading, filtering, grouping, joining, and changing data.

## Create a small practice dataset

These temporary tables exist only for the current database session. Run the setup once, then run examples in the same session.

~~~sql
CREATE TEMPORARY TABLE products (
  product_id INT PRIMARY KEY,
  product_name VARCHAR(40) NOT NULL,
  category VARCHAR(30) NOT NULL,
  price DECIMAL(8,2) NOT NULL,
  stock INT NOT NULL
);

INSERT INTO products VALUES
  (1, 'Notebook', 'Stationery', 3.50, 20),
  (2, 'Pen', 'Stationery', 1.25, 50),
  (3, 'Mug', 'Kitchen', 8.00, 0),
  (4, 'Bottle', 'Kitchen', 12.00, 8);

CREATE TEMPORARY TABLE orders (
  order_id INT PRIMARY KEY,
  product_id INT NOT NULL,
  quantity INT NOT NULL,
  order_status VARCHAR(20) NOT NULL
);

INSERT INTO orders VALUES
  (101, 1, 2, 'shipped'),
  (102, 3, 1, 'pending'),
  (103, 2, 5, 'shipped');
~~~

## Read and narrow data

### Example 1: Select useful columns

~~~sql
SELECT product_name, price
FROM products;
~~~

**Result:** Four rows show only product names and prices.

### Example 2: Find items that need restocking

~~~sql
SELECT product_name, stock
FROM products
WHERE stock < 10
ORDER BY stock ASC;
~~~

**Result:** Mug (0), then Bottle (8).

### Example 3: Search a category and a name pattern

~~~sql
SELECT product_name
FROM products
WHERE category = 'Kitchen'
  AND product_name LIKE '%t%';
~~~

**Result:** Bottle. Both conditions must match.

### Example 4: Add a calculated column

~~~sql
SELECT product_name, price * 1.10 AS price_with_tax
FROM products
ORDER BY price_with_tax DESC;
~~~

**Result:** Displays each price after a 10% calculation, highest first.

## Summarize and combine data

### Example 5: Count products by category

~~~sql
SELECT category, COUNT(*) AS product_count
FROM products
GROUP BY category
ORDER BY category;
~~~

**Result:** Kitchen has 2 products; Stationery has 2 products.

### Example 6: Keep groups with an average price above 5

~~~sql
SELECT category, AVG(price) AS average_price
FROM products
GROUP BY category
HAVING AVG(price) > 5;
~~~

**Result:** Kitchen, whose average is 10.00. HAVING filters groups after aggregation.

### Example 7: Join orders to product names

~~~sql
SELECT orders.order_id, products.product_name, orders.quantity
FROM orders
INNER JOIN products
  ON orders.product_id = products.product_id
ORDER BY orders.order_id;
~~~

**Result:** Each order is paired with the product it references.

### Example 8: Preserve products with no matching order

~~~sql
SELECT products.product_name, orders.order_id
FROM products
LEFT JOIN orders
  ON products.product_id = orders.product_id
ORDER BY products.product_id;
~~~

**Result:** All four products appear. Unmatched rows show NULL for order_id.

## Make careful data changes

### Example 9: Preview, then update a specific product

~~~sql
SELECT product_id, product_name, stock
FROM products
WHERE product_id = 4;

UPDATE products
SET stock = stock + 10
WHERE product_id = 4;
~~~

**Result:** Bottle is previewed first, then its stock changes from 8 to 18.

### Example 10: Delete one intended order

~~~sql
DELETE FROM orders
WHERE order_id = 102;

SELECT order_id
FROM orders
ORDER BY order_id;
~~~

**Result:** Orders 101 and 103 remain. Always inspect the WHERE condition before DELETE.

## Common mistakes

- Running examples in a different session makes temporary tables unavailable.
- A join with a wrong ON condition can multiply rows.
- WHERE filters rows; HAVING filters aggregate groups.
- UPDATE or DELETE without a WHERE condition can affect every row.
- Add ORDER BY whenever output order matters.

## Questions and answers

**Q: Which clause filters aggregate results?**

**Answer:** HAVING, as in Example 6.

**Q: Why does the left join keep a product with no order?**

**Answer:** LEFT JOIN preserves rows from its left table and supplies NULL for unmatched right-side columns.

## Exercises with solutions

### Exercise 1: List in-stock Kitchen products

~~~sql
SELECT product_name, stock
FROM products
WHERE category = 'Kitchen'
  AND stock > 0
ORDER BY product_name;
~~~

**Solution:** Bottle, with stock 8.

### Exercise 2: Calculate each product's stock value

~~~sql
SELECT product_name, price * stock AS stock_value
FROM products
ORDER BY product_name;
~~~

**Solution:** Bottle 96.00, Mug 0.00, Notebook 70.00, Pen 62.50.

### Exercise 3: Count units in shipped orders

~~~sql
SELECT SUM(quantity) AS shipped_units
FROM orders
WHERE order_status = 'shipped';
~~~

**Solution:** 7 units: 2 for Notebook and 5 for Pen.

## Coding challenge: Low-stock report

Show products with fewer than 10 units, give each a readable restock label, and put the most urgent item first.

~~~sql
SELECT
  product_name,
  stock,
  CASE
    WHEN stock = 0 THEN 'Out of stock'
    ELSE 'Restock soon'
  END AS restock_status
FROM products
WHERE stock < 10
ORDER BY stock ASC, product_name;
~~~

**Solved result:** Mug is Out of stock; Bottle is Restock soon. Mug appears first because its stock is 0.

## Key takeaways

- Start with a precise question, then select only the needed columns.
- Combine filters, joins, grouping, and sorting to shape useful results.
- Preview affected rows before changing data.

| [Previous: Chapter 204 - Check Server Version with VERSION](./204-check-server-release-with-version.md) | [Next: Chapter 206 - Practice Running and Reading SQL](./206-practice-running-and-reading-sql.md) |
## References

- [MySQL tutorial](https://dev.mysql.com/doc/refman/8.4/en/tutorial.html)

# Chapter 208 - Build SQL Skill with Solved Exercises

| [Previous: Chapter 207 - Check Your SQL Understanding](./207-check-your-sql-understanding.md) | [Next: Chapter 209 - Solve Real-World SQL Challenges](./209-solve-real-world-sql-challenges.md) |

**Course section:** Review, practice, and learning tools
**Prerequisites:** Chapters 001â€“207
**Core idea:** Practice turns syntax into a skill. These exercises progress from selecting and filtering rows to aggregation, joins, NULL handling, and safe updates. Run the setup from Chapter 205 in the same SQL session before using the product and orders queries.

## Before you begin

The exercises use the temporary products and orders tables from Chapter 205. Re-run that chapter's setup block in your current SQL session if the tables are unavailable.

## Exercises with solutions

## Exercise 1: Show every product name

~~~sql
SELECT product_name
FROM products;
~~~

**Solution:** Returns the four names: Notebook, Pen, Mug, and Bottle.

## Exercise 2: Find products costing at least 5

~~~sql
SELECT product_name, price
FROM products
WHERE price >= 5
ORDER BY price;
~~~

**Solution:** Mug at 8.00, followed by Bottle at 12.00.

## Exercise 3: Find products without stock

~~~sql
SELECT product_name
FROM products
WHERE stock = 0;
~~~

**Solution:** Mug.

## Exercise 4: Show unique categories

~~~sql
SELECT DISTINCT category
FROM products
ORDER BY category;
~~~

**Solution:** Kitchen and Stationery, each once.

## Exercise 5: Calculate the total value of all stock

~~~sql
SELECT SUM(price * stock) AS inventory_value
FROM products;
~~~

**Solution:** 228.50 (70.00 + 62.50 + 0.00 + 96.00).

## Exercise 6: Count order records by status

~~~sql
SELECT order_status, COUNT(*) AS order_coun
FROM orders
GROUP BY order_status
ORDER BY order_status;
~~~

**Solution:** pending = 1; shipped = 2.

## Exercise 7: Find total units on shipped orders

~~~sql
SELECT SUM(quantity) AS shipped_units
FROM orders
WHERE order_status = 'shipped';
~~~

**Solution:** 7 units.

## Exercise 8: Show each order with its produc

~~~sql
SELECT orders.order_id, products.product_name, orders.quantity
FROM orders
INNER JOIN products
  ON orders.product_id = products.product_id
ORDER BY orders.order_id;
~~~

**Solution:** Order 101 is Notebook Ã- 2; 102 is Mug Ã- 1; 103 is Pen Ã- 5.

## Exercise 9: Show every product and any matching order

~~~sql
SELECT products.product_name, orders.order_id
FROM products
LEFT JOIN orders
  ON products.product_id = orders.product_id
ORDER BY products.product_id;
~~~

**Solution:** All four products appear. Bottle has NULL for order_id because no order refers to it.

## Exercise 10: Give each product a stock message

~~~sql
SELECT product_name,
       CASE
         WHEN stock = 0 THEN 'Out'
         WHEN stock < 10 THEN 'Low'
         ELSE 'Available'
       END AS stock_status
FROM products
ORDER BY product_id;
~~~

**Solution:** Notebook Available; Pen Available; Mug Out; Bottle Low.

## Questions and answers

**Q: Why does Exercise 5 multiply price by stock before summing?**

**Answer:** Each product contributes its unit price multiplied by its quantity; SUM combines those per-product values.

**Q: Why does Exercise 9 use LEFT JOIN?**

**Answer:** The task needs every product, including one with no matching order.

## Coding challenge: Find the best-selling produc

Return each ordered product and its total units sold, from most units to least.

~~~sql
SELECT products.product_name,
       SUM(orders.quantity) AS units_sold
FROM orders
INNER JOIN products
  ON orders.product_id = products.product_id
GROUP BY products.product_id, products.product_name
ORDER BY units_sold DESC, products.product_name;
~~~

**Solved result:** Pen (5), Notebook (2), Mug (1). Bottle is absent because it has no order.

## Key takeaways

- Write down the requested output columns before writing SQL.
- Check whether a task needs all rows or only matching rows to choose a join.
- Verify calculated totals by doing a small manual check.

| [Previous: Chapter 207 - Check Your SQL Understanding](./207-check-your-sql-understanding.md) | [Next: Chapter 209 - Solve Real-World SQL Challenges](./209-solve-real-world-sql-challenges.md) |
## References

- [MySQL tutorial exercises](https://dev.mysql.com/doc/refman/8.4/en/tutorial.html)

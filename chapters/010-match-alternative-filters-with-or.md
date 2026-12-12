| [Previous: Combine Conditions with AND](009-combine-filters-with-and.md) | [Next: Exclude Matches with NOT](011-exclude-matches-with-not.md) |
| --- | ---: |

# 010 - Match Alternative Filters with OR

**Course section:** Query conditions and data changes  
**Prerequisites:** Chapters 001 to 009, or familiarity with SELECT and WHERE.  
**Core idea:** OR keeps a row when at least one joined condition is true.

## Match either condition

Use OR when a row may qualify through one condition or another:

~~~sql
SELECT product_name, category
FROM products
WHERE category = 'Home'
   OR category = 'Outdoor';
~~~

A row appears if either category comparison is true. A row that somehow satisfied both conditions would still appear once in this query.

## Combine OR with a required condition

Use parentheses when another rule must apply to every alternative:

~~~sql
SELECT product_name, category, price, stock
FROM products
WHERE (category = 'Home' OR category = 'Outdoor')
  AND stock > 0;
~~~

The parentheses group the category choices. The stock requirement applies to both.

## Prefer IN for a list of equalities

Several equality checks on the same column are often clearer with IN:

~~~sql
SELECT product_name, category
FROM products
WHERE category IN ('Home', 'Outdoor', 'Stationery');
~~~

This is equivalent to joining those equality tests with OR. The IN operator gets its own later chapter.

## OR with different columns

~~~sql
SELECT product_name, price, stock
FROM products
WHERE price < 100
   OR stock = 0;
~~~

This returns very inexpensive products and products with no stock. A product satisfying both rules is still one result row.

## Solved review questions

### Question 1: When does a row pass A OR B?

**Answer:** When at least one condition is true.

### Question 2: Does OR automatically duplicate a row that matches both branches?

**Answer:** No. A row is either selected or not selected by the WHERE predicate. It is not emitted once per true branch.

### Question 3: When is IN clearer than OR?

**Answer:** When several alternatives compare the same column to a set of values.

## Solved exercises

### Exercise 1: Find accessories or home products

~~~sql
SELECT product_name, category
FROM products
WHERE category = 'Accessories'
   OR category = 'Home';
~~~

### Exercise 2: Find low-priced or out-of-stock items

~~~sql
SELECT product_name, price, stock
FROM products
WHERE price < 100
   OR stock = 0;
~~~

## Solved coding challenge

Find products that are either stationery costing under 200 or any product with at least 30 units in stock.

~~~sql
SELECT product_name, category, price, stock
FROM products
WHERE (category = 'Stationery' AND price < 200)
   OR stock >= 30
ORDER BY product_name;
~~~

The inner AND creates one complete alternative. The OR adds the high-stock alternative.

| [Previous: Combine Conditions with AND](009-combine-filters-with-and.md) | [Next: Exclude Matches with NOT](011-exclude-matches-with-not.md) |
| --- | ---: |
## References

- [Logical OR operator](https://dev.mysql.com/doc/refman/8.4/en/logical-operators.html)

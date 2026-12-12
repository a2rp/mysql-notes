| [Previous: Match Alternative Filters with OR](010-match-alternative-filters-with-or.md) | [Next: Add Rows with INSERT](012-add-rows-with-insert.md) |
| --- | ---: |

# 011 - Exclude Matches with NOT

**Course section:** Query conditions and data changes  
**Prerequisites:** Chapters 001 to 010, or familiarity with SELECT and WHERE.  
**Core idea:** NOT reverses a condition so that rows matching the excluded rule are left out.

## Reverse a Boolean condition

NOT changes true to false and false to true. This query excludes Home products:

~~~sql
SELECT product_name, category
FROM products
WHERE NOT category = 'Home';
~~~

The more common spelling is not equal:

~~~sql
SELECT product_name, category
FROM products
WHERE category <> 'Home';
~~~

MySQL also accepts != as not equal, but <> is the SQL standard form. Comparisons involving NULL evaluate to unknown, so this filter does not include rows with a NULL category. Use IS NULL when searching for missing values.

## Exclude a set of values

~~~sql
SELECT product_name, category
FROM products
WHERE category NOT IN ('Home', 'Outdoor');
~~~

This returns products whose category is not in the listed set. Be careful if the list passed to NOT IN can contain NULL, because SQL's three-valued logic can make comparisons unknown.

## Negate a grouped condition

~~~sql
SELECT product_name, price, stock
FROM products
WHERE NOT (price < 100 OR stock = 0);
~~~

This keeps products that are not below 100 and are not out of stock. De Morgan's law expresses the same logic as:

~~~sql
SELECT product_name, price, stock
FROM products
WHERE price >= 100
  AND stock <> 0;
~~~

Writing the positive rule directly is often easier to read.

## Solved review questions

### Question 1: What does NOT do to a true condition?

**Answer:** It makes the condition false, so the row will not pass that WHERE filter.

### Question 2: How can a query exclude two categories?

**Answer:** Use category NOT IN ('Home', 'Outdoor') when those values are known not to include NULL.

### Question 3: Does category <> 'Home' include rows where category is NULL?

**Answer:** No. A comparison with NULL is unknown, not true.

## Solved exercises

### Exercise 1: Exclude products with no stock

~~~sql
SELECT product_name, stock
FROM products
WHERE NOT stock = 0;
~~~

Equivalent readable form:

~~~sql
SELECT product_name, stock
FROM products
WHERE stock <> 0;
~~~

### Exercise 2: List products that are neither Home nor Outdoor

~~~sql
SELECT product_name, category
FROM products
WHERE category NOT IN ('Home', 'Outdoor');
~~~

## Solved coding challenge

Return products that are not stationery and are priced at least 300.

~~~sql
SELECT product_name, category, price
FROM products
WHERE NOT (category = 'Stationery')
  AND price >= 300
ORDER BY price;
~~~

The NOT excludes the stationery category, and AND requires the price condition as well.

| [Previous: Match Alternative Filters with OR](010-match-alternative-filters-with-or.md) | [Next: Add Rows with INSERT](012-add-rows-with-insert.md) |
| --- | ---: |
## References

- [Logical NOT operator](https://dev.mysql.com/doc/refman/8.4/en/logical-operators.html)

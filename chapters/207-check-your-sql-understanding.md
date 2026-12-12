# Chapter 207 - Check Your SQL Understanding

| [Previous: Chapter 206 - Practice Running and Reading SQL](./206-practice-running-and-reading-sql.md) | [Next: Chapter 208 - Build SQL Skill with Solved Exercises](./208-build-skill-with-solved-sql-exercises.md) |

**Course section:** Review, practice, and learning tools
**Prerequisites:** Chapters 001â€“206
**Core idea:** A short self-check reveals which SQL ideas are ready to use and which need another practice round. Answer first, then compare your choice with the explanation.

## How to use this quiz

Cover each answer, choose an option, then read its explanation. The questions review filtering, NULL, grouping, joins, safe changes, and common functions.

## Questions and answers

## Quiz questions with solved answers

### 1. Which query returns every column from products?

A. SELECT products;
B. SELECT * FROM products;
C. SHOW products;

**Answer: B.** The asterisk selects columns, and FROM names the table.

### 2. Which clause filters rows before groups are calculated?

A. WHERE
B. HAVING
C. ORDER BY

**Answer: A.** WHERE filters input rows; HAVING filters aggregate groups.

### 3. How do you test whether email is missing?

A. email = NULL
B. email IS NULL
C. email == NULL

**Answer: B.** SQL uses IS NULL; equality comparison with NULL is not an ordinary true/false test.

### 4. What does COUNT(*) count?

A. Only non-NULL values from one column
B. Rows
C. Distinct values only

**Answer: B.** COUNT(*) counts rows even if an individual column contains NULL.

### 5. Which join keeps every row from the left table?

A. INNER JOIN
B. LEFT JOIN
C. CROSS JOIN

**Answer: B.** LEFT JOIN preserves each left-side row.

### 6. Which clause sorts the final output?

A. GROUP BY
B. ORDER BY
C. WHERE

**Answer: B.** ORDER BY sets the result order.

### 7. Which statement changes values in existing rows?

A. INSERT
B. UPDATE
C. CREATE

**Answer: B.** UPDATE modifies existing rows.

### 8. What does COALESCE(NULL, NULL, 'Guest') return?

A. NULL
B. Gues
C. An error

**Answer: B.** COALESCE returns the first non-NULL value.

### 9. Which query limits output to five rows?

A. SELECT * FROM products LIMIT 5;
B. SELECT * LIMIT 5 FROM products;
C. SELECT TOP 5 products;

**Answer: A.** MySQL places LIMIT after the table and other clauses.

### 10. What is a safe first step before DELETE?

A. Run SELECT with the same WHERE condition
B. Remove the WHERE condition
C. Restart the database

**Answer: A.** Preview the target rows before deleting.

### 11. Which clause creates groups for aggregate calculations?

A. GROUP BY
B. ORDER BY
C. LIMIT

**Answer: A.** GROUP BY creates groups that functions such as COUNT can summarize.

### 12. What does NULL = NULL evaluate to in a condition?

A. TRUE
B. FALSE
C. UNKNOWN (NULL)

**Answer: C.** NULL means unknown or missing; use IS NULL to test it.

## Score guide

- 10â€“12 correct: move on to mixed query practice.
- 7â€“9 correct: revisit missed concepts and retry.
- 0â€“6 correct: review SELECT, WHERE, NULL, joins, and aggregates first.

This score is a study guide, not a grade.

## Exercises with solutions

### Exercise 1: Return only unique categories

~~~sql
SELECT DISTINCT category
FROM products;
~~~

**Solution:** DISTINCT removes duplicate category values from the result.

### Exercise 2: Keep groups containing more than two products

~~~sql
SELECT category, COUNT(*) AS product_coun
FROM products
GROUP BY category
HAVING COUNT(*) > 2;
~~~

**Solution:** Groups are counted, then groups whose count is greater than two remain.

### Exercise 3: Replace a missing label

~~~sql
SELECT IFNULL(NULL, 'Unknown') AS label;
~~~

**Solution:** The result is Unknown.

## Coding challenge: Explain a query

~~~sql
SELECT category, AVG(price) AS average_price
FROM products
WHERE stock > 0
GROUP BY category
HAVING AVG(price) > 5
ORDER BY average_price DESC;
~~~

**Solved explanation:** First keep in-stock rows; group them by category; calculate each average; keep groups above 5; sort the remaining groups from highest average to lowest.

## Key takeaways

- Explain each clause in the order it affects the result.
- Use IS NULL for missing values and HAVING for grouped results.
- Review wrong answers by concept, then try a fresh query.

| [Previous: Chapter 206 - Practice Running and Reading SQL](./206-practice-running-and-reading-sql.md) | [Next: Chapter 208 - Build SQL Skill with Solved Exercises](./208-build-skill-with-solved-sql-exercises.md) |
## References

- [MySQL SELECT statement](https://dev.mysql.com/doc/refman/8.4/en/select.html)

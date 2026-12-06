| [Previous: Calculate Average Values with AVG](022-calculate-average-values-with-avg.md) | [Next: Use Wildcards to Match Text](024-use-wildcards-to-match-text.md) |
| --- | ---: |

# 023 - Search Text with LIKE

**Course section:** Summaries and text search  
**Prerequisites:** Chapters 001 to 022, or familiarity with the products practice table.  
**Core idea:** LIKE compares text against a pattern, using percent and underscore as pattern symbols.

## Match a beginning, ending, or middle

The percent sign represents any sequence of zero or more characters.

~~~sql
SELECT product_name
FROM products
WHERE product_name LIKE 'Field%';
~~~

This matches names beginning with Field.

~~~sql
SELECT product_name
FROM products
WHERE product_name LIKE '%Bottle';
~~~

This matches names ending in Bottle.

~~~sql
SELECT product_name
FROM products
WHERE product_name LIKE '%Lamp%';
~~~

This matches names containing Lamp.

## Match one character with underscore

The underscore represents exactly one character:

~~~sql
SELECT product_name
FROM products
WHERE product_name LIKE 'Desk ____';
~~~

The pattern asks for Desk, a space, then four characters. Use a percent sign if the remaining length can vary.

## Case behavior follows collation

Whether LIKE distinguishes uppercase from lowercase depends on the column's collation. Many MySQL collations are case-insensitive by default, but this is not universal. Use a deliberate collation when case sensitivity matters.

## Solved review questions

### Question 1: What does '%note%' match?

**Answer:** Any text containing note, with any sequence of characters before or after it.

### Question 2: What does '_' represent in a LIKE pattern?

**Answer:** Exactly one character.

### Question 3: Is LIKE always case-sensitive?

**Answer:** No. Its behavior depends on the column expression's collation.

## Solved exercises

### Exercise 1: Find products whose names begin with Graph

~~~sql
SELECT product_name
FROM products
WHERE product_name LIKE 'Graph%';
~~~

### Exercise 2: Find names containing Light

~~~sql
SELECT product_name
FROM products
WHERE product_name LIKE '%Light%';
~~~

## Solved coding challenge

Find product names that contain a space and then end in Bottle or Tote. Return names in alphabetical order.

~~~sql
SELECT product_name
FROM products
WHERE product_name LIKE '% Bottle'
   OR product_name LIKE '% Tote'
ORDER BY product_name;
~~~

Each pattern uses a fixed suffix, while the leading percent allows any earlier text.

| [Previous: Calculate Average Values with AVG](022-calculate-average-values-with-avg.md) | [Next: Use Wildcards to Match Text](024-use-wildcards-to-match-text.md) |
| --- | ---: |


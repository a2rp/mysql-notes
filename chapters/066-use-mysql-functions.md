# Chapter 066 - Use MySQL Functions

| [Previous: Choose MySQL Data Types](./065-choose-mysql-data-types.md) | [All chapters](./) |
| --- | ---: |

**Course section:** MySQL data design and built-in tools
**Prerequisites:** Chapter 065
**Core idea:** Use MySQL Functions using practical examples and solved practice.

## The idea

A function takes input values and returns a result. MySQL functions can format text, calculate values, work with dates, summarize rows, handle NULL, and convert data types.

## String functions

~~~sql
SELECT
  UPPER('learning sql') AS uppercase_text,
  LOWER('MYSQL') AS lowercase_text,
  CHAR_LENGTH('database') AS character_count,
  CONCAT('My', 'SQL') AS combined_text,
  TRIM('  clean text  ') AS trimmed_text;
~~~

Other useful functions include LEFT(), RIGHT(), SUBSTRING(), REPLACE(), LOCATE(), and LENGTH(). LENGTH() counts bytes, while CHAR_LENGTH() counts characters.

~~~sql
SELECT SUBSTRING('Beginner SQL', 1, 8) AS excerpt;
SELECT REPLACE('red blue red', 'red', 'green') AS updated_text;
~~~

## Numeric functions

~~~sql
SELECT
  ABS(-18) AS absolute_value,
  ROUND(12.345, 2) AS rounded_value,
  CEIL(4.2) AS rounded_up,
  FLOOR(4.8) AS rounded_down,
  MOD(17, 5) AS remainder,
  POWER(3, 2) AS squared;
~~~

Use ROUND(number, digits) when a displayed result should have a chosen number of decimal places.

## Date and time functions

~~~sql
SELECT
  CURRENT_DATE AS today,
  CURRENT_TIME AS current_time,
  NOW() AS current_datetime,
  DATE_ADD(CURRENT_DATE, INTERVAL 7 DAY) AS next_week,
  DATEDIFF('2026-12-20', '2026-12-06') AS days_between;
~~~

DATE_FORMAT() turns a date/time value into formatted text:

~~~sql
SELECT DATE_FORMAT(NOW(), '%Y-%m-%d %H:%i') AS display_time;
~~~

Keep date values in DATE, DATETIME, or TIMESTAMP columns for comparisons and calculations.

## Aggregate functions

Aggregate functions summarize sets of rows:

~~~sql
SELECT
  COUNT(*) AS product_count,
  MIN(price) AS lowest_price,
  MAX(price) AS highest_price,
  SUM(stock) AS units_in_stock,
  AVG(price) AS average_price
FROM products;
~~~

COUNT(*) counts rows. COUNT(column) counts only non-NULL values in that column. SUM() and AVG() ignore NULL values.

## NULL, conditional, and conversion functions

~~~sql
SELECT
  IFNULL(phone, 'Not provided') AS phone_display,
  COALESCE(nickname, first_name, 'Guest') AS display_name,
  NULLIF(stock, 0) AS nonzero_stock,
  CAST('42' AS UNSIGNED) AS number_value;
~~~

- IFNULL(a, b) returns b when a is NULL.
- COALESCE(a, b, ...) returns the first non-NULL value.
- NULLIF(a, b) returns NULL when the two values are equal.
- CAST(value AS type) converts a value to a requested type.

Conditional expressions can also use CASE:

~~~sql
SELECT product_name,
       CASE WHEN stock = 0 THEN 'Restock'
            ELSE 'Available'
       END AS stock_status
FROM products;
~~~

## JSON functions

~~~sql
SELECT JSON_EXTRACT('{"theme":"dark","alerts":true}', '$.theme') AS theme;
SELECT JSON_OBJECT('name', 'Asha', 'active', TRUE) AS profile;
~~~

JSON functions work with valid JSON documents and paths. For frequently queried fields, consider whether a regular column is a better fit.

## Function behavior to remember

- Many functions return NULL if an important input is NULL.
- Aggregate functions have specific NULL behavior; for example, COUNT(*) still counts a row even when some columns are NULL.
- A function applied to a filtered or grouped query operates on the rows selected by the rest of that query.
- Functions may return a different type or precision than their input; name calculated output with an alias.

## Questions with answers

1. Which function counts rows regardless of NULL values in individual columns? COUNT(*).
2. How do CHAR_LENGTH() and LENGTH() differ? CHAR_LENGTH counts characters; LENGTH counts bytes.
3. Which function returns the first non-NULL argument? COALESCE().
4. Which function adds an interval to a date? DATE_ADD().
5. Which function rounds a number to two decimal places? ROUND(value, 2).

## Exercises with solutions

1. Show product names in uppercase and count their characters.

~~~sql
SELECT UPPER(product_name) AS upper_name,
       CHAR_LENGTH(product_name) AS name_length
FROM products;
~~~

2. Show each category's average price rounded to one decimal place.

~~~sql
SELECT category, ROUND(AVG(price), 1) AS average_price
FROM products
GROUP BY category;
~~~

3. Display missing phone numbers as a friendly label.

~~~sql
SELECT customer_name,
       COALESCE(phone, 'No phone recorded') AS phone_display
FROM customers;
~~~

4. Show an order date and a due date seven days later.

~~~sql
SELECT order_id, order_date,
       DATE_ADD(order_date, INTERVAL 7 DAY) AS due_date
FROM orders;
~~~

## Coding challenge: readable inventory summary

For every category, report its product count, average price to two decimal places, and a label indicating whether its average is above 500. Sort from highest average to lowest.

~~~sql
SELECT
  category,
  COUNT(*) AS product_count,
  ROUND(AVG(price), 2) AS average_price,
  CASE
    WHEN AVG(price) > 500 THEN 'Above target'
    ELSE 'At or below target'
  END AS price_summary
FROM products
GROUP BY category
ORDER BY average_price DESC;
~~~

This combines grouping, aggregate functions, rounding, conditional logic, and result aliases into one useful report.

| [Previous: Choose MySQL Data Types](./065-choose-mysql-data-types.md) | [All chapters](./) |
## References

- [Functions and operators](https://dev.mysql.com/doc/refman/8.4/en/functions.html)

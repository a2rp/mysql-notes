# Chapter 061 - Work with MySQL Dates

| [Previous: Generate IDs with AUTO_INCREMENT](./060-generate-ids-with-auto-increment.md) | [Next: Create Reusable Views](./062-create-reusable-views.md) |
| --- | ---: |

**Course section:** Databases, tables, and integrity
**Prerequisites:** Chapter 060
**Core idea:** Work with MySQL Dates with clear rules, examples, and practical SQL.

## The idea

MySQL provides types for dates, times, and timestamps. Store temporal values in temporal columns rather than formatted text so they can be compared and calculated correctly.

## Common temporal types

- DATE stores a calendar date such as 2026-12-06.
- TIME stores a time or duration.
- DATETIME stores a date and time.
- TIMESTAMP stores a date and time with timezone conversion behavior tied to the session and server settings.
- YEAR stores a year value.

## Insert and filter dates

~~~sql
CREATE TABLE appointments (
  appointment_id INT PRIMARY KEY,
  customer_name VARCHAR(100) NOT NULL,
  starts_at DATETIME NOT NULL
);

INSERT INTO appointments
VALUES (1, 'Asha Rao', '2026-12-10 14:30:00');

SELECT appointment_id, customer_name
FROM appointments
WHERE starts_at >= '2026-12-01 00:00:00'
  AND starts_at < '2027-01-01 00:00:00';
~~~

A half-open range includes all times on December dates and avoids needing an artificial final second.

## Current date and time functions

~~~sql
SELECT CURRENT_DATE;
SELECT CURRENT_TIME;
SELECT CURRENT_TIMESTAMP;
SELECT NOW();
~~~

## Calculate and format

~~~sql
SELECT DATEDIFF('2026-12-20', '2026-12-06') AS days_apart;
SELECT DATE_FORMAT(NOW(), '%Y-%m-%d %H:%i') AS readable_time;
~~~

Formatting functions return text. Keep values in temporal types for filtering and calculations.

## Questions with answers

1. Which type stores only a calendar date? DATE.
2. Why use temporal columns rather than text? Comparisons and date arithmetic work reliably.
3. What does DATEDIFF return? The difference in days between two date expressions.

## Exercises with solutions

1. Find events on or after a chosen date.

~~~sql
SELECT event_name, event_date
FROM events
WHERE event_date >= '2026-09-01';
~~~

2. Show the current date.

~~~sql
SELECT CURRENT_DATE;
~~~

## Coding challenge: upcoming appointments

Return appointments from now through the next seven days, ordered soonest first.

~~~sql
SELECT appointment_id, customer_name, starts_at
FROM appointments
WHERE starts_at >= NOW()
  AND starts_at < DATE_ADD(NOW(), INTERVAL 7 DAY)
ORDER BY starts_at;
~~~

The inclusive lower bound and exclusive upper bound define the time window clearly.

| [Previous: Generate IDs with AUTO_INCREMENT](./060-generate-ids-with-auto-increment.md) | [Next: Create Reusable Views](./062-create-reusable-views.md) |
## References

- [Date and time types](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-types.html)

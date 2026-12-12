# Chapter 057 - Validate Rows with CHECK

| [Previous: Connect Tables with Foreign Keys](./056-connect-tables-with-foreign-keys.md) | [Next: Supply Values with DEFAULT](./058-supply-values-with-default.md) |
| --- | ---: |

**Course section:** Databases, tables, and integrity
**Prerequisites:** Chapter 056
**Core idea:** Validate Rows with CHECK with clear rules, examples, and practical SQL.

## The idea

CHECK requires a row to satisfy a Boolean condition. It is useful for simple rules that depend on values in the same row, such as a nonnegative quantity or a score in a permitted range.

## Add CHECK while creating a table

~~~sql
CREATE TABLE exam_results (
  result_id INT PRIMARY KEY,
  learner_name VARCHAR(100) NOT NULL,
  score INT NOT NULL,
  CONSTRAINT chk_exam_score CHECK (score BETWEEN 0 AND 100)
);
~~~

An INSERT or UPDATE with a score outside the allowed range is rejected when the constraint is enforced.

## Check multiple columns

~~~sql
CREATE TABLE sale_items (
  item_id INT PRIMARY KEY,
  quantity INT NOT NULL,
  unit_price DECIMAL(10, 2) NOT NULL,
  CONSTRAINT chk_sale_quantity CHECK (quantity > 0),
  CONSTRAINT chk_sale_price CHECK (unit_price >= 0)
);
~~~

## Add CHECK to an existing table

~~~sql
ALTER TABLE sale_items
ADD CONSTRAINT chk_sale_total_inputs
CHECK (quantity > 0 AND unit_price >= 0);
~~~

Inspect existing data first so all rows already satisfy the proposed rule. CHECK enforcement depends on MySQL version; current releases enforce CHECK constraints.

## Questions with answers

1. What does CHECK validate? A condition for each inserted or updated row.
2. Is CHECK best for comparing two different tables? No, use relational constraints or application logic; CHECK is for row-level expressions.
3. What if a condition evaluates to UNKNOWN because of NULL? CHECK does not reject UNKNOWN, so combine it with NOT NULL when the value is required.

## Exercises with solutions

1. Require a percentage to be between 0 and 100.

~~~sql
CHECK (percentage BETWEEN 0 AND 100)
~~~

2. Require a quantity greater than zero.

~~~sql
CHECK (quantity > 0)
~~~

## Coding challenge: valid workshop session

Create a table where capacity must be positive and end time must be later than start time.

~~~sql
CREATE TABLE workshop_sessions (
  session_id INT PRIMARY KEY,
  start_time DATETIME NOT NULL,
  end_time DATETIME NOT NULL,
  capacity INT NOT NULL,
  CONSTRAINT chk_session_times CHECK (end_time > start_time),
  CONSTRAINT chk_session_capacity CHECK (capacity > 0)
);
~~~

The constraints reject impossible durations and nonpositive capacities.

| [Previous: Connect Tables with Foreign Keys](./056-connect-tables-with-foreign-keys.md) | [Next: Supply Values with DEFAULT](./058-supply-values-with-default.md) |
## References

- [CHECK constraints](https://dev.mysql.com/doc/refman/8.4/en/create-table-check-constraints.html)

# Chapter 052 - Understand Table Constraints

| [Previous: Change a Table with ALTER](./051-change-a-table-with-alter.md) | [Next: Require Values with NOT NULL](./053-require-values-with-not-null.md) |
| --- | ---: |

**Course section:** Databases, tables, and integrity
**Prerequisites:** Chapter 051
**Core idea:** Understand Table Constraints with clear rules, examples, and safe data design.

## The idea

A constraint is a rule that MySQL enforces on table data. Constraints help keep invalid or inconsistent rows out of the database.

## Common constraints

- NOT NULL requires a value in a column.
- UNIQUE prevents duplicate values in a column or column combination.
- PRIMARY KEY uniquely identifies each row and does not allow NULL.
- FOREIGN KEY requires a value to match a referenced key, subject to NULL rules.
- CHECK validates a condition on a row.
- DEFAULT supplies a value when an INSERT omits that column.

## Define several rules together

~~~sql
CREATE TABLE learners (
  learner_id INT NOT NULL,
  email VARCHAR(200) NOT NULL,
  display_name VARCHAR(100) NOT NULL,
  age INT,
  CONSTRAINT pk_learners PRIMARY KEY (learner_id),
  CONSTRAINT uq_learners_email UNIQUE (email),
  CONSTRAINT chk_learners_age CHECK (age IS NULL OR age >= 13)
);
~~~

Naming constraints makes future maintenance clearer.

## Add a constraint later

~~~sql
ALTER TABLE learners
ADD CONSTRAINT uq_learners_display_name UNIQUE (display_name);
~~~

Only add a rule after checking existing rows meet it. For example, adding UNIQUE fails if duplicates already exist.

## Questions with answers

1. What is the purpose of a constraint? To enforce a data rule.
2. Which constraint identifies rows uniquely? PRIMARY KEY.
3. Should the database alone be the only validation layer? No; applications should also validate input, while the database remains the final integrity guard.

## Exercises with solutions

1. Create a table where every task needs a title.

~~~sql
CREATE TABLE tasks (
  task_id INT PRIMARY KEY,
  title VARCHAR(120) NOT NULL
);
~~~

2. Prevent duplicate usernames.

~~~sql
CREATE TABLE accounts (
  account_id INT PRIMARY KEY,
  username VARCHAR(60) NOT NULL UNIQUE
);
~~~

## Coding challenge: course enrollment rules

Create a table where an enrollment has a unique ID, a required learner email, a course code, and a score from 0 to 100.

~~~sql
CREATE TABLE course_results (
  result_id INT PRIMARY KEY,
  learner_email VARCHAR(200) NOT NULL,
  course_code VARCHAR(20) NOT NULL,
  score INT NOT NULL,
  CONSTRAINT chk_course_results_score CHECK (score BETWEEN 0 AND 100)
);
~~~

The primary key, required fields, and CHECK rule guard separate aspects of valid data.

| [Previous: Change a Table with ALTER](./051-change-a-table-with-alter.md) | [Next: Require Values with NOT NULL](./053-require-values-with-not-null.md) |
## References

- [CREATE TABLE constraints](https://dev.mysql.com/doc/refman/8.4/en/create-table.html)

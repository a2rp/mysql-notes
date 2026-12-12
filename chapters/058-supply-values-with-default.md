# Chapter 058 - Supply Values with DEFAULT

| [Previous: Validate Rows with CHECK](./057-validate-rows-with-check.md) | [Next: Speed Up Lookups with Indexes](./059-speed-up-lookups-with-indexes.md) |
| --- | ---: |

**Course section:** Databases, tables, and integrity
**Prerequisites:** Chapter 057
**Core idea:** Supply Values with DEFAULT with clear rules, examples, and practical SQL.

## The idea

DEFAULT provides a value when an INSERT omits a column or uses the DEFAULT keyword. It does not replace an explicitly supplied value.

## Set a default in a table definition

~~~sql
CREATE TABLE tasks (
  task_id INT PRIMARY KEY,
  title VARCHAR(150) NOT NULL,
  status VARCHAR(20) NOT NULL DEFAULT 'open',
  created_on DATE NOT NULL DEFAULT (CURRENT_DATE)
);
~~~

Expression defaults are supported in modern MySQL releases. A literal default such as 'open' works across common versions.

## Omit the defaulted column

~~~sql
INSERT INTO tasks (task_id, title)
VALUES (1, 'Prepare the lesson');
~~~

status and created_on receive their defaults. You can also request a default explicitly:

~~~sql
INSERT INTO tasks (task_id, title, status)
VALUES (2, 'Review examples', DEFAULT);
~~~

## Add or change a default

~~~sql
ALTER TABLE tasks
ALTER COLUMN status SET DEFAULT 'open';

ALTER TABLE tasks
ALTER COLUMN status DROP DEFAULT;
~~~

## Questions with answers

1. When is a default used? When the INSERT omits a column or specifies DEFAULT.
2. Does a default override a value explicitly supplied by INSERT? No.
3. Is DEFAULT the same as NULL? No, it is a configured fallback value.

## Exercises with solutions

1. Make new orders default to pending.

~~~sql
status VARCHAR(20) NOT NULL DEFAULT 'pending'
~~~

2. Insert a record and let the database choose its default status.

~~~sql
INSERT INTO orders (order_id, customer_id)
VALUES (1001, 7);
~~~

## Coding challenge: task tracker defaults

Create a task table whose status defaults to todo and whose priority defaults to 3.

~~~sql
CREATE TABLE task_tracker (
  task_id INT PRIMARY KEY,
  task_name VARCHAR(120) NOT NULL,
  status VARCHAR(20) NOT NULL DEFAULT 'todo',
  priority INT NOT NULL DEFAULT 3
);
~~~

Insert only task_id and task_name to let both defaults apply.

| [Previous: Validate Rows with CHECK](./057-validate-rows-with-check.md) | [Next: Speed Up Lookups with Indexes](./059-speed-up-lookups-with-indexes.md) |
## References

- [DEFAULT clause](https://dev.mysql.com/doc/refman/8.4/en/data-type-defaults.html)

# Chapter 055 - Identify Rows with Primary Keys

| [Previous: Prevent Duplicates with UNIQUE](./054-prevent-duplicates-with-unique.md) | [Next: Connect Tables with Foreign Keys](./056-connect-tables-with-foreign-keys.md) |
| --- | ---: |

**Course section:** Databases, tables, and integrity
**Prerequisites:** Chapter 054
**Core idea:** Identify Rows with Primary Keys with clear rules, examples, and safe data design.

## The idea

A primary key identifies each row. Its values must be unique and cannot be NULL. A table has one primary-key constraint, which can consist of one column or several columns.

## Single-column primary key

~~~sql
CREATE TABLE departments (
  department_id INT PRIMARY KEY,
  department_name VARCHAR(100) NOT NULL
);
~~~

## Composite primary key

~~~sql
CREATE TABLE room_bookings (
  room_id INT NOT NULL,
  booking_date DATE NOT NULL,
  start_time TIME NOT NULL,
  CONSTRAINT pk_room_bookings
    PRIMARY KEY (room_id, booking_date, start_time)
);
~~~

The combination must be unique even if each individual value repeats.

## Add a primary key to an existing table

~~~sql
ALTER TABLE departments
ADD PRIMARY KEY (department_id);
~~~

This fails if the table has duplicate or NULL values in department_id. Check and repair data first.

## Choose a good key

A key should reliably identify a row and should not change unnecessarily. A generated numeric ID is often convenient; meaningful natural keys can also be appropriate when they are stable.

## Questions with answers

1. Can a primary-key column be NULL? No.
2. How many primary-key constraints can a table have? One, though it may contain multiple columns.
3. What must be true of every primary-key value or combination? It must be unique.

## Exercises with solutions

1. Add a primary key to a new library table.

~~~sql
CREATE TABLE libraries (
  library_id INT PRIMARY KEY,
  library_name VARCHAR(100) NOT NULL
);
~~~

2. Define a composite key for one student per class enrollment.

~~~sql
PRIMARY KEY (student_id, class_id)
~~~

## Coding challenge: uniquely identify appointments

Create an appointments table whose appointment ID is unique and whose date and customer are required.

~~~sql
CREATE TABLE appointments (
  appointment_id INT PRIMARY KEY,
  customer_id INT NOT NULL,
  appointment_date DATE NOT NULL,
  appointment_time TIME NOT NULL
);
~~~

The ID identifies each appointment record; the other required columns describe it.

| [Previous: Prevent Duplicates with UNIQUE](./054-prevent-duplicates-with-unique.md) | [Next: Connect Tables with Foreign Keys](./056-connect-tables-with-foreign-keys.md) |
## References

- [Primary keys](https://dev.mysql.com/doc/refman/8.4/en/create-table.html)

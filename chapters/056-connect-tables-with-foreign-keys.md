# Chapter 056 - Connect Tables with Foreign Keys

| [Previous: Identify Rows with Primary Keys](./055-identify-rows-with-primary-keys.md) | [Next: Validate Rows with CHECK](./057-validate-rows-with-check.md) |
| --- | ---: |

**Course section:** Databases, tables, and integrity
**Prerequisites:** Chapter 055
**Core idea:** Connect Tables with Foreign Keys with clear rules, examples, and safe data design.

## The idea

A foreign key links child rows to a key in a parent table. It prevents a child row from referring to a parent that does not exist.

## Define a foreign key

~~~sql
CREATE TABLE departments (
  department_id INT PRIMARY KEY,
  department_name VARCHAR(100) NOT NULL
);

CREATE TABLE employees (
  employee_id INT PRIMARY KEY,
  employee_name VARCHAR(100) NOT NULL,
  department_id INT,
  CONSTRAINT fk_employees_department
    FOREIGN KEY (department_id)
    REFERENCES departments (department_id)
);
~~~

A nullable department_id may be NULL; otherwise it must match a department key.

## Choose delete and update behavior

~~~sql
FOREIGN KEY (department_id)
REFERENCES departments (department_id)
ON DELETE RESTRICT
ON UPDATE CASCADE
~~~

RESTRICT prevents deleting a parent that still has children. CASCADE propagates a parent-key change to child rows. SET NULL clears the child reference when the parent is deleted, which requires a nullable child column. Choose behavior that matches the application's data rules.

## Requirements and common issues

Parent and child key columns need compatible types. The referenced column must be indexed, usually as a primary or unique key. Both tables should use a storage engine that supports foreign keys, commonly InnoDB.

## Questions with answers

1. What does a foreign key protect? Referential integrity between related rows.
2. Can the child foreign-key value be NULL? Yes, if the column allows NULL.
3. What does ON DELETE CASCADE do? Deletes matching child rows when the referenced parent is deleted.

## Exercises with solutions

1. Link orders to customers.

~~~sql
FOREIGN KEY (customer_id)
REFERENCES customers (customer_id)
~~~

2. Require every order to belong to a customer.

~~~sql
customer_id INT NOT NULL,
FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
~~~

## Coding challenge: library loans

Create members and loans tables so every loan references a valid member.

~~~sql
CREATE TABLE members (
  member_id INT PRIMARY KEY,
  member_name VARCHAR(100) NOT NULL
);

CREATE TABLE loans (
  loan_id INT PRIMARY KEY,
  member_id INT NOT NULL,
  borrowed_on DATE NOT NULL,
  CONSTRAINT fk_loans_member
    FOREIGN KEY (member_id)
    REFERENCES members (member_id)
    ON DELETE RESTRICT
);
~~~

The RESTRICT rule prevents deleting a member while loan records still refer to them.

| [Previous: Identify Rows with Primary Keys](./055-identify-rows-with-primary-keys.md) | [Next: Validate Rows with CHECK](./057-validate-rows-with-check.md) |
## References

- [Foreign key constraints](https://dev.mysql.com/doc/refman/8.4/en/create-table-foreign-keys.html)

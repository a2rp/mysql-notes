# Chapter 054 - Prevent Duplicates with UNIQUE

| [Previous: Require Values with NOT NULL](./053-require-values-with-not-null.md) | [Next: Identify Rows with Primary Keys](./055-identify-rows-with-primary-keys.md) |
| --- | ---: |

**Course section:** Databases, tables, and integrity
**Prerequisites:** Chapter 053
**Core idea:** Prevent Duplicates with UNIQUE with clear rules, examples, and safe data design.

## The idea

UNIQUE prevents duplicate non-NULL values in a column or combination of columns. It is useful for values such as email addresses that should not be shared by two accounts.

## Unique single column

~~~sql
CREATE TABLE members (
  member_id INT PRIMARY KEY,
  email VARCHAR(200) NOT NULL UNIQUE,
  member_name VARCHAR(100) NOT NULL
);
~~~

A second row using the same email is rejected.

## Name the constraint

~~~sql
CREATE TABLE coupons (
  coupon_id INT PRIMARY KEY,
  code VARCHAR(30) NOT NULL,
  CONSTRAINT uq_coupons_code UNIQUE (code)
);
~~~

Names make the rule easier to identify in schema changes and error messages.

## Composite UNIQUE rule

~~~sql
CREATE TABLE course_enrollments (
  learner_id INT NOT NULL,
  course_id INT NOT NULL,
  enrolled_on DATE NOT NULL,
  CONSTRAINT uq_learner_course UNIQUE (learner_id, course_id)
);
~~~

This allows a learner to enroll in many different courses, but only once in each course.

## NULL behavior

MySQL UNIQUE constraints allow multiple NULL values in many common cases because NULL is not treated as equal to another NULL. Use NOT NULL as well when a value is required.

## Questions with answers

1. What does UNIQUE prevent? Duplicate values covered by that constraint.
2. What does a composite UNIQUE constraint cover? The combination of its listed columns.
3. Does UNIQUE always imply NOT NULL? No.

## Exercises with solutions

1. Require each account email to be distinct.

~~~sql
ALTER TABLE accounts
ADD CONSTRAINT uq_accounts_email UNIQUE (email);
~~~

2. Prevent a learner from joining the same club twice.

~~~sql
CONSTRAINT uq_learner_club UNIQUE (learner_id, club_id)
~~~

## Coding challenge: unique product code

Create an inventory table with a required unique SKU and a required product name.

~~~sql
CREATE TABLE inventory_items (
  item_id INT PRIMARY KEY,
  sku VARCHAR(40) NOT NULL,
  item_name VARCHAR(120) NOT NULL,
  CONSTRAINT uq_inventory_items_sku UNIQUE (sku)
);
~~~

The UNIQUE rule prevents accidental duplicate SKU values.

| [Previous: Require Values with NOT NULL](./053-require-values-with-not-null.md) | [Next: Identify Rows with Primary Keys](./055-identify-rows-with-primary-keys.md) |
## References

- [UNIQUE constraint](https://dev.mysql.com/doc/refman/8.4/en/create-table.html)

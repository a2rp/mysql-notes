# Chapter 053 - Require Values with NOT NULL

| [Previous: Understand Table Constraints](./052-understand-table-constraints.md) | [Next: Prevent Duplicates with UNIQUE](./054-prevent-duplicates-with-unique.md) |
| --- | ---: |

**Course section:** Databases, tables, and integrity
**Prerequisites:** Chapter 052
**Core idea:** Require Values with NOT NULL with clear rules, examples, and safe data design.

## The idea

NOT NULL means a column must have a value in every row. It does not mean that text must be non-empty or that a number must be nonzero.

## Require values when creating a table

~~~sql
CREATE TABLE contacts (
  contact_id INT PRIMARY KEY,
  full_name VARCHAR(120) NOT NULL,
  email VARCHAR(200) NOT NULL,
  phone VARCHAR(30)
);
~~~

phone is optional because it has no NOT NULL constraint.

## Add NOT NULL to an existing column

~~~sql
ALTER TABLE contacts
MODIFY COLUMN full_name VARCHAR(120) NOT NULL;
~~~

This can fail if existing rows have NULL full_name values. Find them before altering:

~~~sql
SELECT contact_id
FROM contacts
WHERE full_name IS NULL;
~~~

Resolve missing values meaningfully before changing the definition.

## NULL differs from empty text

An empty string is a value; NULL means no value is present:

~~~sql
INSERT INTO contacts (contact_id, full_name, email, phone)
VALUES (1, '', 'reader@example.test', NULL);
~~~

The empty name above satisfies NOT NULL even though it may be undesirable. Add application validation or a CHECK rule if empty text must also be rejected.

## Questions with answers

1. Does NOT NULL reject an empty string? No, an empty string is not NULL.
2. Can an omitted NOT NULL column be filled automatically? Only if it has a default or another permitted value mechanism.
3. What must be handled before adding NOT NULL to old data? Existing NULL values.

## Exercises with solutions

1. Make task titles mandatory.

~~~sql
CREATE TABLE tasks (
  task_id INT PRIMARY KEY,
  title VARCHAR(120) NOT NULL
);
~~~

2. Find profiles with missing display names.

~~~sql
SELECT profile_id
FROM profiles
WHERE display_name IS NULL;
~~~

## Coding challenge: required book details

Create a catalog table where title and author are required, while publication date is optional.

~~~sql
CREATE TABLE book_catalog (
  catalog_id INT PRIMARY KEY,
  title VARCHAR(150) NOT NULL,
  author VARCHAR(100) NOT NULL,
  published_on DATE
);
~~~

The omitted NOT NULL on published_on allows unknown dates.

| [Previous: Understand Table Constraints](./052-understand-table-constraints.md) | [Next: Prevent Duplicates with UNIQUE](./054-prevent-duplicates-with-unique.md) |
## References

- [NOT NULL constraint](https://dev.mysql.com/doc/refman/8.4/en/create-table.html)

# Chapter 051 - Change a Table with ALTER

| [Previous: Remove a Table](./050-remove-a-table.md) | [Next: Understand Table Constraints](./052-understand-table-constraints.md) |
| --- | ---: |

**Course section:** Databases, tables, and integrity
**Prerequisites:** Chapter 050
**Core idea:** Change a Table with ALTER safely and understand its effect on stored data.

## The idea

ALTER TABLE changes an existing table's structure. Depending on the operation, it can add, modify, rename, or remove columns. Structural changes can affect data and application code, so inspect the table first.

## Add a column

~~~sql
ALTER TABLE books
ADD COLUMN isbn VARCHAR(20);
~~~

To add more than one column:

~~~sql
ALTER TABLE books
  ADD COLUMN publisher VARCHAR(100),
  ADD COLUMN page_count INT;
~~~

## Rename a column

MySQL supports RENAME COLUMN:

~~~sql
ALTER TABLE books
RENAME COLUMN published_year TO publication_year;
~~~

## Change a column definition

~~~sql
ALTER TABLE books
MODIFY COLUMN title VARCHAR(200) NOT NULL;
~~~

MODIFY changes the definition but keeps the column name. Existing values must satisfy the new definition.

## Drop a column

~~~sql
ALTER TABLE books
DROP COLUMN isbn;
~~~

Dropping a column also discards its stored values. Check dependencies and back up important data first.

## Questions with answers

1. What does ALTER TABLE do? Changes a table's structure.
2. Which clause adds a new column? ADD COLUMN.
3. What is the consequence of DROP COLUMN? That column and its values are removed.

## Exercises with solutions

1. Add a notes column to members.

~~~sql
ALTER TABLE members
ADD COLUMN notes VARCHAR(255);
~~~

2. Rename notes to member_notes.

~~~sql
ALTER TABLE members
RENAME COLUMN notes TO member_notes;
~~~

## Coding challenge: extend a book catalog

Add a publication date and then make the title column allow up to 200 characters.

~~~sql
ALTER TABLE books
ADD COLUMN publication_date DATE;

ALTER TABLE books
MODIFY COLUMN title VARCHAR(200);
~~~

Use DESCRIBE books after each change to confirm the intended structure.

| [Previous: Remove a Table](./050-remove-a-table.md) | [Next: Understand Table Constraints](./052-understand-table-constraints.md) |
## References

- [ALTER TABLE](https://dev.mysql.com/doc/refman/8.4/en/alter-table.html)

| [Previous: Understand MySQL as a Database System](002-understand-mysql-as-a-database-system.md) | [All chapters](./) |
| --- | ---: |

# 003 - Organize Information in Relational Tables

**Course section:** MySQL foundations  
**Prerequisites:** Chapters 001 and 002, or a basic understanding of MySQL databases and SQL.  
**Core idea:** An RDBMS stores related facts in tables and connects records through key columns.

## What RDBMS means

RDBMS stands for **Relational Database Management System**. It is software for storing and managing information arranged in tables. MySQL is an RDBMS.

A table has:

- **Columns**, which describe the kinds of values the table can store.
- **Rows**, which hold one record each.
- **Cells**, which hold one value at the intersection of a row and a column.

Consider a small `members` table:

| member_id | member_name | email |
| ---: | --- | --- |
| 1 | Asha Rao | asha@example.test |
| 2 | Ravi Sen | ravi@example.test |

`member_id`, `member_name`, and `email` are columns. Each member is represented by one row. `Asha Rao` is a cell value in the `member_name` column.

## Give each row a stable identity

A primary key identifies one row uniquely. It should not depend on a person's name or another value that might change. An integer identifier is a common choice for a beginner example:

~~~sql
CREATE TABLE members (
    member_id INT PRIMARY KEY,
    member_name VARCHAR(100) NOT NULL,
    email VARCHAR(160) NOT NULL
);
~~~

`PRIMARY KEY` makes `member_id` unique and prevents it from being `NULL`. `VARCHAR(100)` allows a text value up to 100 characters. `NOT NULL` says that a value is required.

Add two records by naming their columns:

~~~sql
INSERT INTO members (member_id, member_name, email)
VALUES
    (1, 'Asha Rao', 'asha@example.test'),
    (2, 'Ravi Sen', 'ravi@example.test');
~~~

Read back selected fields:

~~~sql
SELECT member_id, member_name, email
FROM members;
~~~

The query returns one result row for each stored member. It names the columns the reader needs instead of relying on an unclear position in the output.

## Connect related tables with a foreign key

Suppose one member can place several orders. Putting all order details into the member row would make it difficult to store a changing number of orders. Instead, keep members and orders in separate tables. Each order stores the identifier of the member who placed it.

~~~sql
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    member_id INT NOT NULL,
    order_date DATE NOT NULL,
    total DECIMAL(8, 2) NOT NULL,
    FOREIGN KEY (member_id) REFERENCES members(member_id)
);
~~~

`order_id` identifies an order. `member_id` in `orders` is a foreign key that refers to the primary key in `members`. The foreign key helps prevent an order from referring to a member that does not exist.

Add two orders for the same member and one for another member:

~~~sql
INSERT INTO orders (order_id, member_id, order_date, total)
VALUES
    (501, 1, '2026-11-10', 42.50),
    (502, 1, '2026-11-14', 18.00),
    (503, 2, '2026-11-15', 75.25);
~~~

This is a **one-to-many relationship**: one member can be related to many orders. The `member_id` value in an order points to exactly one member.

## Read related data with a join

The tables remain separate, but a query can combine their rows when their key values match:

~~~sql
SELECT
    members.member_name,
    orders.order_id,
    orders.total
FROM members
JOIN orders
    ON orders.member_id = members.member_id
ORDER BY orders.order_id;
~~~

`JOIN` matches rows from the two tables. The `ON` condition states how they are related. The result includes the member's name beside each order. The stored name still lives in `members`, so it does not need to be copied into every order row.

## Avoid putting lists inside a single field

This is hard to query and maintain:

| member_id | member_name | favorite_categories |
| ---: | --- | --- |
| 1 | Asha Rao | fiction, history, travel |

The `favorite_categories` cell contains several separate values. Searching for one category, renaming it, or preventing inconsistent spelling becomes awkward. A relational design stores one value per cell and uses another table when a member can have several categories.

For example, a `categories` table can hold category names, while a link table can associate members and categories:

~~~sql
CREATE TABLE categories (
    category_id INT PRIMARY KEY,
    category_name VARCHAR(80) NOT NULL UNIQUE
);

CREATE TABLE member_categories (
    member_id INT NOT NULL,
    category_id INT NOT NULL,
    PRIMARY KEY (member_id, category_id),
    FOREIGN KEY (member_id) REFERENCES members(member_id),
    FOREIGN KEY (category_id) REFERENCES categories(category_id)
);
~~~

`member_categories` is a junction table. Its combined primary key prevents the same category association from being entered twice for the same member. This arrangement supports a many-to-many relationship: a member can have several categories, and a category can belong to several members.

## Practical table design habits

- Give tables names that describe the kind of thing each row represents.
- Give each table a primary key so a row has a stable identifier.
- Store a single value in each cell instead of a comma-separated list.
- Store a fact in one appropriate place and use keys to refer to it.
- Use foreign keys when one table depends on records in another table.
- Choose column types that fit the values, such as `DATE` for dates and `DECIMAL` for exact monetary amounts.

Relational design is more than drawing tables. Keys and constraints help the database protect consistency as data is added or changed.

## Solved review questions

### Question 1: What is the difference between a row and a column?

**Answer:** A row represents one record. A column represents one kind of value shared by records, such as `email`.

### Question 2: Why does `orders` store `member_id`?

**Answer:** It records which member placed each order. The foreign key connects the order to the member without copying the member's details into every order.

### Question 3: What relationship exists when one member can place many orders?

**Answer:** It is one-to-many. The member is the one side, and orders are the many side.

### Question 4: Why is a comma-separated list in one cell inconvenient?

**Answer:** Individual values are harder to search, validate, update, and relate to other records. A separate table and keys provide a clearer structure.

## Solved exercises

### Exercise 1: Identify table parts

For the `members` table, name its primary key, one text column, and the number of rows inserted above.

**Solution:** `member_id` is the primary key, `member_name` is a text column, and two rows were inserted.

### Exercise 2: Choose the relationship

Can one member be linked to order 501 and order 502? What makes that possible?

**Solution:** Yes. Both order rows store `member_id = 1`. The foreign key connects each order to the same member row.

### Exercise 3: Plan a course registration table

A learner may register for many workshops, and each workshop may have many learners. Which tables should store the data?

**Solution:** Use `learners` and `workshops` for the two kinds of records, then use a `registrations` junction table with foreign keys to both. A composite primary key can prevent duplicate registrations for the same learner and workshop.

~~~sql
CREATE TABLE learners (
    learner_id INT PRIMARY KEY,
    learner_name VARCHAR(100) NOT NULL
);

CREATE TABLE workshops (
    workshop_id INT PRIMARY KEY,
    workshop_title VARCHAR(120) NOT NULL
);

CREATE TABLE registrations (
    learner_id INT NOT NULL,
    workshop_id INT NOT NULL,
    registered_on DATE NOT NULL,
    PRIMARY KEY (learner_id, workshop_id),
    FOREIGN KEY (learner_id) REFERENCES learners(learner_id),
    FOREIGN KEY (workshop_id) REFERENCES workshops(workshop_id)
);
~~~

## Solved coding challenge

Create a tiny library design. A reader can borrow several books, and a book can be borrowed by different readers over time. Store readers, books, and borrowing records separately. Include keys and a date for each borrowing record.

~~~sql
CREATE TABLE readers (
    reader_id INT PRIMARY KEY,
    reader_name VARCHAR(100) NOT NULL
);

CREATE TABLE books (
    book_id INT PRIMARY KEY,
    book_title VARCHAR(160) NOT NULL
);

CREATE TABLE borrowings (
    borrowing_id INT PRIMARY KEY,
    reader_id INT NOT NULL,
    book_id INT NOT NULL,
    borrowed_on DATE NOT NULL,
    returned_on DATE NULL,
    FOREIGN KEY (reader_id) REFERENCES readers(reader_id),
    FOREIGN KEY (book_id) REFERENCES books(book_id)
);

INSERT INTO readers (reader_id, reader_name)
VALUES (1, 'Asha Rao');

INSERT INTO books (book_id, book_title)
VALUES (101, 'The Quiet Observatory');

INSERT INTO borrowings
    (borrowing_id, reader_id, book_id, borrowed_on, returned_on)
VALUES
    (9001, 1, 101, '2026-11-20', NULL);

SELECT
    readers.reader_name,
    books.book_title,
    borrowings.borrowed_on,
    borrowings.returned_on
FROM borrowings
JOIN readers
    ON readers.reader_id = borrowings.reader_id
JOIN books
    ON books.book_id = borrowings.book_id;
~~~

The `borrowings` table links a reader to a book and records the date. `returned_on` can be `NULL` while the book has not yet been returned. Keeping each kind of record in its own table avoids repeating reader and book details.

| [Previous: Understand MySQL as a Database System](002-understand-mysql-as-a-database-system.md) | [All chapters](./) |
| --- | ---: |
## References

- [MySQL data types](https://dev.mysql.com/doc/refman/8.4/en/data-types.html)

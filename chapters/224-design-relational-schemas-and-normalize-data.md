# Chapter 224 - Design Relational Schemas and Normalize Data

| [Previous: Chapter 223 - Create Reusable Stored Functions](./223-create-reusable-stored-functions.md) | [Next: Chapter 225 - Store and Compare Text with Character Sets and Collations](./225-store-and-compare-text-with-character-sets-and-collations.md) |

**Course section:** Database design and advanced topics
**Prerequisites:** Tables, primary keys, foreign keys, and basic SELECT queries
**Core idea:** Good database design stores each fact in a sensible place, connects related records with keys, and avoids unnecessary duplication.

## Start with the questions the database must answer

Before creating tables, write down the information to store and the questions people need to ask. A course platform might need to answer:

- Which learners are enrolled in each course?
- Who teaches a course?
- When did a learner enroll?
- How many active enrollments does each course have?

These questions help reveal the entities, attributes, and relationships. Do not begin by putting every value into one giant table.

## Identify entities and attributes

An entity is a kind of thing the system stores records about. A simple course platform might have:

| Entity | Example attributes |
| --- | --- |
| Learner | learner ID, name, email |
| Course | course ID, title, teacher ID |
| Teacher | teacher ID, name |
| Enrollment | learner ID, course ID, enrollment date, status |

An attribute should describe the entity that owns it. A learner's email belongs to the learner record; a course's title belongs to the course record.

## Draw relationships before writing SQL

A text version of the relationship diagram:

~~~text
TEACHER 1 ─── many COURSE
LEARNER 1 ─── many ENROLLMENT many ─── 1 COURSE
~~~

One teacher can teach many courses. A learner can enroll in many courses, and each course can have many learners. The many-to-many relationship is represented by an `enrollments` junction table.

Choose relationship rules deliberately:

- **One-to-one:** each row in A is related to at most one row in B.
- **One-to-many:** one parent can relate to many child rows; the child stores the parent's foreign key.
- **Many-to-many:** both sides can have many related rows; create a junction table with foreign keys to both sides.

## Build a normalized design

~~~sql
CREATE TABLE teachers (
  teacher_id INT PRIMARY KEY,
  teacher_name VARCHAR(100) NOT NULL
);

CREATE TABLE learners (
  learner_id INT PRIMARY KEY,
  learner_name VARCHAR(100) NOT NULL,
  email VARCHAR(254) NOT NULL UNIQUE
);

CREATE TABLE courses (
  course_id INT PRIMARY KEY,
  course_title VARCHAR(150) NOT NULL,
  teacher_id INT NOT NULL,
  FOREIGN KEY (teacher_id) REFERENCES teachers(teacher_id)
);

CREATE TABLE enrollments (
  learner_id INT NOT NULL,
  course_id INT NOT NULL,
  enrolled_on DATE NOT NULL,
  status VARCHAR(20) NOT NULL DEFAULT 'active',
  PRIMARY KEY (learner_id, course_id),
  FOREIGN KEY (learner_id) REFERENCES learners(learner_id),
  FOREIGN KEY (course_id) REFERENCES courses(course_id)
);
~~~

The composite primary key prevents the same learner from being enrolled in the same course twice. If re-enrollment history is required, model enrollment attempts as separate records with their own ID and dates instead.

## Why normalization helps

Normalization organizes data to reduce duplicate facts and update errors. Imagine storing a course title and teacher name on every learner enrollment row. If the teacher's name changes, many records must be updated. Missing one creates inconsistent data.

In a normalized design, the course row stores its teacher ID, and the teacher name is stored once in `teachers`. Enrollment rows connect learners to courses without copying those names.

### First normal form: one value per field

Keep fields atomic for the way the application uses them. Avoid columns like `course_1`, `course_2`, `course_3`, or a comma-separated list of course IDs in one cell.

Instead of:

~~~text
learner_id | name | courses
1          | Isha | 10, 12, 15
~~~

Use one enrollment row per learner-course relationship:

~~~text
learner_id | course_id
1          | 10
1          | 12
1          | 15
~~~

### Second normal form: depend on the whole key

This matters when a table has a composite key. In an enrollment table keyed by `(learner_id, course_id)`, an attribute such as `enrolled_on` describes that particular enrollment and depends on both key columns. A learner's name depends only on `learner_id`, so it belongs in `learners`, not in every enrollment row.

### Third normal form: keep non-key facts with their subject

Avoid storing a fact that depends on another non-key fact instead of the row's key. If each `teacher_id` determines one `teacher_email`, store the email in `teachers`. Repeating teacher email in every course row can produce inconsistent copies.

For beginner designs, a useful check is: does every non-key column describe this table's key, the whole key, and nothing but the key?

## Avoid common update anomalies

- **Update anomaly:** the same fact appears in many rows and must be changed everywhere.
- **Insert anomaly:** you cannot record one fact until an unrelated fact also exists.
- **Delete anomaly:** deleting one record accidentally removes the only copy of another useful fact.

Separating learners, courses, teachers, and enrollments helps prevent these problems.

## Choose keys and constraints

- Give each entity a stable primary key.
- Use UNIQUE for candidate keys such as an email when the business rule requires uniqueness.
- Use foreign keys to enforce relationships.
- Use NOT NULL for required facts.
- Add CHECK constraints for simple row rules where supported.
- Choose whether a composite key or a surrogate enrollment ID best represents the row's identity.

Keys identify rows. Descriptive names are useful for people, but they can change, contain duplicates, or be inconvenient as references.

## Query across the relationships

~~~sql
SELECT
  l.learner_name,
  c.course_title,
  e.enrolled_on,
  e.status
FROM enrollments AS e
JOIN learners AS l ON l.learner_id = e.learner_id
JOIN courses AS c ON c.course_id = e.course_id
ORDER BY l.learner_name, c.course_title;
~~~

The normalized model stores facts in separate tables; JOIN reconstructs the combined view needed by a report.

## When denormalization can be appropriate

Denormalization intentionally duplicates or precomputes data to improve a measured read workload. It adds consistency work: every copy must remain correct. Start with a clear normalized model, measure real queries, and denormalize only when there is a specific need and a plan to maintain consistency.

## Worked example: repair a repeating-column design

Given a table `student_courses(student_id, student_name, course_1, course_2, course_3)`, move to one learner row and one enrollment row per course.

**Solution design:**

~~~sql
CREATE TABLE students (
  student_id INT PRIMARY KEY,
  student_name VARCHAR(100) NOT NULL
);

CREATE TABLE student_courses (
  student_id INT NOT NULL,
  course_id INT NOT NULL,
  PRIMARY KEY (student_id, course_id),
  FOREIGN KEY (student_id) REFERENCES students(student_id),
  FOREIGN KEY (course_id) REFERENCES courses(course_id)
);
~~~

Now adding a fourth course requires another row, not a schema change. Course titles remain stored once in `courses`.

## Quick questions with answers

1. **Where should a many-to-many relationship be stored?**
   In a junction table with foreign keys to both related tables.

2. **Why avoid comma-separated IDs in a column?**
   Individual relationships become difficult to validate, join, update, and index.

3. **What problem does normalization reduce?**
   Redundant facts and the update, insert, and delete anomalies they can cause.

4. **When could denormalization be justified?**
   After measuring a real performance need and deciding how duplicated values stay consistent.

5. **Why use foreign keys?**
   They enforce that a child row refers to an existing parent row.

## Exercises with solutions

### Exercise 1: model authors and books

An author can write many books, and a book can have several authors. Name the tables needed and the relationship table.

**Solution:** `authors`, `books`, and `book_authors(author_id, book_id)`. The relationship table uses foreign keys to both parent tables and can use `(author_id, book_id)` as a composite primary key.

### Exercise 2: find a misplaced attribute

In an `enrollments(learner_id, course_id, learner_email, enrolled_on)` table, where should `learner_email` normally live?

**Solution:** In the `learners` table because it describes the learner, not one learner-course enrollment.

### Exercise 3: list a learner's courses

Write a query to return course titles for learner 4 using `enrollments` and `courses`.

**Solution:**

~~~sql
SELECT c.course_title
FROM enrollments AS e
JOIN courses AS c ON c.course_id = e.course_id
WHERE e.learner_id = 4
ORDER BY c.course_title;
~~~

## Coding challenge: design a small library schema

Create a normalized design for books, members, and loans. A book can be loaned many times over time, while one loan refers to one book and one member. Include keys and a query for currently active loans.

**Solved solution:**

~~~sql
CREATE TABLE library_books (
  book_id INT PRIMARY KEY,
  title VARCHAR(160) NOT NULL,
  isbn VARCHAR(20) UNIQUE
);

CREATE TABLE library_members (
  member_id INT PRIMARY KEY,
  member_name VARCHAR(100) NOT NULL,
  email VARCHAR(254) NOT NULL UNIQUE
);

CREATE TABLE book_loans (
  loan_id INT PRIMARY KEY,
  book_id INT NOT NULL,
  member_id INT NOT NULL,
  loaned_on DATE NOT NULL,
  returned_on DATE,
  FOREIGN KEY (book_id) REFERENCES library_books(book_id),
  FOREIGN KEY (member_id) REFERENCES library_members(member_id)
);

SELECT b.title, m.member_name, l.loaned_on
FROM book_loans AS l
JOIN library_books AS b ON b.book_id = l.book_id
JOIN library_members AS m ON m.member_id = l.member_id
WHERE l.returned_on IS NULL
ORDER BY l.loaned_on;
~~~

Each loan gets its own ID so the same member can borrow the same book again later without overwriting the old loan history.

## Key takeaways

- Model entities and relationships before creating tables.
- Use junction tables for many-to-many relationships.
- Normalize to keep each fact in the place it depends on and reduce anomalies.
- Use keys and constraints to express identity and relationships.
- Denormalize only for a measured reason and with a consistency plan.

| [Previous: Chapter 223 - Create Reusable Stored Functions](./223-create-reusable-stored-functions.md) | [Next: Chapter 225 - Store and Compare Text with Character Sets and Collations](./225-store-and-compare-text-with-character-sets-and-collations.md) |
## References

- [MySQL database design](https://dev.mysql.com/doc/refman/8.4/en/database-use.html)

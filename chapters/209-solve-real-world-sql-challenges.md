# Chapter 209 - Solve Real-World SQL Challenges

| [Previous: Chapter 208 - Build SQL Skill with Solved Exercises](./208-build-skill-with-solved-sql-exercises.md) | [Next: Chapter 210 - Map Your MySQL Learning Journey](./210-map-your-mysql-learning-journey.md) |

**Course section:** Review, practice, and learning tools
**Prerequisites:** Chapters 001â€“208
**Core idea:** A coding challenge combines multiple SQL skills into a realistic task. This chapter builds a small library report from a compact dataset and solves three challenges step by step.

## Challenge workspace

Use temporary tables so practice data is limited to the current session.

~~~sql
CREATE TEMPORARY TABLE books (
  book_id INT PRIMARY KEY,
  title VARCHAR(80) NOT NULL,
  genre VARCHAR(30) NOT NULL,
  published_year INT NOT NULL,
  available BOOLEAN NOT NULL
);

INSERT INTO books VALUES
  (1, 'River Maps', 'Adventure', 2018, TRUE),
  (2, 'Quiet Stars', 'Science', 2022, TRUE),
  (3, 'Old Harbor', 'Adventure', 2005, FALSE),
  (4, 'Tiny Planets', 'Science', 2020, TRUE),
  (5, 'Garden Notes', 'Nature', 2015, FALSE);

CREATE TEMPORARY TABLE loans (
  loan_id INT PRIMARY KEY,
  book_id INT NOT NULL,
  member_name VARCHAR(50) NOT NULL,
  days_borrowed INT NOT NULL
);

INSERT INTO loans VALUES
  (501, 1, 'Asha', 7),
  (502, 1, 'Ravi', 4),
  (503, 2, 'Asha', 10),
  (504, 4, 'Noor', 3);
~~~

## Coding challenge

### Challenge 1: Availability catalogue

Show all books, their genre, and a friendly availability label. Put available titles first, then sort alphabetically.

### Solution

~~~sql
SELECT title,
       genre,
       CASE
         WHEN available = TRUE THEN 'Available'
         ELSE 'Checked out'
       END AS availability
FROM books
ORDER BY available DESC, title;
~~~

**Solved result:** Quiet Stars, River Maps, and Tiny Planets are Available; Garden Notes and Old Harbor are Checked out.

## Challenge 2: Popular genres

Find how many books exist in each genre and keep only genres with at least two books.

### Solution

~~~sql
SELECT genre, COUNT(*) AS book_coun
FROM books
GROUP BY genre
HAVING COUNT(*) >= 2
ORDER BY book_count DESC, genre;
~~~

**Solved result:** Adventure = 2 and Science = 2.

## Challenge 3: Member borrowing summary

For each member, show the number of loans and their total borrowed days. Sort by total days from highest to lowest.

### Solution

~~~sql
SELECT member_name,
       COUNT(*) AS loan_count,
       SUM(days_borrowed) AS total_days
FROM loans
GROUP BY member_name
ORDER BY total_days DESC, member_name;
~~~

**Solved result:** Asha has 2 loans and 17 days; Ravi has 1 loan and 4 days; Noor has 1 loan and 3 days.

## Challenge 4: Find books never borrowed

List every title with its matching loan ID when one exists. Keep books without a loan too.

### Solution

~~~sql
SELECT books.title, loans.loan_id
FROM books
LEFT JOIN loans
  ON books.book_id = loans.book_id
WHERE loans.loan_id IS NULL
ORDER BY books.title;
~~~

**Solved result:** Garden Notes and Old Harbor have never been borrowed.

## Challenge 5: Average loan length by genre

Show each genre's average number of borrowed days. Include only genres whose average is at least 5 days.

### Solution

~~~sql
SELECT books.genre, AVG(loans.days_borrowed) AS average_days
FROM loans
INNER JOIN books
  ON loans.book_id = books.book_id
GROUP BY books.genre
HAVING AVG(loans.days_borrowed) >= 5
ORDER BY average_days DESC;
~~~

**Solved result:** Science has an average of 6.5 days; Adventure has 5.5 days.

## Questions and answers

**Q: Why is the WHERE clause used with IS NULL in Challenge 4?**

**Answer:** The LEFT JOIN produces NULL loan columns for books with no match. Filtering those rows finds books that have never been borrowed.

**Q: Why group by member_name in Challenge 3?**

**Answer:** The requested summary is one row per member.

## Exercises with solutions

### Exercise 1: List available Science books

~~~sql
SELECT title
FROM books
WHERE genre = 'Science'
  AND available = TRUE
ORDER BY title;
~~~

**Solution:** Quiet Stars and Tiny Planets.

### Exercise 2: Count loans longer than five days

~~~sql
SELECT COUNT(*) AS long_loans
FROM loans
WHERE days_borrowed > 5;
~~~

**Solution:** 2 loans.

### Exercise 3: Show titles published since 2020

~~~sql
SELECT title, published_year
FROM books
WHERE published_year >= 2020
ORDER BY published_year;
~~~

**Solution:** Quiet Stars (2022) and Tiny Planets (2020), ordered by the query's ascending year.

## Key takeaways

- Turn a challenge into smaller questions: which rows, which groups, which output?
- Use joins to bring related facts together.
- Verify results with expected counts and a few hand-checked values.

| [Previous: Chapter 208 - Build SQL Skill with Solved Exercises](./208-build-skill-with-solved-sql-exercises.md) | [Next: Chapter 210 - Map Your MySQL Learning Journey](./210-map-your-mysql-learning-journey.md) |
## References

- [MySQL Reference Manual](https://dev.mysql.com/doc/refman/8.4/en/)

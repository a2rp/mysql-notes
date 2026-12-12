# Chapter 211 - Follow a Steady MySQL Study Plan

| [Previous: Chapter 210 - Map Your MySQL Learning Journey](./210-map-your-mysql-learning-journey.md) | [Next: Chapter 212 - Answer Data Questions with Subqueries](./212-answer-data-questions-with-subqueries.md) |

**Course section:** Review, practice, and learning tools
**Prerequisites:** Chapters 001-210
**Core idea:** A steady plan works better than trying to memorize every command at once. This four-week schedule mixes short reading sessions, hands-on queries, review, and one final project.

## Set a simple routine

Aim for five study sessions a week, around 30–45 minutes each. If you have less time, keep the same sequence and spread it over more weeks.

For each session:

1. Read one or two chapters.
2. Type every important example yourself.
3. Change one value or condition and predict the result.
4. Complete the exercises before reading their solutions.
5. Write down one mistake and the rule that fixed it.

## Four-week study plan

| Week | Focus | Suggested work | End-of-week checkpoint |
| --- | --- | --- | --- |
| 1 | Foundations and querying | Chapters 001–066, split into short blocks | Build SELECT, WHERE, ORDER BY, aggregate, and JOIN queries without copying |
| 2 | Text and numeric functions | Chapters 067–135 | Clean a text value and solve a numeric calculation task |
| 3 | Date/time and conversion functions | Chapters 136–204 | Extract date parts, compare dates, handle NULL, and explain a conversion |
| 4 | Applied practice and revision | Chapters 205–211 | Complete the quiz, exercises, library project, and a personal review |

## Suggested session pattern

### Session A: Learn

Read the core ideas and note unfamiliar terms. Type the examples.

### Session B: Predic

Before running each query, write down the rows or scalar value you expect. Run it and compare.

### Session C: Practice

Do the exercises without viewing answers. Mark any query you could not explain.

### Session D: Apply

Create a small variation: change a filter, add an aggregate, or join another table.

### Session E: Review

Retry missed questions from memory and explain why the final query works.

## Keep a progress log

Use a simple table in your own notes:

| Date | Chapters practiced | Query I can now write | Question to revisit |
| --- | --- | --- | --- |
| Example: Monday | 005–008 | Filtered and sorted product list | Difference between NULL and empty text |

Update it after each study week. The purpose is to see progress and find gaps, not to record perfect performance.

## Questions and answers

**Q: What if I miss several study days?**

**Answer:** Resume from the last checkpoint. Do not restart the course; make the next session shorter if needed.

**Q: Should I read all examples before trying exercises?**

**Answer:** Read the core concept and a few examples, then attempt exercises. Return to examples only when you need a hint.

## Exercises with solutions

### Exercise 1: Plan three sessions for learning joins

**Solution:** Session 1: read and type INNER JOIN examples. Session 2: compare INNER and LEFT JOIN with unmatched rows. Session 3: solve a report that combines two related tables.

### Exercise 2: You got 6 of 12 quiz questions correct. What next?

**Solution:** Review the missed concepts, revisit the corresponding chapters, and retake the quiz after solving two fresh queries for each weak area.

### Exercise 3: Your query returns the right values in a different order. What should you add?

**Solution:** Add ORDER BY with the desired column and direction.

## Coding challenge: Build a weekly learning repor

Write a reusable SQL query that reports the number of orders by status, ordered from the largest count to the smallest.

~~~sql
SELECT order_status,
       COUNT(*) AS order_coun
FROM orders
GROUP BY order_status
ORDER BY order_count DESC, order_status;
~~~

**Solved result:** Returns one row per status, counts its orders, and sorts larger counts first. The orders table must exist in the selected database or practice session.

## Key takeaways

- Short, repeated practice builds recall.
- Predict outputs before running queries.
- Keep a progress log and use missed questions to choose review topics.

| [Previous: Chapter 210 - Map Your MySQL Learning Journey](./210-map-your-mysql-learning-journey.md) | [Next: Chapter 212 - Answer Data Questions with Subqueries](./212-answer-data-questions-with-subqueries.md) |
## References

- [MySQL getting started](https://dev.mysql.com/doc/mysql-getting-started/en/)

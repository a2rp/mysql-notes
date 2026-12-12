# Chapter 196 - Choose Between Results with IF

| [Previous: Chapter 195 - Find the Current Database with DATABASE](./195-find-selected-database-with-database.md) | [Next: Chapter 197 - Replace Missing Values with IFNULL](./197-replace-null-values-with-ifnull.md) |

**Course section:** MySQL functions and session tools
**Prerequisites:** Basic SELECT queries and SQL values
**Core idea:** IF() evaluates a condition and returns one expression for true or another for false. It is useful for concise two-way labels and calculations.

## What IF() does

IF() evaluates a condition and returns one expression for true or another for false. It is useful for concise two-way labels and calculations.

## Syntax

~~~sql
SELECT IF(condition, value_if_true, value_if_false);
~~~

## Worked examples

### Example 1

~~~sql
SELECT IF(8 > 5, 'large', 'small') AS size_label;
~~~

**Result:** large - the condition is true.

### Example 2

~~~sql
SELECT IF(3 = 4, 'equal', 'different') AS comparison;
~~~

**Result:** different - the condition is false.

### Example 3

~~~sql
SELECT IF(NULL, 'yes', 'no') AS null_condition;
~~~

**Result:** no - a NULL condition is not true.

### Example 4

~~~sql
SELECT IF(72 >= 60, 'pass', 'retry') AS outcome;
~~~

**Result:** pass - 72 meets the threshold.

## Practical guidance

- Run each query in a MySQL session and inspect the returned value.
- Use a clear alias so the result column explains its purpose.
- Try boundary cases relevant to the expression, including NULL and invalid input where safe.

## Common mistakes

- IF() is best for a simple two-outcome choice; use CASE for several branches.
- A NULL condition selects the false expression.
- Keep the true and false return values compatible so the result is predictable.

## Questions and answers

**Q: What does the first worked query demonstrate?**

~~~sql
SELECT IF(8 > 5, 'large', 'small') AS size_label;
~~~

**Answer:** large - the condition is true.

**Q: What is one safe-use rule?**

**Answer:** IF() is best for a simple two-outcome choice; use CASE for several branches.

## Exercises with solutions

### Exercise 1
Predict this query's result, then run it.

~~~sql
SELECT IF(3 = 4, 'equal', 'different') AS comparison;
~~~

**Solution:** different - the condition is false.

### Exercise 2
Check the edge case shown here.

~~~sql
SELECT IF(72 >= 60, 'pass', 'retry') AS outcome;
~~~

**Solution:** pass - 72 meets the threshold.

### Exercise 3
Name one case where another SQL feature may be a better fit.

**Solution:** A NULL condition selects the false expression.

## Coding challenge

Use IF() to solve a small real-world query task.

~~~sql
SELECT IF(17 % 2 = 0, 'even', 'odd') AS parity;
~~~

**Solved result:** odd - the remainder after division by 2 is 1.

## Key takeaways

- IF() is best for a simple two-outcome choice; use CASE for several branches.
- A NULL condition selects the false expression.
- Keep the true and false return values compatible so the result is predictable.

| [Previous: Chapter 195 - Find the Current Database with DATABASE](./195-find-selected-database-with-database.md) | [Next: Chapter 197 - Replace Missing Values with IFNULL](./197-replace-null-values-with-ifnull.md) |
## References

- [IF() function](https://dev.mysql.com/doc/refman/8.4/en/flow-control-functions.html#function_if)

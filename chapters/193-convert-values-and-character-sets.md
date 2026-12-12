# Chapter 193 - Convert Types and Character Sets with CONVERT

| [Previous: Chapter 192 - Convert Number Bases with CONV](./192-convert-number-bases-with-conv.md) | [Next: Chapter 194 - Check Effective Account with CURRENT_USER](./194-identify-effective-account-with-current-user.md) |

**Course section:** MySQL functions and session tools
**Prerequisites:** Basic SELECT queries and SQL values
**Core idea:** CONVERT() has two useful forms: convert an expression to a data type, or convert text to a character set.

## What CONVERT() does

CONVERT() has two useful forms: convert an expression to a data type, or convert text to a character set.

## Syntax

~~~sql
SELECT CONVERT(expression, type)  |  CONVERT(text USING charset);
~~~

## Worked examples

### Example 1

~~~sql
SELECT CONVERT('42', UNSIGNED) AS count_value;
~~~

**Result:** 42 as an unsigned integer.

### Example 2

~~~sql
SELECT CONVERT(19.876, DECIMAL(5,2)) AS price;
~~~

**Result:** 19.88 rounded to two decimal places.

### Example 3

~~~sql
SELECT CONVERT('hello' USING utf8mb4) AS message;
~~~

**Result:** hello, interpreted in the requested character set.

### Example 4

~~~sql
SELECT CONVERT('2026-12-07', DATE) AS event_date;
~~~

**Result:** 2026-12-07 as a date.

## Practical guidance

- Run each query in a MySQL session and inspect the returned value.
- Use a clear alias so the result column explains its purpose.
- Try boundary cases relevant to the expression, including NULL and invalid input where safe.

## Common mistakes

- The type-conversion form is equivalent in purpose to CAST().
- The USING form converts character data between character sets; it does not format text for display.
- Choose a target type that can hold the input and check conversion warnings in application code.

## Questions and answers

**Q: What does the first worked query demonstrate?**

~~~sql
SELECT CONVERT('42', UNSIGNED) AS count_value;
~~~

**Answer:** 42 as an unsigned integer.

**Q: What is one safe-use rule?**

**Answer:** The type-conversion form is equivalent in purpose to CAST().

## Exercises with solutions

### Exercise 1
Predict this query's result, then run it.

~~~sql
SELECT CONVERT(19.876, DECIMAL(5,2)) AS price;
~~~

**Solution:** 19.88 rounded to two decimal places.

### Exercise 2
Check the edge case shown here.

~~~sql
SELECT CONVERT('2026-12-07', DATE) AS event_date;
~~~

**Solution:** 2026-12-07 as a date.

### Exercise 3
Name one case where another SQL feature may be a better fit.

**Solution:** The USING form converts character data between character sets; it does not format text for display.

## Coding challenge

Use CONVERT() to solve a small real-world query task.

~~~sql
SELECT CONVERT('8.25', DECIMAL(4,2)) + 1 AS total;
~~~

**Solved result:** 9.25 - text becomes a decimal before addition.

## Key takeaways

- The type-conversion form is equivalent in purpose to CAST().
- The USING form converts character data between character sets; it does not format text for display.
- Choose a target type that can hold the input and check conversion warnings in application code.

| [Previous: Chapter 192 - Convert Number Bases with CONV](./192-convert-number-bases-with-conv.md) | [Next: Chapter 194 - Check Effective Account with CURRENT_USER](./194-identify-effective-account-with-current-user.md) |
## References

- [Character set conversion functions](https://dev.mysql.com/doc/refman/8.4/en/cast-functions.html#function_convert)

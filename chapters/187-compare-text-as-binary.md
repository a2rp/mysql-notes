# Chapter 187 - Compare Text as Binary

| [Previous: Chapter 186 - Convert Numbers to Binary with BIN](./186-convert-numbers-to-binary-with-bin.md) | [Next: Chapter 188 - Choose Results with CASE](./188-choose-results-with-case.md) |

**Course section:** MySQL functions and session tools
**Prerequisites:** Basic SELECT queries and SQL values
**Core idea:** The BINARY cast treats text as bytes for comparison. This can make comparisons case-sensitive and sensitive to trailing spaces.

## What BINARY expression does

The BINARY cast treats text as bytes for comparison. This can make comparisons case-sensitive and sensitive to trailing spaces.

## Syntax

~~~sql
SELECT BINARY expression;
~~~

## Worked examples

### Example 1

~~~sql
SELECT BINARY 'A' = BINARY 'a' AS same;
~~~

**Result:** 0 - uppercase and lowercase have different bytes.

### Example 2

~~~sql
SELECT BINARY 'cat' = BINARY 'cat' AS same;
~~~

**Result:** 1 - identical byte sequences compare equal.

### Example 3

~~~sql
SELECT BINARY 'Hi ' = BINARY 'Hi' AS same;
~~~

**Result:** 0 - the trailing space is part of the binary value.

### Example 4

~~~sql
SELECT BINARY 'SQL' = BINARY 'sql' AS same;
~~~

**Result:** 0 - case is significant in this comparison.

## Practical guidance

- Use this function when its behavior matches the data rule you need.
- Test boundary values such as NULL, zero, empty text, or a value with different letter case where relevant.
- Keep the expression readable by giving its result a clear column alias.

## Common mistakes

- Use a binary comparison only when byte-level, case-sensitive matching is the intended rule.
- Ordinary text comparisons depend on the column's collation.
- BINARY here is a cast operator; it is not the same idea as storing a file in a BINARY column.

## Questions and answers

**Q: What does this expression return?**

~~~sql
SELECT BINARY 'A' = BINARY 'a' AS same;
~~~

**Answer:** 0 - uppercase and lowercase have different bytes.

**Q: What should I remember when using it?**

**Answer:** Use a binary comparison only when byte-level, case-sensitive matching is the intended rule.

## Exercises with solutions

### Exercise 1
Run this query and explain the result.

~~~sql
SELECT BINARY 'cat' = BINARY 'cat' AS same;
~~~

**Solution:** 1 - identical byte sequences compare equal.

### Exercise 2
Try this edge case.

~~~sql
SELECT BINARY 'SQL' = BINARY 'sql' AS same;
~~~

**Solution:** 0 - case is significant in this comparison.

### Exercise 3
State one limitation or safe-use rule for this function.

**Solution:** Ordinary text comparisons depend on the column's collation.

## Coding challenge

Write a query that uses BINARY expression for a small, realistic task. Then inspect the result.

~~~sql
SELECT BINARY 'Code' = BINARY 'code' AS exact_match;
~~~

**Solved result:** 0 - the letter case differs.

## Key takeaways

- Use a binary comparison only when byte-level, case-sensitive matching is the intended rule.
- Ordinary text comparisons depend on the column's collation.
- BINARY here is a cast operator; it is not the same idea as storing a file in a BINARY column.

| [Previous: Chapter 186 - Convert Numbers to Binary with BIN](./186-convert-numbers-to-binary-with-bin.md) | [Next: Chapter 188 - Choose Results with CASE](./188-choose-results-with-case.md) |
## References

- [BINARY operator](https://dev.mysql.com/doc/refman/8.4/en/cast-functions.html#operator_binary)

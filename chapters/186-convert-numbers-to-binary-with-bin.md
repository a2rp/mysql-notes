# Chapter 186 - Convert Numbers to Binary with BIN

| [All chapters](./) | [Next: Chapter 187 - Compare Text as Binary](./187-compare-text-as-binary.md) |

**Course section:** MySQL functions and session tools
**Prerequisites:** Basic SELECT queries and SQL values
**Core idea:** BIN() shows a non-negative integer in base 2 as a string. Binary uses only 0 and 1; each position represents a power of two.

## What BIN() does

BIN() shows a non-negative integer in base 2 as a string. Binary uses only 0 and 1; each position represents a power of two.

## Syntax

~~~sql
SELECT BIN(number);
~~~

## Worked examples

### Example 1

~~~sql
SELECT BIN(12) AS binary_value;
~~~

**Result:** 1100 - 8 + 4 = 12.

### Example 2

~~~sql
SELECT BIN(0) AS binary_value;
~~~

**Result:** 0 - zero remains zero.

### Example 3

~~~sql
SELECT BIN(1), BIN(7), BIN(16);
~~~

**Result:** 1, 111, and 10000.

### Example 4

~~~sql
SELECT BIN(255) AS eight_bit_pattern;
~~~

**Result:** 11111111 - the value is shown without padding.

## Practical guidance

- Use this function when its behavior matches the data rule you need.
- Test boundary values such as NULL, zero, empty text, or a value with different letter case where relevant.
- Keep the expression readable by giving its result a clear column alias.

## Common mistakes

- BIN() is useful for learning bit patterns and inspecting integer flags.
- The result is text, so do not treat it as a decimal number.
- A leading zero is not added automatically; use LPAD() only when a fixed-width display is specifically needed.

## Questions and answers

**Q: What does this expression return?**

~~~sql
SELECT BIN(12) AS binary_value;
~~~

**Answer:** 1100 - 8 + 4 = 12.

**Q: What should I remember when using it?**

**Answer:** BIN() is useful for learning bit patterns and inspecting integer flags.

## Exercises with solutions

### Exercise 1
Run this query and explain the result.

~~~sql
SELECT BIN(0) AS binary_value;
~~~

**Solution:** 0 - zero remains zero.

### Exercise 2
Try this edge case.

~~~sql
SELECT BIN(255) AS eight_bit_pattern;
~~~

**Solution:** 11111111 - the value is shown without padding.

### Exercise 3
State one limitation or safe-use rule for this function.

**Solution:** The result is text, so do not treat it as a decimal number.

## Coding challenge

Write a query that uses BIN() for a small, realistic task. Then inspect the result.

~~~sql
SELECT BIN(42) AS answer;
~~~

**Solved result:** 101010 - 32 + 8 + 2 = 42.

## Key takeaways

- BIN() is useful for learning bit patterns and inspecting integer flags.
- The result is text, so do not treat it as a decimal number.
- A leading zero is not added automatically; use LPAD() only when a fixed-width display is specifically needed.

| [All chapters](./) | [Next: Chapter 187 - Compare Text as Binary](./187-compare-text-as-binary.md) |
## References

- [BIN() function](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html#function_bin)

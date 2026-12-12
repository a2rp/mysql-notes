# Chapter 192 - Convert Number Bases with CONV

| [Previous: Chapter 191 - Identify a Database Connection with CONNECTION_ID](./191-identify-a-database-connection.md) | [Next: Chapter 193 - Convert Types and Character Sets with CONVERT](./193-convert-values-and-character-sets.md) |

**Course section:** MySQL functions and session tools
**Prerequisites:** Basic SELECT queries and SQL values
**Core idea:** CONV() converts an integer written in one base into a string written in another base. Bases range from 2 through 36.

## What CONV() does

CONV() converts an integer written in one base into a string written in another base. Bases range from 2 through 36.

## Syntax

~~~sql
SELECT CONV(number, from_base, to_base);
~~~

## Worked examples

### Example 1

~~~sql
SELECT CONV('1010', 2, 10) AS decimal_value;
~~~

**Result:** 10 - binary 1010 equals decimal 10.

### Example 2

~~~sql
SELECT CONV('255', 10, 16) AS hex_value;
~~~

**Result:** FF - decimal 255 in hexadecimal.

### Example 3

~~~sql
SELECT CONV('FF', 16, 10) AS decimal_value;
~~~

**Result:** 255 - hexadecimal FF equals decimal 255.

### Example 4

~~~sql
SELECT CONV('25', 10, 2) AS binary_value;
~~~

**Result:** 11001 - decimal 25 in binary.

## Practical guidance

- Run each query in a MySQL session and inspect the returned value.
- Use a clear alias so the result column explains its purpose.
- Try boundary cases relevant to the expression, including NULL and invalid input where safe.

## Common mistakes

- Use base values from 2 to 36 and provide digits valid for the source base.
- The result is a string, which preserves letters used by bases above 10.
- This is for integer-base conversion; it is not a general decimal-fraction converter.

## Questions and answers

**Q: What does the first worked query demonstrate?**

~~~sql
SELECT CONV('1010', 2, 10) AS decimal_value;
~~~

**Answer:** 10 - binary 1010 equals decimal 10.

**Q: What is one safe-use rule?**

**Answer:** Use base values from 2 to 36 and provide digits valid for the source base.

## Exercises with solutions

### Exercise 1
Predict this query's result, then run it.

~~~sql
SELECT CONV('255', 10, 16) AS hex_value;
~~~

**Solution:** FF - decimal 255 in hexadecimal.

### Exercise 2
Check the edge case shown here.

~~~sql
SELECT CONV('25', 10, 2) AS binary_value;
~~~

**Solution:** 11001 - decimal 25 in binary.

### Exercise 3
Name one case where another SQL feature may be a better fit.

**Solution:** The result is a string, which preserves letters used by bases above 10.

## Coding challenge

Use CONV() to solve a small real-world query task.

~~~sql
SELECT CONV('110110', 2, 10) AS result;
~~~

**Solved result:** 54 - 32 + 16 + 4 + 2 = 54.

## Key takeaways

- Use base values from 2 to 36 and provide digits valid for the source base.
- The result is a string, which preserves letters used by bases above 10.
- This is for integer-base conversion; it is not a general decimal-fraction converter.

| [Previous: Chapter 191 - Identify a Database Connection with CONNECTION_ID](./191-identify-a-database-connection.md) | [Next: Chapter 193 - Convert Types and Character Sets with CONVERT](./193-convert-values-and-character-sets.md) |
## References

- [CONV() function](https://dev.mysql.com/doc/refman/8.4/en/mathematical-functions.html#function_conv)

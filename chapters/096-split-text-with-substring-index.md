# Chapter 096 - Split Text with SUBSTRING_INDEX

| [Previous: Extract Text with SUBSTRING](./095-extract-text-with-substring.md) | [Next: Trim Text with TRIM](./097-trim-text-with-trim.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 095
**Core idea:** Split Text with SUBSTRING_INDEX with practical query examples and solved practice.

## The idea
SUBSTRING_INDEX(text, delimiter, count) returns text before count delimiter occurrences. A positive count starts at the left; a negative count starts at the right.

## Examples
~~~sql
SELECT SUBSTRING_INDEX('one.two.three', '.', 1); -- one
SELECT SUBSTRING_INDEX('one.two.three', '.', 2); -- one.two
SELECT SUBSTRING_INDEX('one.two.three', '.', -1); -- three
~~~
Extract text before or after an @ marker:
~~~sql
SELECT SUBSTRING_INDEX('reader@example.test', '@', 1) AS user_part,
       SUBSTRING_INDEX('reader@example.test', '@', -1) AS domain_part;
~~~
When the delimiter is absent, the original string is returned. This function is not a parser for quoted CSV fields.

## Questions with answers
1. What does count 1 return? Text before the first delimiter.
2. What does count -1 return? Text after the last delimiter.
3. Is it a full CSV parser? No.

## Exercises with solutions
1. Return the first folder.
~~~sql
SELECT SUBSTRING_INDEX('docs/sql/intro', '/', 1); -- docs
~~~
2. Return text after the last slash.
~~~sql
SELECT SUBSTRING_INDEX('docs/sql/intro', '/', -1); -- intro
~~~

## Coding challenge: split email-style values
~~~sql
SELECT email,
       SUBSTRING_INDEX(email, '@', 1) AS user_part,
       SUBSTRING_INDEX(email, '@', -1) AS domain_part
FROM customers
WHERE email IS NOT NULL AND LOCATE('@', email) > 0;
~~~

| [Previous: Extract Text with SUBSTRING](./095-extract-text-with-substring.md) | [Next: Trim Text with TRIM](./097-trim-text-with-trim.md) |
## References

- [SUBSTRING_INDEX() function](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html#function_substring_index)

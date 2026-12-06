# Chapter 096 - Split Text with SUBSTRING_INDEX

| [Previous: Extract Text with SUBSTRING](./095-extract-text-with-substring.md) | [Next: ## The idea
SUBSTRING_INDEX(text, delimiter, count) returns the part of text before count occurrences of a delimiter. A positive count starts from the left; a negative count starts from the right.

## Examples
~~~sql
SELECT SUBSTRING_INDEX('one.two.three', '.', 1); -- one
SELECT SUBSTRING_INDEX('one.two.three', '.', 2); -- one.two
SELECT SUBSTRING_INDEX('one.two.three', '.', -1); -- three
~~~

Get the domain-like portion after the final @:
~~~sql
SELECT SUBSTRING_INDEX('reader@example.test', '@', -1) AS host_part;
~~~

If the delimiter does not occur, the original string is returned.

## Questions with answers
1. What does count 1 return? Text before the first delimiter.
2. What does count -1 return? Text after the final delimiter.
3. Is this a general CSV parser? No; delimiters inside quoted fields require proper parsing.

## Exercises with solutions
1. Return the first folder in 'docs/sql/intro'.
~~~sql
SELECT SUBSTRING_INDEX('docs/sql/intro', '/', 1); -- docs
~~~
2. Return everything after the last slash.
~~~sql
SELECT SUBSTRING_INDEX('docs/sql/intro', '/', -1); -- intro
~~~

## Coding challenge: extract email parts
Show the portion before and after @ for each email.
~~~sql
SELECT email,
       SUBSTRING_INDEX(email, '@', 1) AS user_part,
       SUBSTRING_INDEX(email, '@', -1) AS domain_part
FROM customers
WHERE email IS NOT NULL
  AND LOCATE('@', email) > 0;
~~~
The WHERE checks exclude missing or malformed values before splitting.](./097-trim-text-with-trim.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 095
**Core idea:** Split Text with SUBSTRING_INDEX with practical query examples and solved practice.

undefined

| [Previous: Extract Text with SUBSTRING](./095-extract-text-with-substring.md) | [Next: ## The idea
SUBSTRING_INDEX(text, delimiter, count) returns the part of text before count occurrences of a delimiter. A positive count starts from the left; a negative count starts from the right.

## Examples
~~~sql
SELECT SUBSTRING_INDEX('one.two.three', '.', 1); -- one
SELECT SUBSTRING_INDEX('one.two.three', '.', 2); -- one.two
SELECT SUBSTRING_INDEX('one.two.three', '.', -1); -- three
~~~

Get the domain-like portion after the final @:
~~~sql
SELECT SUBSTRING_INDEX('reader@example.test', '@', -1) AS host_part;
~~~

If the delimiter does not occur, the original string is returned.

## Questions with answers
1. What does count 1 return? Text before the first delimiter.
2. What does count -1 return? Text after the final delimiter.
3. Is this a general CSV parser? No; delimiters inside quoted fields require proper parsing.

## Exercises with solutions
1. Return the first folder in 'docs/sql/intro'.
~~~sql
SELECT SUBSTRING_INDEX('docs/sql/intro', '/', 1); -- docs
~~~
2. Return everything after the last slash.
~~~sql
SELECT SUBSTRING_INDEX('docs/sql/intro', '/', -1); -- intro
~~~

## Coding challenge: extract email parts
Show the portion before and after @ for each email.
~~~sql
SELECT email,
       SUBSTRING_INDEX(email, '@', 1) AS user_part,
       SUBSTRING_INDEX(email, '@', -1) AS domain_part
FROM customers
WHERE email IS NOT NULL
  AND LOCATE('@', email) > 0;
~~~
The WHERE checks exclude missing or malformed values before splitting.](./097-trim-text-with-trim.md) |

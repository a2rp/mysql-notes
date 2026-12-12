# Chapter 088 - Reverse Text with REVERSE

| [Previous: Replace Text with REPLACE](./087-replace-text-with-replace.md) | [Next: Take Text from the Right with RIGHT](./089-take-text-from-the-right-with-right.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 087
**Core idea:** Reverse Text with REVERSE with practical query examples and solved practice.

## The idea
REVERSE(text) returns characters in reverse order. It is useful for text demonstrations and transformations, not for encryption or password protection.

## Examples
~~~sql
SELECT REVERSE('MySQL'); -- LQSyM
SELECT REVERSE('12345'); -- 54321
~~~
Inspect a column:
~~~sql
SELECT product_name, REVERSE(product_name) AS reversed_name
FROM products;
~~~
A SELECT expression does not change the stored product name.

## Questions with answers
1. What does REVERSE return? A string with the character order reversed.
2. Does it save a changed value? No.
3. Is reversal a safe way to store passwords? No.

## Exercises with solutions
1. Reverse 'drawer'.
~~~sql
SELECT REVERSE('drawer'); -- reward
~~~
2. Show reversed product names.
~~~sql
SELECT REVERSE(product_name) AS reversed_name
FROM products;
~~~

## Coding challenge: explore palindromes
~~~sql
SELECT word, REVERSE(word) AS reversed_word,
       word = REVERSE(word) AS is_palindrome
FROM word_list;
~~~
The final expression compares each word with its reverse.

| [Previous: Replace Text with REPLACE](./087-replace-text-with-replace.md) | [Next: Take Text from the Right with RIGHT](./089-take-text-from-the-right-with-right.md) |
## References

- [REVERSE() function](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html#function_reverse)

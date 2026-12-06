# Chapter 088 - Reverse Text with REVERSE

| [Previous: Replace Text with REPLACE](./087-replace-text-with-replace.md) | [Next: ## The idea
REVERSE(text) returns the characters in reverse order. It is usually useful for text manipulation and demonstrations, not for protecting or encrypting values.

## Examples
~~~sql
SELECT REVERSE('MySQL') AS reversed; -- LQSyM
SELECT REVERSE('12345') AS reversed; -- 54321
~~~

Inspect values:
~~~sql
SELECT product_name, REVERSE(product_name) AS reversed_name
FROM products;
~~~
The original column remains unchanged unless a data-changing statement stores a result.

## Questions with answers
1. What does REVERSE do? Returns text with character order reversed.
2. Does it change stored data? No, not by itself.
3. Is reversing a password a safe way to secure it? No; reversal is not encryption or password hashing.

## Exercises with solutions
1. Reverse 'drawer'.
~~~sql
SELECT REVERSE('drawer'); -- reward
~~~
2. Reverse each code for a display experiment.
~~~sql
SELECT item_code, REVERSE(item_code) AS reversed_code
FROM inventory_items;
~~~

## Coding challenge: palindrome exploration
Display each supplied word alongside its reverse. Compare separately if you want to test palindromes.
~~~sql
SELECT word,
       REVERSE(word) AS reversed_word,
       word = REVERSE(word) AS is_palindrome
FROM word_list;
~~~
The equality expression returns a Boolean-like result for each row.](./089-take-text-from-the-right-with-right.md) |
| --- | ---: |

**Course section:** MySQL string functions
**Prerequisites:** Chapter 087
**Core idea:** Reverse Text with REVERSE with practical query examples and solved practice.

undefined

| [Previous: Replace Text with REPLACE](./087-replace-text-with-replace.md) | [Next: ## The idea
REVERSE(text) returns the characters in reverse order. It is usually useful for text manipulation and demonstrations, not for protecting or encrypting values.

## Examples
~~~sql
SELECT REVERSE('MySQL') AS reversed; -- LQSyM
SELECT REVERSE('12345') AS reversed; -- 54321
~~~

Inspect values:
~~~sql
SELECT product_name, REVERSE(product_name) AS reversed_name
FROM products;
~~~
The original column remains unchanged unless a data-changing statement stores a result.

## Questions with answers
1. What does REVERSE do? Returns text with character order reversed.
2. Does it change stored data? No, not by itself.
3. Is reversing a password a safe way to secure it? No; reversal is not encryption or password hashing.

## Exercises with solutions
1. Reverse 'drawer'.
~~~sql
SELECT REVERSE('drawer'); -- reward
~~~
2. Reverse each code for a display experiment.
~~~sql
SELECT item_code, REVERSE(item_code) AS reversed_code
FROM inventory_items;
~~~

## Coding challenge: palindrome exploration
Display each supplied word alongside its reverse. Compare separately if you want to test palindromes.
~~~sql
SELECT word,
       REVERSE(word) AS reversed_word,
       word = REVERSE(word) AS is_palindrome
FROM word_list;
~~~
The equality expression returns a Boolean-like result for each row.](./089-take-text-from-the-right-with-right.md) |

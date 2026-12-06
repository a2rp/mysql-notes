| [Previous: Search Text with LIKE](023-search-text-with-like.md) | [Next: Choose Values with IN](025-choose-values-with-in.md) |
| --- | ---: |

# 024 - Use Wildcards to Match Text

**Course section:** Summaries and text search  
**Prerequisites:** Chapters 001 to 023, or familiarity with the products practice table.  
**Core idea:** LIKE wildcards describe character patterns, letting a query match text without knowing every character in advance.

## Use % for a variable-length sequence

~~~sql
SELECT product_name
FROM products
WHERE product_name LIKE 'Graph%';
~~~

The pattern can match Graph followed by no characters or by many characters.

~~~sql
SELECT product_name
FROM products
WHERE product_name LIKE '%Bottle%';
~~~

The percent signs allow text before and after the word.

## Use _ for a single character

~~~sql
SELECT product_name
FROM products
WHERE product_name LIKE 'Desk L_mp';
~~~

The underscore accepts exactly one character in that position, so this pattern can match Desk Lamp.

Several underscores each represent one character:

~~~sql
SELECT product_name
FROM products
WHERE product_name LIKE '____';
~~~

This pattern matches names of exactly four characters.

## Escape a wildcard when it is literal text

If a pattern needs to find an actual percent sign, choose an escape character:

~~~sql
SELECT label
FROM price_labels
WHERE label LIKE '10!%%' ESCAPE '!';
~~~

The first percent is escaped by ! and is treated as a literal percent character. The final percent remains a wildcard. This example matches text beginning with 10%.

## Solved review questions

### Question 1: How many characters can % match?

**Answer:** Zero or more characters.

### Question 2: How many characters can one underscore match?

**Answer:** Exactly one character.

### Question 3: In the ESCAPE example, which percent sign is literal?

**Answer:** The percent sign immediately after ! is literal. The final percent sign is still a wildcard.

## Solved exercises

### Exercise 1: Find names starting with Trail

~~~sql
SELECT product_name
FROM products
WHERE product_name LIKE 'Trail%';
~~~

### Exercise 2: Find names with exactly four characters

~~~sql
SELECT product_name
FROM products
WHERE product_name LIKE '____';
~~~

## Solved coding challenge

Find products whose names contain a four-letter word between two spaces.

~~~sql
SELECT product_name
FROM products
WHERE product_name LIKE '% ____ %';
~~~

The four underscores match exactly four characters, and the surrounding spaces require that word to be separated from other text.

| [Previous: Search Text with LIKE](023-search-text-with-like.md) | [Next: Choose Values with IN](025-choose-values-with-in.md) |
| --- | ---: |


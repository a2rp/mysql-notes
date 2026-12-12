# Chapter 225 - Store and Compare Text with Character Sets and Collations

| [Previous: Chapter 224 - Design Relational Schemas and Normalize Data](./224-design-relational-schemas-and-normalize-data.md) | [Next: Chapter 226 - Choose and Inspect MySQL Storage Engines](./226-choose-and-inspect-mysql-storage-engines.md) |

**Course section:** Database design and operations
**Prerequisites:** VARCHAR, text comparison, sorting, and basic table design
**Core idea:** A character set defines which characters can be stored. A collation defines how text is compared and sorted.

## Character set versus collation

These ideas are related but not interchangeable:

- A **character set** maps characters to encoded values. It affects which text can be represented and how it is stored or transferred.
- A **collation** gives comparison rules, such as case sensitivity, accent sensitivity, and sort order.

For example, two collations for the same character set can treat `A` and `a` as equal or different during a comparison.

## Prefer utf8mb4 for Unicode text

`utf8mb4` supports the full range of Unicode characters, including characters that require four bytes. Older MySQL configurations may use other character sets with narrower coverage. New projects commonly choose `utf8mb4` explicitly or use a server default that is already suitable.

Check the current server's supported character sets and collations instead of assuming names are identical across versions:

~~~sql
SHOW CHARACTER SET;
SHOW COLLATION WHERE Charset = 'utf8mb4';
~~~

## Set defaults at database or table creation

~~~sql
CREATE DATABASE language_practice
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_0900_ai_ci;

CREATE TABLE greetings (
  greeting_id INT PRIMARY KEY,
  message VARCHAR(120) NOT NULL
) CHARACTER SET utf8mb4
  COLLATE utf8mb4_0900_ai_ci;
~~~

The exact collation available depends on the MySQL version. `utf8mb4_0900_ai_ci` is available in modern MySQL 8.0 releases; for a different server, select an available utf8mb4 collation that matches the application's comparison needs.

Set a column's collation separately when it needs different comparison rules:

~~~sql
CREATE TABLE usernames (
  username VARCHAR(60)
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_0900_as_cs
    PRIMARY KEY
);
~~~

Here the collation is accent-sensitive (`as`) and case-sensitive (`cs`), so `Sam` and `sam` can be treated as distinct values by the unique key.

## Inspect the active settings

~~~sql
SELECT
  @@character_set_server AS server_charset,
  @@collation_server AS server_collation,
  @@character_set_database AS database_charset,
  @@collation_database AS database_collation,
  @@character_set_connection AS connection_charset,
  @@collation_connection AS connection_collation;

SHOW CREATE TABLE greetings;
SHOW FULL COLUMNS FROM greetings;
~~~

MySQL has defaults at server, database, table, column, and connection levels. A column may inherit from its table, and a table may inherit from its database. Inspect the actual column when troubleshooting.

## See comparison behavior

~~~sql
SELECT
  'Mango' = 'mango' AS equal_under_default,
  'Mango' COLLATE utf8mb4_0900_as_cs = 'mango' AS equal_case_sensitive;
~~~

The result depends on the chosen collation. A collation name must be valid for the expression's character set. Check the server's available collations if a chosen name is rejected.

Use a collation in a specific query when the comparison rule should differ for that operation:

~~~sql
SELECT username
FROM usernames
WHERE username COLLATE utf8mb4_0900_ai_ci = 'sam';
~~~

This query requests an accent-insensitive, case-insensitive comparison for this expression. It does not change the stored column definition.

## Sort text with a chosen rule

~~~sql
SELECT city_name
FROM cities
ORDER BY city_name COLLATE utf8mb4_0900_ai_ci;
~~~

Collation affects ORDER BY and many comparisons. The order can be linguistic rather than a simple byte-by-byte order.

## Convert an existing table carefully

To convert a table's text columns to a new character set and collation:

~~~sql
ALTER TABLE greetings
CONVERT TO CHARACTER SET utf8mb4
COLLATE utf8mb4_0900_ai_ci;
~~~

Before converting real data, inspect the current character set, take a backup, test in a copy, and check for duplicate values that could become equal under the new collation. A conversion can change how values compare and a unique index can reject newly conflicting values.

Changing only a default affects future columns; converting existing columns requires an explicit conversion operation. Do not use a simple `MODIFY` with a new character set without understanding how MySQL interprets the existing bytes, because misinterpreted data can become corrupted.

## Connection encoding matters too

Even correctly configured columns can display garbled text if the client and server disagree about the connection encoding. Modern drivers should negotiate an appropriate character set, commonly `utf8mb4`. Check the connection settings when text is damaged on input or output.

~~~sql
SHOW VARIABLES LIKE 'character_set%';
SHOW VARIABLES LIKE 'collation%';
~~~

`SET NAMES utf8mb4` changes connection character-set variables for the current session, but application drivers should normally be configured directly so every connection uses the intended encoding.

## Worked example: case-insensitive email lookup

For email addresses, decide whether the application's equality rule should ignore case. A query can request a comparison collation:

~~~sql
SELECT account_id, email
FROM accounts
WHERE email COLLATE utf8mb4_0900_ai_ci = 'MIRA@example.test';
~~~

For repeated lookups, choose a column collation that matches the application's rule and index the column appropriately. Avoid applying an arbitrary conversion to every row without considering index use.

## Quick questions with answers

1. **What does a character set define?**
   The characters that can be represented and their encoding.

2. **What does a collation define?**
   Rules for comparing and sorting character data.

3. **Why is utf8mb4 a common choice?**
   It supports the full Unicode range, including four-byte characters.

4. **Does changing a database default convert existing columns?**
   No. Existing columns need an explicit conversion if they should change.

5. **Why test a collation conversion before applying it?**
   Comparison behavior can change and values that were distinct can collide under a unique index.

## Exercises with solutions

### Exercise 1: inspect a table's text settings

Write statements to inspect the table definition and per-column collations for `customers`.

**Solution:**

~~~sql
SHOW CREATE TABLE customers;
SHOW FULL COLUMNS FROM customers;
~~~

### Exercise 2: create a Unicode notes column

Create a table with an integer key and a required utf8mb4 notes column.

**Solution:**

~~~sql
CREATE TABLE learner_notes (
  note_id INT PRIMARY KEY,
  note_text VARCHAR(500) CHARACTER SET utf8mb4 NOT NULL
);
~~~

### Exercise 3: explain a changed sort

Why might names appear in a different order after changing a column's collation?

**Solution:** Collations define text sorting rules; a new collation can order case variants, accents, and language-specific characters differently.

## Coding challenge: plan a multilingual directory

Design a `people` table with a unique ID, a person's display name capable of storing Unicode, and a case-insensitive search rule for names. Show how to inspect the table settings.

**Solved solution:**

~~~sql
CREATE TABLE people (
  person_id INT PRIMARY KEY,
  display_name VARCHAR(120) CHARACTER SET utf8mb4
    COLLATE utf8mb4_0900_ai_ci NOT NULL
);

SHOW CREATE TABLE people;
SHOW FULL COLUMNS FROM people;

SELECT person_id, display_name
FROM people
WHERE display_name = 'isha';
~~~

On a server without that exact collation, choose an available utf8mb4 collation with the desired case and accent behavior.

## Key takeaways

- Character sets encode text; collations compare and sort it.
- Use utf8mb4 for broad Unicode support.
- Defaults can be set at several levels, so inspect the column and connection settings when debugging.
- Test collation or charset changes on a copy before converting important data.

| [Previous: Chapter 224 - Design Relational Schemas and Normalize Data](./224-design-relational-schemas-and-normalize-data.md) | [Next: Chapter 226 - Choose and Inspect MySQL Storage Engines](./226-choose-and-inspect-mysql-storage-engines.md) |
## References

- [Character sets and collations](https://dev.mysql.com/doc/refman/8.4/en/charset.html)

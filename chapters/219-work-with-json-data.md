# Chapter 219 - Work with JSON Data

| [Previous: Chapter 218 - Automate Data Actions with Triggers](./218-automate-data-actions-with-triggers.md) | [Next: Chapter 220 - Read Query Plans with EXPLAIN](./220-read-query-plans-with-explain.md) |

**Course section:** Advanced SQL topics
**Prerequisites:** SELECT, INSERT, UPDATE, and MySQL data types
**Core idea:** MySQL's JSON type stores valid JSON documents and provides functions to read and change values inside them.

## When JSON is useful

JSON represents structured values such as objects, arrays, strings, numbers, booleans, and `null`. A relational table should still hold data that needs strong relationships, frequent filtering, or clear constraints. JSON can be useful for optional attributes that vary between records.

Example JSON object:

~~~json
{
  "name": "Mira",
  "active": true,
  "skills": ["SQL", "reports"],
  "profile": { "city": "Pune" }
}
~~~

## Create rows with JSON columns

~~~sql
CREATE TABLE learner_profiles (
  learner_id INT PRIMARY KEY,
  display_name VARCHAR(80) NOT NULL,
  details JSON NOT NULL
);

INSERT INTO learner_profiles (learner_id, display_name, details)
VALUES
  (1, 'Mira', '{"city":"Pune","active":true,"level":2}'),
  (2, 'Ravi', '{"city":"Jaipur","active":false,"level":1}');
~~~

MySQL checks that a value stored in a JSON column is valid JSON. Invalid JSON text is rejected.

## Build JSON with functions

Use JSON_OBJECT and JSON_ARRAY to construct documents without manually assembling JSON strings.

~~~sql
SELECT JSON_OBJECT(
  'name', 'Mira',
  'active', TRUE,
  'skills', JSON_ARRAY('SQL', 'reports')
) AS learner;
~~~

Example result:

~~~json
{"name": "Mira", "active": true, "skills": ["SQL", "reports"]}
~~~

Construct an object from table columns:

~~~sql
SELECT JSON_OBJECT('id', learner_id, 'name', display_name) AS summary
FROM learner_profiles;
~~~

## Read values using JSON paths

A JSON path begins with `$`, which refers to the document root. Use dot notation for object properties and square brackets for array positions. Array positions start at zero.

~~~sql
SELECT
  learner_id,
  JSON_EXTRACT(details, '$.city') AS city,
  JSON_EXTRACT(details, '$.skills[0]') AS first_skill
FROM learner_profiles;
~~~

The `->` shorthand extracts a path:

~~~sql
SELECT details->'$.city' AS city_json
FROM learner_profiles;
~~~

The `->>` shorthand extracts a scalar as unquoted text, which is convenient for display and comparisons:

~~~sql
SELECT
  details->>'$.city' AS city,
  details->>'$.level' AS level_text
FROM learner_profiles;
~~~

JSON_EXTRACT can return a JSON value, so strings may appear with JSON quotes. `->>` returns an unquoted scalar string. A missing path generally produces SQL NULL.

## Filter using a JSON property

~~~sql
SELECT learner_id, display_name
FROM learner_profiles
WHERE details->>'$.city' = 'Pune';

SELECT learner_id, display_name
FROM learner_profiles
WHERE CAST(details->>'$.level' AS UNSIGNED) >= 2;
~~~

If a JSON property is queried often, consider extracting it into a generated column and indexing that column. Avoid treating every JSON document like an unstructured text blob.

## Check document contents

JSON_CONTAINS checks whether a candidate value appears at a path. JSON_CONTAINS_PATH checks whether a path exists.

~~~sql
SELECT learner_id
FROM learner_profiles
WHERE JSON_CONTAINS(details, 'true', '$.active');

SELECT learner_id
FROM learner_profiles
WHERE JSON_CONTAINS_PATH(details, 'one', '$.city');
~~~

To check an array for one exact JSON string:

~~~sql
SELECT JSON_CONTAINS(
  '{"skills":["SQL","reports"]}',
  '"SQL"',
  '$.skills'
) AS has_sql;
~~~

The candidate string is itself JSON, so its double quotes are part of the JSON value.

## Add or replace a value

JSON_SET adds a missing path or replaces an existing value. JSON_INSERT adds only when the path is missing. JSON_REPLACE changes only when the path already exists.

~~~sql
SELECT JSON_SET(details, '$.city', 'Bengaluru') AS changed_details
FROM learner_profiles
WHERE learner_id = 1;

SELECT JSON_INSERT(details, '$.timezone', 'Asia/Kolkata')
FROM learner_profiles
WHERE learner_id = 1;

SELECT JSON_REPLACE(details, '$.level', 3)
FROM learner_profiles
WHERE learner_id = 1;
~~~

Persist an update by assigning the expression:

~~~sql
UPDATE learner_profiles
SET details = JSON_SET(details, '$.city', 'Bengaluru')
WHERE learner_id = 1;
~~~

JSON values such as booleans and numbers should be passed as JSON values, not as strings like `'true'` or `'3'`, when their type matters.

## Remove and merge values

~~~sql
SELECT JSON_REMOVE(details, '$.active') AS public_details
FROM learner_profiles;

SELECT JSON_MERGE_PATCH(
  '{"name":"Mira","level":2}',
  '{"level":3,"active":true}'
) AS merged_document;
~~~

JSON_REMOVE returns a changed document; use it in an UPDATE if you intend to store the change.

## Turn JSON array items into rows

JSON_TABLE converts elements of a JSON array into relational rows. This is useful when querying a JSON array as a temporary row source.

~~~sql
SELECT skill
FROM JSON_TABLE(
  '["SQL","reports","testing"]',
  '$[*]' COLUMNS (
    skill VARCHAR(40) PATH '$'
  )
) AS skills;
~~~

## Worked example: product options

Store options that are optional and vary by product:

~~~sql
CREATE TABLE catalog_items (
  item_id INT PRIMARY KEY,
  item_name VARCHAR(80) NOT NULL,
  options JSON NOT NULL
);

INSERT INTO catalog_items
VALUES (10, 'Travel Mug', '{"color":"blue","capacity_ml":350,"featured":true}');

SELECT
  item_name,
  options->>'$.color' AS color,
  CAST(options->>'$.capacity_ml' AS UNSIGNED) AS capacity_ml
FROM catalog_items
WHERE item_id = 10;

UPDATE catalog_items
SET options = JSON_SET(options, '$.featured', false)
WHERE item_id = 10;
~~~

## Common mistakes

- JSON paths use `$` for the root and zero-based array indexes.
- JSON string candidates need JSON quotes; SQL string quotes alone do not make a JSON string.
- A path that does not exist is different from a path that exists with JSON `null`.
- `->>` extracts text. Cast it when numeric comparison or arithmetic is needed.
- JSON functions return a new document; use UPDATE to persist a change.
- Frequently queried relationships and fixed fields often belong in ordinary columns with constraints.

## Quick questions with answers

1. **What does `$` mean in a JSON path?**
   It refers to the root of the JSON document.

2. **How do `->` and `->>` differ?**
   `->` returns a JSON value; `->>` returns an unquoted scalar as text.

3. **Which function adds or replaces a path?**
   JSON_SET.

4. **How can you test whether a path exists?**
   Use JSON_CONTAINS_PATH.

5. **Why cast an extracted number?**
   `->>` returns text, so casting makes numeric comparisons explicit.

## Exercises with solutions

### Exercise 1: read a nested city

Given `profile JSON` containing `{"contact":{"city":"Pune"}}`, return the city as plain text.

**Solution:**

~~~sql
SELECT profile->>'$.contact.city' AS city
FROM members;
~~~

### Exercise 2: add a preference

Add `"theme":"dark"` to the JSON column `settings` for user 7.

**Solution:**

~~~sql
UPDATE users
SET settings = JSON_SET(settings, '$.theme', 'dark')
WHERE user_id = 7;
~~~

### Exercise 3: check for a key

Return records whose JSON `settings` document contains a `notifications` path.

**Solution:**

~~~sql
SELECT user_id
FROM users
WHERE JSON_CONTAINS_PATH(settings, 'one', '$.notifications');
~~~

## Coding challenge: searchable reading list

Create a table for books with a JSON metadata object containing a genre and a numeric rating. Insert two rows, find books rated at least 4, and update one genre.

**Solved solution:**

~~~sql
CREATE TABLE reading_list (
  book_id INT PRIMARY KEY,
  title VARCHAR(120) NOT NULL,
  metadata JSON NOT NULL
);

INSERT INTO reading_list VALUES
  (1, 'Small SQL Guide', '{"genre":"technology","rating":4.5}'),
  (2, 'River Stories', '{"genre":"fiction","rating":3.8}');

SELECT book_id, title, metadata->>'$.genre' AS genre
FROM reading_list
WHERE CAST(metadata->>'$.rating' AS DECIMAL(3,1)) >= 4.0;

UPDATE reading_list
SET metadata = JSON_SET(metadata, '$.genre', 'learning')
WHERE book_id = 1;
~~~

## Key takeaways

- Use the JSON type for valid structured documents, especially optional or varying attributes.
- Use JSON paths and extraction functions to read properties and array items.
- Use JSON_SET, JSON_INSERT, JSON_REPLACE, and JSON_REMOVE to transform documents.
- Keep core relational data in normal columns when it needs constraints, joins, or frequent indexing.

| [Previous: Chapter 218 - Automate Data Actions with Triggers](./218-automate-data-actions-with-triggers.md) | [Next: Chapter 220 - Read Query Plans with EXPLAIN](./220-read-query-plans-with-explain.md) |
## References

- [JSON functions](https://dev.mysql.com/doc/refman/8.4/en/json.html)

# Chapter 231 - Import and Export CSV Data

| [Previous: Chapter 230 - Schedule Recurring Tasks with Events](./230-schedule-recurring-tasks-with-events.md) | [Next: Chapter 232 - Build Stored Programs with Parameters and Handlers](./232-build-stored-programs-with-parameters-and-handlers.md) |

**Course section:** Database design and operations
**Prerequisites:** Tables, data types, file paths, and basic command-line use
**Core idea:** `LOAD DATA` imports delimited files into a table. `SELECT ... INTO OUTFILE` writes query results to a file on the database server.

## Prepare a table and CSV file

Create a practice table with columns that match the file:

~~~sql
CREATE TABLE import_members (
  member_id INT AUTO_INCREMENT PRIMARY KEY,
  member_name VARCHAR(100) NOT NULL,
  email VARCHAR(254) NOT NULL UNIQUE,
  joined_on DATE
);
~~~

Example `members.csv` content:

~~~csv
member_name,email,joined_on
Isha,isha@example.test,2026-11-05
Ravi,ravi@example.test,2026-11-06
~~~

Keep a copy of the original file. Inspect its encoding, delimiters, header row, date format, and whether text fields can contain commas or quotes before importing.

## Import a client-side file with LOCAL

`LOCAL` means the MySQL client reads a file from the computer running the client and sends its contents to the server. Both client and server configuration must allow local loading.

~~~sql
LOAD DATA LOCAL INFILE 'C:/data/members.csv'
INTO TABLE import_members
CHARACTER SET utf8mb4
FIELDS TERMINATED BY ','
OPTIONALLY ENCLOSED BY '"'
LINES TERMINATED BY '\r\n'
IGNORE 1 LINES
(member_name, email, joined_on);
~~~

On a Unix-like system, a CSV commonly uses `\n` line endings; Windows CSV files commonly use `\r\n`. Match the actual file. If `LOCAL` is disabled, do not enable it casually; use a permitted import route and understand the security settings.

## Map file fields to columns

The file may contain fields in a different order, or the table may have an auto-generated ID. Use user variables and SET to transform fields during import.

~~~sql
LOAD DATA LOCAL INFILE 'C:/data/members.csv'
INTO TABLE import_members
CHARACTER SET utf8mb4
FIELDS TERMINATED BY ','
OPTIONALLY ENCLOSED BY '"'
LINES TERMINATED BY '\r\n'
IGNORE 1 LINES
(@full_name, @email_address, @join_date)
SET member_name = TRIM(@full_name),
    email = LOWER(TRIM(@email_address)),
    joined_on = STR_TO_DATE(@join_date, '%Y-%m-%d');
~~~

The `member_id` column is omitted so AUTO_INCREMENT can assign it. Test transformations on a small sample first.

## Server-side file loading

Without LOCAL, the server reads the input file from the database server's filesystem. The account needs the FILE privilege, and the file path is controlled by the server's `secure_file_priv` setting.

~~~sql
SHOW VARIABLES LIKE 'secure_file_priv';
~~~

Example server-side load, where the file must be placed in the configured allowed directory:

~~~sql
LOAD DATA INFILE '/var/lib/mysql-files/members.csv'
INTO TABLE import_members
FIELDS TERMINATED BY ','
OPTIONALLY ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 LINES
(member_name, email, joined_on);
~~~

This file path belongs to the server host, not necessarily the computer where you opened the SQL client.

## Export query results to a server file

`SELECT ... INTO OUTFILE` writes a new file on the database server. It does not overwrite an existing file, and the path is restricted by `secure_file_priv` when configured.

~~~sql
SELECT member_name, email, joined_on
FROM import_members
ORDER BY member_id
INTO OUTFILE '/var/lib/mysql-files/members_export.csv'
CHARACTER SET utf8mb4
FIELDS TERMINATED BY ','
OPTIONALLY ENCLOSED BY '"'
LINES TERMINATED BY '\n';
~~~

The account needs the FILE privilege for server-side file operations. Choose an allowed path, avoid exporting private information unnecessarily, and protect the generated file.

## Export to the client computer

To write query output on the computer running the MySQL client, use client-side redirection instead of `INTO OUTFILE`. For example, from a terminal:

~~~text
mysql --user=report_reader -p --batch --raw training_db -e "SELECT member_name, email FROM import_members ORDER BY member_id" > C:\data\members.tsv
~~~

This command creates tab-separated output rather than fully quoted CSV. For a true CSV file with correct quoting of commas, quotes, and newlines, use an export tool or application that implements CSV escaping.

## Validate before and after loading

For an important import, first load into a staging table. Inspect the input and row counts before copying valid rows into the target table.

~~~sql
SELECT COUNT(*) AS imported_rows FROM import_members;
SELECT * FROM import_members ORDER BY member_id LIMIT 10;
SELECT email, COUNT(*) AS copies
FROM import_members
GROUP BY email
HAVING COUNT(*) > 1;
~~~

Check for invalid dates, blanks, duplicate keys, unexpected NULL values, and encoding damage. Keep rejected rows in a separate review file or staging table rather than silently discarding them.

## CSV and import safety

- Never import untrusted data directly into a production table without validation.
- Test delimiter, enclosure, escape, line-ending, and character-set options with a small file.
- Be aware that `LOCAL` transfers data from the client to the server and has security implications; both sides must allow it.
- Server-side imports and exports are limited by privileges and server filesystem settings.
- Avoid granting FILE privilege broadly; it enables server-side file access through relevant SQL statements.
- Use a staging table to validate types, duplicates, and required values.
- Back up important destination data before a large import.
- CSV is a convention, and different tools may use different quoting or escaping rules.

## Worked example: stage and validate contacts

~~~sql
CREATE TABLE contacts_stage (
  raw_name VARCHAR(200),
  raw_email VARCHAR(300),
  raw_joined_on VARCHAR(40)
);

LOAD DATA LOCAL INFILE 'C:/data/contacts.csv'
INTO TABLE contacts_stage
CHARACTER SET utf8mb4
FIELDS TERMINATED BY ','
OPTIONALLY ENCLOSED BY '"'
LINES TERMINATED BY '\r\n'
IGNORE 1 LINES;

SELECT raw_name, raw_email, raw_joined_on
FROM contacts_stage
WHERE raw_email IS NULL OR TRIM(raw_email) = '';
~~~

Only after reviewing the staging rows should valid values be inserted into the application table.

## Quick questions with answers

1. **What does LOCAL change for LOAD DATA?**
   The client reads a file from its own host and sends the contents to the server.

2. **Where does INTO OUTFILE write its file?**
   On the database server host, subject to server filesystem permissions and `secure_file_priv`.

3. **Why use a staging table?**
   It lets you inspect, clean, and validate file values before changing important application data.

4. **Why should CSV escaping be tested?**
   Fields can contain commas, quotes, or line breaks, and tools differ in how they encode them.

5. **Does client output redirection create a server-side file?**
   No. The terminal redirects output to a file on the client computer.

## Exercises with solutions

### Exercise 1: import a headered tab-separated file

Load `C:/data/lessons.tsv` into `lesson_stage`, skipping its header and using tabs between fields.

**Solution:**

~~~sql
LOAD DATA LOCAL INFILE 'C:/data/lessons.tsv'
INTO TABLE lesson_stage
FIELDS TERMINATED BY '\t'
LINES TERMINATED BY '\r\n'
IGNORE 1 LINES;
~~~

### Exercise 2: inspect the server import directory

Write the query that checks the configured server file directory.

**Solution:**

~~~sql
SHOW VARIABLES LIKE 'secure_file_priv';
~~~

### Exercise 3: export selected columns

Write a server-side export of member names and emails to an allowed path, ordered by ID.

**Solution:**

~~~sql
SELECT member_name, email
FROM import_members
ORDER BY member_id
INTO OUTFILE '/var/lib/mysql-files/member_emails.csv'
FIELDS TERMINATED BY ','
OPTIONALLY ENCLOSED BY '"'
LINES TERMINATED BY '\n';
~~~

## Coding challenge: safe contact import

Create a staging table, import a CSV with a header, normalize email whitespace/case, then insert valid rows into a target table while skipping blank emails. Show a query to inspect rejected rows.

**Solved solution:**

~~~sql
CREATE TABLE contacts_stage (
  raw_name VARCHAR(200),
  raw_email VARCHAR(300)
);

CREATE TABLE contacts (
  contact_id INT AUTO_INCREMENT PRIMARY KEY,
  full_name VARCHAR(120) NOT NULL,
  email VARCHAR(254) NOT NULL UNIQUE
);

LOAD DATA LOCAL INFILE 'C:/data/contacts.csv'
INTO TABLE contacts_stage
CHARACTER SET utf8mb4
FIELDS TERMINATED BY ','
OPTIONALLY ENCLOSED BY '"'
LINES TERMINATED BY '\r\n'
IGNORE 1 LINES;

INSERT INTO contacts (full_name, email)
SELECT TRIM(raw_name), LOWER(TRIM(raw_email))
FROM contacts_stage
WHERE raw_email IS NOT NULL
  AND TRIM(raw_email) <> '';

SELECT *
FROM contacts_stage
WHERE raw_email IS NULL OR TRIM(raw_email) = '';
~~~

For a real import, also handle duplicate emails and malformed rows explicitly before running the final INSERT.

## Key takeaways

- LOAD DATA imports delimited files; SELECT INTO OUTFILE exports query results to the server.
- LOCAL uses the client machine; non-LOCAL file operations use the server machine.
- `secure_file_priv`, FILE privilege, and client/server configuration control file access.
- Validate encoding, delimiters, escaping, line endings, and data quality using a staging table.

| [Previous: Chapter 230 - Schedule Recurring Tasks with Events](./230-schedule-recurring-tasks-with-events.md) | [Next: Chapter 232 - Build Stored Programs with Parameters and Handlers](./232-build-stored-programs-with-parameters-and-handlers.md) |
## References

- [LOAD DATA statement](https://dev.mysql.com/doc/refman/8.4/en/load-data.html)

# Chapter 063 - Understand SQL Injection

| [Previous: Create Reusable Views](./062-create-reusable-views.md) | [Next: Use Prepared Statements](./064-use-prepared-statements.md) |
| --- | ---: |

**Course section:** Databases, tables, and integrity
**Prerequisites:** Chapter 062
**Core idea:** Understand SQL Injection with clear rules, examples, and practical SQL.

## The idea

SQL injection happens when untrusted text is combined into SQL as if it were part of the command. An attacker may change the meaning of a query, read data they should not access, or modify records.

## An unsafe pattern

Suppose an application builds SQL like this:

~~~text
"SELECT * FROM users WHERE email = '" + userInput + "'"
~~~

If userInput contains SQL syntax, the final command can become different from the programmer's intention. The core mistake is treating data as executable SQL text.

## Safer query design

Use prepared statements with bound values so the database treats supplied text as data:

~~~sql
SET @lookup = 'SELECT user_id, email FROM users WHERE email = ?';
PREPARE user_lookup FROM @lookup;
SET @email = 'reader@example.test';
EXECUTE user_lookup USING @email;
DEALLOCATE PREPARE user_lookup;
~~~

Do not try to solve injection by manually removing quote characters or by checking only whether input looks harmless.

## Additional defenses

- Give application accounts only the privileges they need.
- Validate values for the application's expected format and range.
- Use placeholders for values; table and column identifiers generally cannot be supplied as ordinary value parameters. Choose identifiers from a fixed allowlist.
- Avoid showing raw database errors to end users.
- Keep database credentials out of source code and public logs.

## Questions with answers

1. What causes SQL injection? Building SQL by mixing untrusted input into command text.
2. Why are prepared statements safer? They separate the SQL structure from parameter values.
3. Can a placeholder stand for a table name? Usually no; use a fixed allowlist for identifiers.

## Exercises with solutions

1. Identify the unsafe part: an application concatenates a submitted email directly into a WHERE clause.

**Solution:** User-controlled text is being inserted into SQL syntax. Replace it with a parameter placeholder and bind the email as a value.

2. Name two additional safeguards besides parameter binding.

**Solution:** Use least-privilege database accounts and validate input against expected types and ranges.

## Coding challenge: secure account lookup plan

Write a prepared lookup for a user email, then clean up the statement.

~~~sql
SET @query_text =
  'SELECT user_id, display_name FROM users WHERE email = ?';
PREPARE account_lookup FROM @query_text;
SET @email_value = 'member@example.test';
EXECUTE account_lookup USING @email_value;
DEALLOCATE PREPARE account_lookup;
~~~

The email is passed separately from SQL structure, preventing it from becoming executable syntax.

| [Previous: Create Reusable Views](./062-create-reusable-views.md) | [Next: Use Prepared Statements](./064-use-prepared-statements.md) |
## References

- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)

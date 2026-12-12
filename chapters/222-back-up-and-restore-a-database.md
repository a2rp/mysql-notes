# Chapter 222 - Back Up and Restore a Database

| [Previous: Chapter 221 - Manage MySQL Users, Roles, and Permissions](./221-manage-mysql-users-roles-and-permissions.md) | [Next: Chapter 223 - Create Reusable Stored Functions](./223-create-reusable-stored-functions.md) |

**Course section:** Advanced SQL topics
**Prerequisites:** Databases, tables, command-line basics, and database users
**Core idea:** A backup is useful only when it can be restored and checked. A logical dump stores SQL statements that can recreate database objects and data.

## What is a logical backup?

A logical backup exports database definitions and rows into a file containing SQL statements. It is portable and convenient for practice, transfer, and smaller databases. A physical backup copies database files and follows a different process.

This chapter practices a logical backup with `mysqldump` and a restore with the `mysql` client. Use a test database and a destination you control. A restore can replace or add data, so never test against an important database.

## Prepare a backup location

On Windows, create a folder for local backups before running a dump. Keep backups outside the database's data directory and outside public source repositories.

Example folder:

~~~text
D:\db-backups
~~~

Do not put database credentials in the command itself or commit dump files containing private information. The `-p` option prompts for a password.

## Export one database

From a command prompt or terminal where MySQL client tools are available:

~~~text
mysqldump --user=backup_user -p --single-transaction --routines --events --triggers training_db > D:\db-backups\training_db.sql
~~~

The options mean:

- `--user=backup_user` selects the account used for export.
- `-p` prompts for its password.
- `--single-transaction` requests a consistent snapshot for transactional tables such as InnoDB, without locking all tables for the full dump.
- `--routines`, `--events`, and `--triggers` include stored programs, scheduled events, and triggers.
- `training_db` is the database to export.
- `>` writes command output to a file in the current shell.

Non-transactional tables and concurrent schema changes require extra planning; `--single-transaction` alone does not make every possible database backup consistent.

## Export selected tables or all databases

Export only the named tables:

~~~text
mysqldump --user=backup_user -p training_db customers orders > D:\db-backups\customer_orders.sql
~~~

Export multiple databases:

~~~text
mysqldump --user=backup_user -p --databases training_db archive_db > D:\db-backups\selected_databases.sql
~~~

For a complete server backup, use an account and options suitable for your server policy. A full backup may contain system information and sensitive data; protect and limit access to the output file.

## Create a destination database

For a practice restore, use a separate database so the original data remains untouched:

~~~text
mysql --user=restore_user -p -e "CREATE DATABASE training_db_restore"
~~~

For a dump created with `--databases`, the dump contains database creation and selection statements. Review the dump contents before importing if you are unsure which database names it will affect.

## Restore a dump into a practice database

In Command Prompt, the input redirection form is:

~~~text
mysql --user=restore_user -p training_db_restore < D:\db-backups\training_db.sql
~~~

This form works when the dump contains table definitions and rows but does not select a database itself. If the dump contains a `CREATE DATABASE` and `USE` statement, import it without an extra database name:

~~~text
mysql --user=restore_user -p < D:\db-backups\selected_databases.sql
~~~

For PowerShell, input redirection behavior depends on the PowerShell version and native command handling. If `<` is not accepted by the shell, run the command from Command Prompt (`cmd.exe`) or use the MySQL client's `source` command:

~~~text
mysql --user=restore_user -p
~~~

Then, in the MySQL client:

~~~sql
CREATE DATABASE training_db_restore;
USE training_db_restore;
SOURCE D:/db-backups/training_db.sql;
~~~

The `SOURCE` path uses forward slashes here; adjust the path to where your file is stored.

## Verify that a restore worked

Do not stop when the import command finishes. Check that the expected schema and rows exist:

~~~sql
SHOW TABLES FROM training_db_restore;

SELECT COUNT(*) AS customer_count
FROM training_db_restore.customers;

SELECT *
FROM training_db_restore.customers
ORDER BY customer_id
LIMIT 5;
~~~

Also check important views, triggers, routines, and events when the application uses them. A restore test is the practical proof that the backup process can recover the database.

## Make backups useful

- Schedule backups at a frequency that matches how much recent data you can afford to lose.
- Keep more than one copy and protect copies from accidental deletion or unauthorized access.
- Store a copy separately from the computer or server being backed up.
- Encrypt backups when they contain sensitive information and protect encryption keys separately.
- Record the date, source database, server version, and backup options.
- Test restores periodically in an isolated environment.
- Keep retention rules so old backups do not fill storage indefinitely.
- For point-in-time recovery, understand binary logs and a suitable recovery procedure; a single SQL dump only captures a point in time.

## Worked example: backup and test restore

Assume a practice database named `library_demo` and a local folder `D:\db-backups`.

~~~text
mysqldump --user=backup_user -p --single-transaction --routines --events --triggers library_demo > D:\db-backups\library_demo.sql
mysql --user=restore_user -p -e "CREATE DATABASE library_demo_test"
mysql --user=restore_user -p library_demo_test < D:\db-backups\library_demo.sql
~~~

Then verify the new copy:

~~~sql
SHOW TABLES FROM library_demo_test;
SELECT COUNT(*) FROM library_demo_test.books;
~~~

The original `library_demo` database is not the restore target, so the test does not overwrite it.

## Common mistakes

- Writing a backup into a public repository or a folder that is not protected.
- Putting a real password directly in a command or script.
- Assuming a successful export guarantees the restore will work.
- Restoring over the original database during a first test.
- Forgetting routines, events, or triggers when the application needs them.
- Assuming a logical dump alone supports point-in-time recovery.
- Deleting old backups without checking retention and recovery requirements.

## Quick questions with answers

1. **What is a logical dump?**
   A file of statements and data that can recreate database objects and rows.

2. **Why use `-p` without placing a password after it?**
   It prompts for the secret instead of exposing it in the command text.

3. **Why restore into a separate practice database?**
   It protects the source database while you verify the backup.

4. **What does `--single-transaction` help with?**
   It requests a consistent snapshot for transactional tables such as InnoDB.

5. **How do you know a backup is usable?**
   Restore it in a safe environment and verify expected objects and data.

## Exercises with solutions

### Exercise 1: dump one practice database

Write a Windows command to export `sales_practice` into `D:\db-backups\sales_practice.sql`, prompting for the user's password and including routines, events, and triggers.

**Solution:**

~~~text
mysqldump --user=backup_user -p --routines --events --triggers sales_practice > D:\db-backups\sales_practice.sql
~~~

### Exercise 2: restore to a new database

Create `sales_restore_test` and import the dump without changing `sales_practice`.

**Solution:**

~~~text
mysql --user=restore_user -p -e "CREATE DATABASE sales_restore_test"
mysql --user=restore_user -p sales_restore_test < D:\db-backups\sales_practice.sql
~~~

### Exercise 3: name two restore checks

Give two queries that help verify a restored database.

**Solution:**

~~~sql
SHOW TABLES FROM sales_restore_test;
SELECT COUNT(*) FROM sales_restore_test.orders;
~~~

## Coding challenge: repeatable backup checklist

Write a short operations checklist for a `club_app` database: export it with relevant objects, restore into `club_app_test`, and verify one table's row count. Do not place any real password in the checklist.

**Solved solution:**

~~~text
1. Confirm D:\db-backups exists and is protected from public access.
2. Run:
   mysqldump --user=backup_user -p --single-transaction --routines --events --triggers club_app > D:\db-backups\club_app.sql
3. Create an isolated destination:
   mysql --user=restore_user -p -e "CREATE DATABASE club_app_test"
4. Restore the SQL file:
   mysql --user=restore_user -p club_app_test < D:\db-backups\club_app.sql
5. Connect to the server and verify:
~~~

~~~sql
SHOW TABLES FROM club_app_test;
SELECT COUNT(*) AS member_count FROM club_app_test.members;
~~~

If the imported file contains its own database selection statements, inspect it and follow the import form that targets a safe test database.

## Key takeaways

- Logical dumps are convenient SQL-based backups.
- Use secure credential handling and protect backup files.
- Restore into a separate database when testing.
- Verify the recovered data and objects; a backup is not proven until a restore succeeds.

| [Previous: Chapter 221 - Manage MySQL Users, Roles, and Permissions](./221-manage-mysql-users-roles-and-permissions.md) | [Next: Chapter 223 - Create Reusable Stored Functions](./223-create-reusable-stored-functions.md) |
## References

- [Backup and recovery](https://dev.mysql.com/doc/refman/8.4/en/backup-and-recovery.html)

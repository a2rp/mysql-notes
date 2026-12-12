# Chapter 221 - Manage MySQL Users, Roles, and Permissions

| [Previous: Chapter 220 - Read Query Plans with EXPLAIN](./220-read-query-plans-with-explain.md) | [Next: Chapter 222 - Back Up and Restore a Database](./222-back-up-and-restore-a-database.md) |

**Course section:** Advanced SQL topics
**Prerequisites:** Databases, tables, and basic SQL statements
**Core idea:** MySQL accounts define who can connect. Privileges define what an account may do, while roles make sets of privileges easier to manage.

## Account names include a host

A MySQL account is written as `'user_name'@'host_name'`. The host part identifies where the account is allowed to connect from. For example, `'report_reader'@'localhost'` and `'report_reader'@'%'` are distinct accounts; `%` allows matching hosts and should be used carefully.

Account administration requires suitable privileges. Practice these commands only in a database server you administer or a disposable local instance.

## Create a least-privilege account

Create a dedicated account for a reporting task. Use a unique, strong secret in your own environment; never commit a real password in notes, scripts, or source control.

~~~sql
CREATE USER 'report_reader'@'localhost'
IDENTIFIED BY 'replace-with-a-unique-secret';
~~~

A newly created account starts without ordinary database privileges. Avoid using an administrator account for applications or routine reporting.

## Grant only the access required

Give the reader access to one database instead of all databases on the server:

~~~sql
GRANT SELECT ON training_db.*
TO 'report_reader'@'localhost';
~~~

Grant access to one table when that is all the task needs:

~~~sql
GRANT SELECT ON training_db.course_roster
TO 'report_reader'@'localhost';
~~~

Common privileges include SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, and EXECUTE. Choose the narrowest privilege scope that supports the work.

## Inspect and revoke privileges

~~~sql
SHOW GRANTS FOR 'report_reader'@'localhost';

REVOKE SELECT ON training_db.*
FROM 'report_reader'@'localhost';
~~~

REVOKE removes the specified grant. It does not delete the account. Remove an account with DROP USER only when it should no longer exist:

~~~sql
DROP USER IF EXISTS 'report_reader'@'localhost';
~~~

## Group privileges into a role

A role is a named collection of privileges. Create a role, grant it database permissions, then grant that role to accounts.

~~~sql
CREATE ROLE 'training_reader';

GRANT SELECT ON training_db.*
TO 'training_reader';

GRANT 'training_reader'
TO 'report_reader'@'localhost';

SET DEFAULT ROLE 'training_reader'
TO 'report_reader'@'localhost';
~~~

The default-role statement makes the assigned role active automatically for future sessions. Within a session, a user can inspect active roles or set a role when permitted:

~~~sql
SELECT CURRENT_ROLE();
SET ROLE DEFAULT;
~~~

## Build reader and editor roles

Separate read access from controlled write access:

~~~sql
CREATE ROLE 'course_reader';
CREATE ROLE 'course_editor';

GRANT SELECT ON training_db.course_roster TO 'course_reader';
GRANT SELECT, INSERT, UPDATE ON training_db.course_roster TO 'course_editor';
~~~

Assign a role to each account and make it the default role:

~~~sql
GRANT 'course_reader' TO 'analyst'@'localhost';
SET DEFAULT ROLE 'course_reader' TO 'analyst'@'localhost';

GRANT 'course_editor' TO 'roster_staff'@'localhost';
SET DEFAULT ROLE 'course_editor' TO 'roster_staff'@'localhost';
~~~

Do not grant DELETE or schema-wide write privileges unless the task explicitly requires them.

## Remove a role assignment or role

Revoke a role from one account without changing the role's privileges for other members:

~~~sql
REVOKE 'course_editor' FROM 'roster_staff'@'localhost';
~~~

Drop a role only after checking that no account or workflow still depends on it:

~~~sql
DROP ROLE IF EXISTS 'course_editor';
~~~

## Safer permission habits

- Use separate accounts for applications, administrators, and people with different responsibilities.
- Prefer a specific host over a broad host pattern where possible.
- Grant access at the database or table scope needed for the job.
- Give applications only the required commands; a read-only service usually needs SELECT, not global privileges.
- Store secrets in a protected configuration mechanism, not in committed SQL or code.
- Review grants periodically and remove access that is no longer needed.
- Do not edit MySQL privilege tables directly; use account-management statements.

## Worked example: a read-only course account

Create a read-only account, grant it a role for one database, and verify the grant:

~~~sql
CREATE USER 'course_reporter'@'localhost'
IDENTIFIED BY 'replace-with-a-unique-secret';

CREATE ROLE 'course_data_reader';
GRANT SELECT ON training_db.* TO 'course_data_reader';
GRANT 'course_data_reader' TO 'course_reporter'@'localhost';
SET DEFAULT ROLE 'course_data_reader' TO 'course_reporter'@'localhost';

SHOW GRANTS FOR 'course_reporter'@'localhost';
~~~

Replace the sample secret locally before use and do not store the real value in a shared file. The reporting account can read the named database but has no grant to modify its rows.

## Quick questions with answers

1. **What does the host part of an account identify?**
   The host from which that account is permitted to connect.

2. **What is the principle of least privilege?**
   Grant only the access needed for the task and no broader access.

3. **Does REVOKE delete an account?**
   No. It removes a specific privilege or role grant.

4. **Why use a role?**
   A role packages privileges so they can be assigned consistently to multiple accounts.

5. **What does SET DEFAULT ROLE do?**
   It defines the granted role or roles that become active by default for that account.

## Exercises with solutions

### Exercise 1: grant read access to one table

Give `'intern'@'localhost'` SELECT access to `training_db.lessons` only.

**Solution:**

~~~sql
GRANT SELECT ON training_db.lessons
TO 'intern'@'localhost';
~~~

### Exercise 2: check grants

Show the grants for `'intern'@'localhost'`.

**Solution:**

~~~sql
SHOW GRANTS FOR 'intern'@'localhost';
~~~

### Exercise 3: create a reusable read role

Create a role that can read all tables in `training_db` and assign it to `'intern'@'localhost'`.

**Solution:**

~~~sql
CREATE ROLE 'training_db_reader';
GRANT SELECT ON training_db.* TO 'training_db_reader';
GRANT 'training_db_reader' TO 'intern'@'localhost';
SET DEFAULT ROLE 'training_db_reader' TO 'intern'@'localhost';
~~~

## Coding challenge: separate application roles

Design a read-only role for a dashboard and a limited editor role for an enrollment table. Assign the appropriate role to two existing local accounts and show the grants.

**Solved solution:**

~~~sql
CREATE ROLE 'dashboard_reader';
CREATE ROLE 'enrollment_editor';

GRANT SELECT ON training_db.* TO 'dashboard_reader';
GRANT SELECT, INSERT, UPDATE
ON training_db.enrollments TO 'enrollment_editor';

GRANT 'dashboard_reader' TO 'dashboard_app'@'localhost';
SET DEFAULT ROLE 'dashboard_reader' TO 'dashboard_app'@'localhost';

GRANT 'enrollment_editor' TO 'enrollment_staff'@'localhost';
SET DEFAULT ROLE 'enrollment_editor' TO 'enrollment_staff'@'localhost';

SHOW GRANTS FOR 'dashboard_app'@'localhost';
SHOW GRANTS FOR 'enrollment_staff'@'localhost';
~~~

The dashboard gets read access. Enrollment staff can read, insert, and update enrollment rows, but the example does not grant deletion or access to unrelated schemas.

## Key takeaways

- Accounts identify who can connect and from which host.
- GRANT and REVOKE manage privileges; SHOW GRANTS helps review them.
- Roles make reusable privilege bundles for different responsibilities.
- Narrow access, protected secrets, and regular review make account permissions safer.

| [Previous: Chapter 220 - Read Query Plans with EXPLAIN](./220-read-query-plans-with-explain.md) | [Next: Chapter 222 - Back Up and Restore a Database](./222-back-up-and-restore-a-database.md) |
## References

- [Access control and account management](https://dev.mysql.com/doc/refman/8.4/en/access-control.html)

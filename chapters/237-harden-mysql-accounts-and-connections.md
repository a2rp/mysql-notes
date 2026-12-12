# Chapter 237 - Harden MySQL Accounts and Connections

| [Previous: Chapter 236 - Organize Large Tables with Partitions](./236-organize-large-tables-with-partitions.md) | [All chapters](./) |

**Course section:** Database design and operations  
**Prerequisites:** Users, roles, grants, prepared statements, backups, and server configuration  
**Core idea:** A secure database deployment combines narrowly scoped accounts, protected network access, encrypted connections, safe application queries, controlled administration, and tested recovery. Security is a set of layers rather than one setting.

## 1. Use a separate account for each job

Do not use the administrative account for a website, report, or scheduled task. Create purpose-specific accounts and grant only what each one needs.

Example: create a read-only reporting account scoped to one application database:

~~~sql
CREATE USER 'report_reader'@'10.20.30.%'
  IDENTIFIED BY 'replace-through-a-secret-manager'
  REQUIRE SSL;

GRANT SELECT ON shop.* TO 'report_reader'@'10.20.30.%';
~~~

The password shown is a placeholder and must never be used as a real credential. Host patterns should be as narrow as your network design permits. A dedicated host entry is safer than allowing access from every host.

An application that writes orders might need a different account:

~~~sql
CREATE USER 'orders_app'@'10.20.30.25'
  IDENTIFIED BY 'replace-through-a-secret-manager'
  REQUIRE SSL;

GRANT SELECT, INSERT, UPDATE
ON shop.orders
TO 'orders_app'@'10.20.30.25';
~~~

Avoid granting `DROP`, `ALTER`, `CREATE USER`, `FILE`, or global privileges to a routine application account unless a documented requirement exists.

## 2. Review and reduce privileges

Inspect grants for an account:

~~~sql
SHOW GRANTS FOR 'orders_app'@'10.20.30.25';
~~~

Roles can package permissions for consistent assignment:

~~~sql
CREATE ROLE 'shop_readonly';
GRANT SELECT ON shop.* TO 'shop_readonly';
GRANT 'shop_readonly' TO 'report_reader'@'10.20.30.%';
SET DEFAULT ROLE 'shop_readonly' TO 'report_reader'@'10.20.30.%';
~~~

When responsibilities change, remove unneeded privileges:

~~~sql
REVOKE UPDATE ON shop.orders
FROM 'orders_app'@'10.20.30.25';
~~~

Review grants periodically and after staff, application, or infrastructure changes. Do not edit grant tables directly; use account-management statements.

## 3. Require encrypted connections where needed

For TCP connections, use TLS so credentials and database traffic are protected in transit. A server administrator can require secure transport globally after configuring certificates and validating all clients:

~~~ini
[mysqld]
require_secure_transport=ON
~~~

An account can have its own encrypted-connection requirement:

~~~sql
ALTER USER 'orders_app'@'10.20.30.25' REQUIRE SSL;
~~~

For command-line testing, require TLS and verify the server certificate with the appropriate CA configuration:

~~~sh
mysql --host=db.internal \
  --user=orders_app \
  --ssl-mode=VERIFY_IDENTITY \
  --ssl-ca=/secure/path/ca.pem \
  --password
~~~

Certificate verification is important: encryption without verifying the server identity may not protect against a capable intermediary. Use certificates issued and managed for your environment. Test changes before applying a global requirement, because clients without secure transport may stop connecting.

Check the current session's TLS status (the exact status source can vary by client):

~~~sql
SHOW SESSION STATUS LIKE 'Ssl_cipher';
~~~

A non-empty cipher value indicates the session is using a TLS cipher. Also confirm the client validated the certificate.

## 4. Limit network exposure

- Keep the database on a private network when applications can reach it privately.
- Allow inbound database traffic only from required application or administration hosts.
- Avoid exposing port 3306 to the whole internet.
- Use VPN, private connectivity, or a controlled bastion for administration.
- Review firewall, cloud security group, and server bind settings together.
- Use a separate network path for backups or replication only when necessary and secure it too.

Moving the port number is not a security boundary. Access control, patching, TLS, account restrictions, and network filtering matter more.

## 5. Prevent SQL injection in applications

Never build SQL by concatenating untrusted input:

~~~text
Unsafe idea: "SELECT ... WHERE email = '" + userInput + "'"
~~~

Use prepared statements with bound values. Conceptually:

~~~sql
SELECT customer_id, display_name
FROM customers
WHERE email = ?;
~~~

The application driver binds the email value separately from the SQL structure. Placeholders are for values, not table names, column names, or SQL keywords. For dynamic identifiers, choose from a strict allowlist.

Validate inputs for application rules as well, but remember validation is not a replacement for parameterized SQL.

## 6. Protect secrets and credentials

- Store database passwords in a managed secret store or protected runtime configuration.
- Do not commit passwords, private keys, CA private material, or production dumps to source control.
- Do not put passwords directly in shell commands that are saved in history or visible in process listings.
- Rotate credentials through a planned process and remove old access promptly.
- Use separate credentials per environment and service so one leak does not expose every system.
- Redact credentials and personal data from application logs and incident reports.

If a secret is exposed, treat it as compromised: rotate it, investigate usage, and remove the exposed copy from active systems and history according to the incident process.

## 7. Use safe account lifecycle operations

Create accounts without broad default grants, inspect their permissions, and remove accounts when no longer needed:

~~~sql
SHOW GRANTS FOR 'old_batch_job'@'10.20.30.40';
ALTER USER 'old_batch_job'@'10.20.30.40' ACCOUNT LOCK;
-- After confirming dependencies and retention requirements:
DROP USER 'old_batch_job'@'10.20.30.40';
~~~

Locking first is a reversible way to stop new logins while you verify dependencies. Dropping an account does not remove the data it previously accessed; investigate logs and rotate any shared secrets if required.

## 8. Apply updates and restrict administration

Keep the server and client libraries on supported, patched releases. Apply updates through a tested maintenance plan that includes backups, compatibility checks, rollback options, and a staging test.

Separate duties where possible:

- Application accounts perform application queries.
- Migration accounts run schema changes only during controlled deployments.
- Backup accounts receive only the privileges required by the backup method.
- DBA accounts perform administration and are used with stronger authentication and auditing.

Avoid sharing one account among people and services because it makes access review and incident investigation difficult.

## 9. Monitor and audit access

Useful checks include:

~~~sql
SELECT user, host, account_locked, password_expired
FROM mysql.user
ORDER BY user, host;
~~~

Access to account metadata is restricted; use approved administrative tooling and grant no extra privileges just to run a convenience report. Review permissions with:

~~~sql
SHOW GRANTS FOR 'report_reader'@'10.20.30.%';
~~~

Monitor failed logins, unusual connection sources, privilege changes, unexpected schema modifications, and access patterns. Retain logs according to privacy and operational policies. Logging should not collect secrets or more personal information than needed.

## 10. Backups are part of security

Encrypt and restrict access to backups. A database dump can contain more sensitive data than the live application exposes to a typical account. Store backup copies in a separate failure domain, protect encryption keys separately, and test restores. Define who can restore and who can access exported files.

For sensitive data, classify fields and minimize what is stored. Use masking or synthetic data for development and testing rather than copying production records by default.

## Common mistakes

- Giving an application account global `ALL PRIVILEGES`.
- Using the same password and account in development, staging, and production.
- Assuming a private network alone makes unencrypted traffic safe.
- Enabling `require_secure_transport` before confirming all clients and admin tools support TLS.
- Building SQL with untrusted strings despite validating them in the UI.
- Committing real credentials in example configuration or shell scripts.
- Leaving former service accounts enabled after a migration.
- Storing unencrypted backups next to the production server.

## Quick questions with answers

1. **What does least privilege mean?** Give each account only the permissions it needs for its job.
2. **Why use a distinct account per service?** It makes access easier to limit, review, rotate, and investigate.
3. **What protects query values from SQL injection?** Prepared statements with bound parameters.
4. **Does `REQUIRE SSL` configure the server's certificates?** No. The server and clients must also have valid TLS configuration.
5. **Why secure backups?** They often contain a full copy of sensitive database data.

## Exercises with solved answers

### Exercise 1: choose permissions

A dashboard only runs SELECT queries against `shop`. Which permission should its account receive?

**Solution:** `SELECT` on the required schema or tables only. It should not receive write, DDL, or global privileges.

### Exercise 2: identify the injection risk

An application inserts a search string directly into SQL text. Is HTML escaping enough to make this safe?

**Solution:** No. Use a prepared statement and bind the value. HTML escaping addresses a different output context.

### Exercise 3: plan a TLS rollout

An administrator wants to require secure transport globally. What should happen before enabling it?

**Solution:** Configure server certificates, verify client support and certificate validation, test in staging, plan rollback, and notify affected operators before enabling globally.

### Exercise 4: respond to an exposed password

A production password appears in a committed configuration file. What are the first security actions?

**Solution:** Treat it as compromised, rotate/revoke the credential, assess access and logs, replace the secret with a managed configuration, and remove exposed copies from active repository history according to incident policy.

## Coding challenge: create a minimally privileged app account

Create a TLS-required account limited to reading and inserting rows in `shop.feedback`. Show how to review its grants afterward.

**Solved solution:**

~~~sql
CREATE USER 'feedback_app'@'10.20.30.25'
  IDENTIFIED BY 'replace-through-a-secret-manager'
  REQUIRE SSL;

GRANT SELECT, INSERT
ON shop.feedback
TO 'feedback_app'@'10.20.30.25';

SHOW GRANTS FOR 'feedback_app'@'10.20.30.25';
~~~

Use a generated secret managed outside source code, narrow the host to the actual service location, and verify the account can perform its intended work but cannot alter unrelated tables.

## Key takeaways

- Use separate accounts and least-privilege grants; review and remove access regularly.
- Protect network paths with TLS and restrict which systems can reach the database.
- Bind untrusted values with prepared statements and keep secrets outside source control.
- Patch, monitor, and test backup restores as part of routine database operations.
- Stage global security changes and maintain a rollback plan so legitimate clients are not unexpectedly locked out.

| [Previous: Chapter 236 - Organize Large Tables with Partitions](./236-organize-large-tables-with-partitions.md) | [All chapters](./) |
## References

- [Security guidelines](https://dev.mysql.com/doc/refman/8.4/en/security-guidelines.html)
